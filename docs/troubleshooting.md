# 故障处理

[返回 README](../README.md) ｜ [构建与测试](../BUILD.md) ｜ [验证记录](validation.md)

## 1. Rolling 二进制 ABI 不一致

### 现象与证据

第一次构建 hardware_interface 时，链接器报错：

```text
/opt/ros/rolling/lib/libpal_statistics.so: undefined reference to
rclcpp::experimental::IntraProcessManager::add_serialized_msg_to_generic_buffers(...)
rclcpp::experimental::IntraProcessManager::add_publisher(...)
collect2: error: ld returned 1 exit status
```

当时 rclcpp 为 33.2.0（2026-12-01），pal_statistics 已被 rosdep 安装为 2.8.2（2026-12-24）。仅升级 rclcpp 到 33.3.0 又暴露出 rcpputils 的新的未定义符号。这种现象与混合不同 Rolling 二进制批次的 ABI 不匹配一致，不应通过修改控制器源码或盲目添加链接选项绕开。

### 核对与修复

进入容器 root：

```bash
apt-cache policy ros-rolling-rclcpp ros-rolling-rcpputils ros-rolling-pal-statistics
ldd -r /opt/ros/rolling/lib/libpal_statistics.so 2>&1 | grep -E 'rclcpp|undefined symbol|not found'

# 模拟只升级已安装的 Rolling 包
apt-get -s install --only-upgrade '?and(?installed,?name(^ros-rolling-))'
```

历史模拟为 195 upgraded、1 newly installed、0 to remove、94 not upgraded。它是当时软件源快照的结果，不是其他日期的固定数字。

模拟无意外移除时执行：

```bash
apt-get install -y --no-remove --only-upgrade '?and(?installed,?name(^ros-rolling-))'
```

实际升级中 tf2-kdl-py 与旧 tf2-kdl 曾出现文件覆盖冲突。旧 tf2-kdl 随后完成新版本解包；在该前提下，使用下面的检查和修复：

```bash
# 核对未完成的软件包
dpkg --audit
apt-get -s -f install
```

如果模拟没有意外删除并确认冲突已解除，再执行：

```bash
apt-get -f install -y --no-remove
dpkg --audit
ldd -r /opt/ros/rolling/lib/libpal_statistics.so 2>&1 | grep -E 'undefined symbol|not found'
```

最后两个检查无输出后，仍需重新构建。若文件冲突尚未解决，应检查两个包的实际版本和文件归属；不使用 dpkg --force-overwrite 强制覆盖。

ABI 更新后，不继续使用旧对象文件或旧安装 overlay。确认没有构建进程、已退出加载旧 overlay 的 shell，在宿主机将旧构建目录改名保留，并重新进入普通用户 shell 构建：

```bash
cd "$HOME/share/ros2-docker"
mv .rolling ".rolling-before-upgrade-$(date +%Y%m%d_%H%M%S)"
```

没有发生 ABI/编译工具链更新时，单纯某包 OOM 并不要求清理已成功构建的包。

## 2. 编译导致 Ubuntu 卡死

### 已确认的故障

```text
c++: fatal error: Killed signal terminated program cc1plus
Failed <<< controller_manager
```

宿主机内核记录：

```text
global_oom
Out of memory: Killed process ... (pipewire)
Out of memory: Killed process ... (dbus-daemon)
Out of memory: Killed process ... (cpptools-srv2)
```

完整日志确认宿主机发生全局 OOM；不是仅仅 CMake 进度条不刷新，也不是原先链接错误。无法只靠编译警告定位 OOM，内核日志是关键证据。

### 排障命令（宿主机）

若 Ubuntu 界面卡住，先尝试另一个 SSH 会话或 Ctrl+Alt+F3；已经恢复响应后执行：

```bash
free -h
swapon --show
vmstat 1 5
docker stats --no-stream ros2-rolling-dev

# 核对本次启动是否发生全局 OOM
sudo journalctl -k -b --no-pager | grep -Ei 'oom-kill|out of memory|killed process' | tail -n 20

# 若此前强制重启且日志仍保留，检查上次启动日志
sudo journalctl -k -b -1 --no-pager | grep -Ei 'oom-kill|out of memory|killed process' | tail -n 20

# 内存与总 RAM+Swap 限额；0 物理内存项表示原先没设硬限制
docker inspect --format '{{.HostConfig.Memory}} {{.HostConfig.MemorySwap}}' ros2-rolling-dev
```

当前环境可通过 4 GiB 虚拟机完成目标，无需强制扩容。关闭无关内存占用，经实测采用：

```bash
# 宿主机为现有 Docker 设置资源约束
docker update --memory 2g --memory-swap 3g ros2-rolling-dev

# 普通用户进入容器
docker exec -it -u ubuntu -e HOME=/home/ubuntu ros2-rolling-dev bash
```

容器内：

```bash
source /opt/ros/rolling/setup.bash
export MAKEFLAGS='-j1'
export CMAKE_BUILD_PARALLEL_LEVEL=1

# 保留前 11 个已成功构建的包，仅续编失败的 controller_manager
colcon --log-base .rolling/log build \
  --base-paths ros2_control ros2_controllers control_toolbox realtime_tools control_msgs ros2_control_cmake \
  --packages-select controller_manager \
  --build-base .rolling/build \
  --install-base .rolling/install \
  --symlink-install \
  --executor sequential \
  --cmake-args -DCMAKE_BUILD_TYPE=Debug '-DCMAKE_CXX_FLAGS_DEBUG=-O0 -g0' \
               -DBUILD_TESTING=OFF -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
```

实际成功用时 37.5 秒。之后继续 [单包差速控制器构建和测试](../BUILD.md#52-启用差速控制器测试)。

`--executor sequential` 仅约束 colcon 包任务，不必然约束 CMake/Make 内部的编译并发；因此本文同时设置 MAKEFLAGS、CMAKE_BUILD_PARALLEL_LEVEL。若单一编译进程仍超过限制、容器 OOM 或系统持续交换，停止构建并核对 cgroup、运行进程、编译参数。可考虑退出重型编辑器或仅用与上游 CI 匹配的 Rolling 二进制依赖构建目标包（后者不再是全源码依赖基线）；不要取消全部内存限制后盲目重试。

## 3. stderr 不是构建失败的充分条件

现场出现：

- CMake: Manually-specified variables were not used by the project（若纯资源包不生成编译数据库，并不意味着失败）。
- GCC 的 -Wfree-nonheap-object（hardware_interface/test/test_helpers.cpp）。
- unused parameter（hardware_interface_testing 测试辅助组件）。
- SetuptoolsDeprecationWarning: setup.py install is deprecated。

以上输出有待上游视具体代码处理，但本次相关包均最终显示 Finished。判定构建结果看 `Failed`、最终 Summary 及退出状态，而不是 stderr 行数。不能仅凭警告断言存在运行时内存错误；不能因随后通过而声称该警告已被修复。

## 4. 宿主机和容器混淆

在容器内执行 `sudo journalctl` 时 ubuntu 用户没有相应 sudo 密码；Docker CLI 也可能不在镜像中。不要修改 root 密码作为解决方式。

```bash
# 从容器退回宿主机
exit

# 宿主机直接以 root 进入现有容器
docker exec -it -u root ros2-rolling-dev bash
```

GPU、USB/CAN、真实机器人网络均不是本次正常源码构建的前置条件。

## 5. overlay 加载或缓存错误

如果 ros2 pkg prefix 指向 /opt/ros/rolling：

```bash
# 在容器工作区开启新 shell，按顺序加载
source /opt/ros/rolling/setup.bash
source .rolling/install/setup.bash
ros2 pkg prefix diff_drive_controller
printf '%s\n' "$AMENT_PREFIX_PATH"
```

仍异常时确认构建 Summary、对应 install 包目录、所使用的 ROS_DISTRO 与 build/install 参数。不手工拷贝不同发行版的 ROS 头文件和库混装。

如果 colcon 报没有依赖包的 package setup，检查前置包是否真的安装；按 [依赖闭包](../BUILD.md#3-确认构建依赖闭包) 恢复。若更换绝对路径、工具链或 underlay 后 CMake 报路径不一致，保留旧目录后重新构建。
