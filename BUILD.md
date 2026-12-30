# ROS 2 Rolling 源码工作区：构建与测试

[返回 README](README.md) ｜ [Docker 配置](docs/docker-configuration.md) ｜ [故障处理](docs/troubleshooting.md)

## 1. 构建边界

```text
/opt/ros/rolling                    # 官方二进制 underlay
      +
六个独立 Git 仓库                    # 本地 master 源码
      |
colcon --packages-up-to diff_drive_controller
      v
.rolling/install                    # overlay，优先覆盖同名 underlay 包
      |
colcon test --packages-select diff_drive_controller
```

不将可选的 `rclcpp`、`rcl`、`rcl_interfaces` 或 demo 仓库一起加入本次构建。它们在学习工作区内可以存在，但不属于已验证的 13 包构建闭包。

## 2. 宿主机准备源码

进入工作区：

```bash
mkdir -p "$HOME/share/ros2-docker"
cd "$HOME/share/ros2-docker"
ls -d */
```

以下 clone 命令只对缺失的仓库执行；已有仓库检查当前分支和改动，不重新 clone、不强制 reset，也不自动切换自己的开发分支。

```bash
git clone -b master https://github.com/ros-controls/ros2_control.git
git clone -b master https://github.com/ros-controls/ros2_controllers.git
git clone -b master https://github.com/ros-controls/control_toolbox.git
git clone -b master https://github.com/ros-controls/realtime_tools.git
git clone -b master https://github.com/ros-controls/control_msgs.git
git clone -b master https://github.com/ros-controls/ros2_control_cmake.git
```

```bash
git -C ros2_control status --short --branch
git -C ros2_controllers status --short --branch
git -C control_toolbox status --short --branch
git -C realtime_tools status --short --branch
git -C control_msgs status --short --branch
git -C ros2_control_cmake status --short --branch
```

上游分支可能继续更新。用于 PR 的共用基线应保存六个实际 HEAD（见 [版本记录](docs/operations.md#4-版本记录)）。已有源码是权威输入。

## 3. 确认构建依赖闭包

在宿主机以普通用户进入容器：

```bash
docker exec -it -u ubuntu -e HOME=/home/ubuntu ros2-rolling-dev bash
```

容器内：

```bash
source /opt/ros/rolling/setup.bash

# 只列目标包和源码依赖，不构建
colcon --log-base .rolling/log list \
  --base-paths ros2_control ros2_controllers control_toolbox realtime_tools control_msgs ros2_control_cmake \
  --packages-up-to diff_drive_controller --names-only
```

2026-12-30 实际得到 13 个包：

| 包 | 职责 |
| --- | --- |
| control_msgs | 控制消息定义 |
| control_toolbox | 通用控制算法和工具 |
| controller_interface | 控制器接口 |
| controller_manager | 控制器管理、生命周期及更新 |
| controller_manager_msgs | 管理器消息和服务 |
| controller_manager_testing | 管理器测试辅助 |
| diff_drive_controller | 本次目标控制器 |
| hardware_interface | 硬件接口与资源管理 |
| hardware_interface_testing | 硬件测试组件 |
| joint_limits | 关节限幅处理 |
| realtime_tools | 实时通信、同步工具 |
| ros2_control_cmake | 共用构建配置 |
| ros2_control_test_assets | 测试描述等资产 |

若 master 新增依赖，不假设仍为 13 个包；重新核对实际列表后，按新的闭包调整。

## 4. 安装基础依赖与对齐 Rolling ABI

普通用户退出容器；宿主机再以 root 进入。容器 root 用于安装包，不用于在共享目录编译。

```bash
exit
docker exec -it -u root ros2-rolling-dev bash
```

容器 root 内：

```bash
source /opt/ros/rolling/setup.bash

# 更新 apt/rosdep 元数据；已有可用 rosdep 初始化不重复操作
apt-get update
rosdep update --rosdistro rolling

# 查看已安装 Rolling 软件包的整体升级计划
apt-get -s install --only-upgrade '?and(?installed,?name(^ros-rolling-))'
```

仅当模拟不存在意外删除/冲突且软件源与镜像发行版一致时，执行：

```bash
# 将已安装的 Rolling 二进制依赖对齐到同一可用软件源快照
apt-get install -y --no-remove --only-upgrade '?and(?installed,?name(^ros-rolling-))'

# 用选定源码包计算并安装外部依赖
rosdep install --from-paths $(colcon --log-base /tmp/rolling-rosdep-log list --base-paths ros2_control ros2_controllers control_toolbox realtime_tools control_msgs ros2_control_cmake --packages-up-to diff_drive_controller --paths-only) --ignore-src --rosdistro rolling -y

# 软件包状态和已知关键 ABI 检查
dpkg --audit
ldd -r /opt/ros/rolling/lib/libpal_statistics.so 2>&1 | grep -E 'undefined symbol|not found'
```

若最后的 grep 无输出，表示本次检查未发现匹配错误（grep 退出码 1 属于正常无匹配）；不代表整个 ROS 依赖树已验证。APT 报错时停止，不要继续构建；按 [ABI 与文件冲突排查](docs/troubleshooting.md#1-rolling-二进制-abi-不一致) 处理。若全新镜像尚未初始化 rosdep，可检查 `/etc/ros/rosdep/sources.list.d/`，缺失时先以 root 执行 `rosdep init`。

**源码与二进制一致性：** 实际首次安装 rosdep 时出现了 12 月 1 日的 rclcpp 与 12 月 24 日的 pal_statistics 混用；修复后才获得最终构建基线。镜像 digest 不是更新后 APT 包的锁文件。

## 5. 4 GiB 开发机首次构建

退出 root 容器，宿主机重新进入普通用户；编译前关闭不必要的 VS Code 远程索引、浏览器等占内存进程。

```bash
exit
docker exec -it -u ubuntu -e HOME=/home/ubuntu ros2-rolling-dev bash
```

在容器内确保只加载基础 underlay，不能将另一套旧 overlay 带入首次构建。推荐新机器采用下面的两阶段轻量方案：第一阶段仅为依赖建立生产构建，第二阶段启用差速控制器自身测试。这是根据实际低内存修复整理出的推荐路线，完整两阶段顺序尚未在全新容器重复验证；实际记录见 [验证记录](docs/validation.md)。

### 5.1 依赖闭包

```bash
source /opt/ros/rolling/setup.bash

# 单一包执行器 + 单一 native build job
export MAKEFLAGS='-j1'
export CMAKE_BUILD_PARALLEL_LEVEL=1

# 低内存构建：先不编译所有依赖自身的单元测试
colcon --log-base .rolling/log build \
  --base-paths ros2_control ros2_controllers control_toolbox realtime_tools control_msgs ros2_control_cmake \
  --packages-up-to diff_drive_controller \
  --build-base .rolling/build \
  --install-base .rolling/install \
  --symlink-install \
  --executor sequential \
  --cmake-args -DCMAKE_BUILD_TYPE=Debug '-DCMAKE_CXX_FLAGS_DEBUG=-O0 -g0' \
               -DBUILD_TESTING=OFF -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
```

完成后检查最终 Summary，没有失败或未处理包才继续。不使用 `--continue-on-error` 掩盖依赖构建失败。若项目版本的测试辅助依赖在关闭 BUILD_TESTING 后未安装，依据实际配置缺失项补齐，不能把未执行路径当作通过。

### 5.2 启用差速控制器测试

```bash
# 同一普通用户、同一构建目录；不重新编译其他源码包
colcon --log-base .rolling/log build \
  --base-paths ros2_control ros2_controllers control_toolbox realtime_tools control_msgs ros2_control_cmake \
  --packages-select diff_drive_controller \
  --build-base .rolling/build \
  --install-base .rolling/install \
  --symlink-install \
  --executor sequential \
  --cmake-args -DCMAKE_BUILD_TYPE=Debug '-DCMAKE_CXX_FLAGS_DEBUG=-O0 -g0' \
               -DBUILD_TESTING=ON -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
```

该单包构建在现场成功，耗时 26.5 秒。依赖原先构建配置与推荐新建配置不同，不将这条单包结果解释为所有配置均已验证。

## 6. 验证实际使用本地 overlay

```bash
source /opt/ros/rolling/setup.bash
source .rolling/install/setup.bash

ros2 pkg prefix diff_drive_controller
ros2 pkg prefix controller_manager
ros2 pkg prefix hardware_interface
```

差速控制器已验证输出：

```text
/home/wdfk/share/ros2_control_study/.rolling/install/diff_drive_controller
```

其他两个包也应指向本地 overlay，若不符须检查安装和环境加载顺序。二进制包存在不等于本地源码已被使用。

## 7. 执行目标包测试

```bash
export CTEST_PARALLEL_LEVEL=1

colcon --log-base .rolling/log test \
  --base-paths ros2_control ros2_controllers control_toolbox realtime_tools control_msgs ros2_control_cmake \
  --packages-select diff_drive_controller \
  --build-base .rolling/build \
  --install-base .rolling/install \
  --executor sequential \
  --return-code-on-test-failure

colcon test-result --test-result-base .rolling/build/diff_drive_controller --verbose
```

实际验收：

```text
Summary: 44 tests, 0 errors, 0 failures, 0 skipped
```

此结果仅覆盖未修改基线的 diff_drive_controller。修改源码后重新构建和执行对应测试，不可把旧 44 项结果作为新 revision 的验收。

## 8. 开发日常与增量构建

- 修改差速控制器实现或测试：在新 shell 加载基础 underlay，设置 `-j1`，执行 5.2，仅构建该包，然后执行第 6、7 节。
- 修改公共接口、消息、依赖源码或参数生成机制：重新计算依赖闭包，按实际变更范围构建受影响的包；不能仅因目标包可链接就认为依赖完全一致。
- 不同构建模式共用相同缓存时，显式指定 CMake 参数。若更新基础 ABI、编译器或镜像，备份旧 `.rolling`，用干净目录重建。
- `-O0 -g0` 为低内存开发配置，不生成完整调试符号，也不代表 Release/实时性能配置。若要 GDB 源级调试或评测实际实时性能，使用独立构建目录和适合该任务的配置，再验证。
