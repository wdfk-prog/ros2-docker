# 实际验证记录

[返回 README](../README.md) ｜ [构建与测试](../BUILD.md) ｜ [故障处理](troubleshooting.md)

## 1. 记录范围

- 日期：2026-12-30（北京时间）。
- 对象：Ubuntu 24.04 宿主机上的 Docker ROS 2 Rolling 开发环境，差速控制器原始源码基线。
- 原始证据：现场终端粘贴的 Docker、APT、colcon、内核日志及测试统计。
- 本文档整理时未再次连接该主机重跑构建；不是所有控制器、所有依赖自身测试、实机或性能验收报告。

## 2. 环境门禁

| 检查 | 观察结果 |
| --- | --- |
| Docker client / server | Docker Engine 29.8.0，linux/amd64 |
| 官方基础镜像 tag | ros:rolling-ros-base-resolute |
| 镜像索引 SHA256 | 302c8389cf66783fd1d00e66ee0a32b69d45a04efcfe25663c6b5f2845b3a7d4 |
| amd64 manifest SHA256 | 055b49c2b461054b64423276a4b76f7c5de334ebc27fd4e16c20b17ef1380622 |
| 基础镜像系统 | Ubuntu 26.04、resolute |
| ROS_DISTRO | rolling |
| 工具 | /opt/ros/rolling/bin/ros2、/usr/bin/colcon、/usr/bin/rosdep |
| 持久容器 | ros2-rolling-dev |
| 用户及映射 | ubuntu UID/GID 1000，宿主机 wdfk UID/GID 1000；同路径 bind mount |
| 构建架构 | x86_64 / amd64；未验证 arm64 |

镜像 digest 来自实际官方索引和镜像加速下载结果，二者一致。版本记录仍需补齐六个本地源仓库 HEAD、完整升级后软件包版本清单和工具链小版本。不得将上游当前 master HEAD 冒充现场实际测试的提交。

## 3. APT/ABI 修复证据

| 版本 | 首次错误时 | 后续确认 |
| --- | --- | --- |
| ros-rolling-rclcpp | 33.2.0-2resolute.20261201.093130 | 安装 33.3.0-1resolute.20261224.202009 |
| ros-rolling-pal-statistics | 2.8.2-1resolute.20261224.223449 | 当时已为候选版本 |
| ros-rolling-rcpputils | 原始版本未记录 | Rolling 整体升级后已知符号检查不再报错 |

初始错误在 hardware_interface 链接阶段出现。单独升级 rclcpp 后暴露新 rcpputils 符号错误，后续按 ROS-only 升级计划处理依赖版本。tf2-kdl-py 文件冲突后运行 apt-get -f install 修复；dpkg --audit 无输出，libpal_statistics 的缺失符号检查无输出。

该记录证明已知问题在当前现场环境解决，不代表全部动态库均逐个完成 ABI 检查。

## 4. 源码构建证据

第一轮升级前构建完成 8 包，hardware_interface 失败。升级后使用干净构建目录重新编译，采用 RelWithDebInfo、BUILD_TESTING=ON、原先 -j2 并发。共 11 包成功：

| 包 | 后续成功构建记录 |
| --- | ---: |
| control_msgs | 1min 56s |
| controller_manager_msgs | 56.9s |
| ros2_control_cmake | 0.95s |
| controller_manager_testing | 1.47s |
| realtime_tools | 39.5s |
| ros2_control_test_assets | 0.75s |
| control_toolbox | 1min 11s |
| joint_limits | 30.0s |
| hardware_interface | 1min 55s |
| controller_interface | 1min 2s |
| hardware_interface_testing | 34.9s |

之后 controller_manager 编译被终止，失败日志：

```text
c++: fatal error: Killed signal terminated program cc1plus
Failed <<< controller_manager [20min 47s, exited with code 2]
Summary: 11 packages finished [29min 35s]
  1 package failed: controller_manager
  1 package not processed
```

宿主机当时 3.8 GiB RAM、3.8 GiB Swap；故障恢复后读取 OOM 日志，确认发生全局 OOM。内核杀死多个桌面服务和 cpptools-srv2。Docker 原来 HostConfig.Memory=0（无硬限额）。

保留已构建的 11 包、调整容器为 2 GiB memory / 3 GiB memory+swap，使用 -j1、Debug、-O0 -g0 单独续编：

| 包 | BUILD_TESTING | 结果 |
| --- | --- | --- |
| controller_manager | OFF | Finished [37.5s] |
| diff_drive_controller | ON | Finished [26.5s] |

因此 13/13 源码包累计构建完成，但配置并非 13 个包全部一致的全局 Debug/Release 构建。未对其他 12 包各自的完整单元测试做验收。

## 5. 差速控制器测试门禁

加载本地 setup 后，命令：

```bash
ros2 pkg prefix diff_drive_controller
```

实际输出：

```text
/home/wdfk/share/ros2_control_study/.rolling/install/diff_drive_controller
```

执行目标包测试及结果统计：

```text
Starting >>> diff_drive_controller
Finished <<< diff_drive_controller [16.6s]

Summary: 1 package finished [16.8s]
Summary: 44 tests, 0 errors, 0 failures, 0 skipped
```

判定：差速控制器修改前本地构建与测试基线通过。后续实现 [ros2_controllers #2888](https://github.com/ros-controls/ros2_controllers/issues/2888) 等功能时，应以实际工作区基线重新验证新增/修改的测试。这里仅记录现有原始测试，不表示新功能已经开发、提交或合入。

## 6. 验证矩阵

| 验证对象 | 状态 | 边界 |
| --- | --- | --- |
| 官方镜像启动和 ROS 工具 | 通过 | amd64 基础镜像 |
| 镜像加速与官方 index digest 一致 | 通过 | 本次下载 |
| 容器普通用户构建 | 通过 | 现场 UID/GID=1000 |
| 已知 pal_statistics ABI 缺失符号 | 已解决 | 指定库的 ldd -r 检查及后续构建 |
| 13 包源码构建 | 通过 | 累计构建、混合编译配置 |
| diff_drive_controller 测试 | 44/44 通过 | 当前现场源码版本，HEAD 待归档 |
| 全依赖 gtest、其他控制器 | 未执行完整验收 | 构建通过不等于测试通过 |
| 推荐的全新容器两阶段轻量构建 | 待复验 | 基于已经实测的单包低内存方案整理 |
| 新 Compose、Dockerfile、Dev Containers 配置 | 未部署/未实测 | 文档包含可选配置方向和模板 |
| 迁移快照和离线导入 | 未执行 | 文档示例 |
| GitHub CI、GHCR、Pages | 未部署 | 本交付仅环境文档 |
| ARM64、实时性能、Gazebo、实体机器人 | 未验证 | 不可从此测试外推 |

环境迁移的最终门禁应重新执行目标源码库的实际编译和测试，并保留当前 revision、编译选项和测试报告。
