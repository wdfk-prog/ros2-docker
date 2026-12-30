# ROS 2 Rolling + ros2_control master Docker 开发环境

> 面向 ROS 2 控制框架源码学习、控制器开发及上游 PR 的独立 Linux 开发环境。以 Docker 隔离 Rolling 二进制依赖，以宿主机 Git 源码作为 overlay，支持 VS Code 源码阅读、增量编译与单元测试。

## 1. 项目定位

本项目文档管理开发环境及复现方法，不保存 ROS 2 上游源码副本、真实机器人配置或编译产物。上游源码由独立 Git 仓库管理；Docker 镜像负责工具链和基础依赖；colcon 负责将选定源码包构建到本地 overlay。

- 宿主机保持 Ubuntu 24.04，不再依赖宿主机安装 Jazzy。
- 容器使用官方 ROS 2 Rolling / Ubuntu 26.04（Resolute）镜像。
- ros2_control、ros2_controllers 及所需源码依赖采用 master 分支。
- 不编译整个 ROS 2；仅构建目标控制器和需要从源码覆盖的依赖。
- 在已验证的 4 GiB 开发虚拟机上，以低并发和低内存编译配置完成差速控制器开发基线。

## 2. 架构与目录

```mermaid
flowchart TD
    H["Ubuntu 24.04 宿主机 / Git / VS Code"]
    S["独立源码仓库：ros2_control、ros2_controllers 等"]
    D["开发容器 ros2-rolling-dev"]
    U["Underlay：/opt/ros/rolling<br/>官方 Rolling 二进制依赖"]
    B["colcon：选定 master 源码包"]
    O["Overlay：.rolling/install<br/>本地控制框架与控制器"]
    T["单元测试、源码阅读与 PR 开发"]
    H --> S
    H -->|Docker Engine| D
    S -->|bind mount，同路径读写| D
    D --> U
    D --> B
    U --> B
    B --> O
    O --> T
```

宿主机与容器保持相同的源码绝对路径，避免编译数据库内部路径与宿主机源码路径不一致。

```text
~/share/ros2-docker/
├── README.md
├── BUILD.md
├── compose.yaml
├── .env.example
├── .gitmodules
├── .gitignore
├── .vscode/
├── docs/
├── control_msgs/
├── control_toolbox/
├── rcl/
├── rclcpp/
├── rcl_interfaces/
├── realtime_tools/
├── ros2_control/
├── ros2_control_cmake/
├── ros2_control_demos/
├── ros2_controllers/
└── .rolling/ # 本地构建产物，不提交
```

工作区示例为 `/home/wdfk/share/ros2-docker`。其他开发者使用自己的 `$HOME/share/ros2-docker`；同一工作区不要同时由多个容器或用户构建。

## 3. 环境基线

| 项目 | 实际验证配置（2026-12-30） |
| --- | --- |
| 宿主机 | Ubuntu 24.04 LTS，linux/amd64 |
| Docker Engine | 29.8.0 |
| 基础镜像 | `ros:rolling-ros-base-resolute` |
| 容器发行版 | Ubuntu 26.04 Resolute，ROS_DISTRO=rolling |
| 开发容器名称 | `ros2-rolling-dev` |
| 开发用户 | ubuntu，UID/GID 1000；HOME=/home/ubuntu |
| 内存 | 虚拟机约 3.8 GiB 物理内存总量，3.8 GiB Swap；最终容器硬限额 2 GiB RAM / 3 GiB RAM+Swap |
| 构建工具 | colcon、CMake、GCC、rosdep |
| 编译与测试 | 13 个包完成构建；差速控制器 44 项测试全通过 |

镜像多平台索引和 amd64 manifest digest、升级后的 ABI 问题及完整测试证据见 [验证记录](docs/validation.md)。

**版本边界：** Rolling 和 master 持续变化。基础镜像 digest 只能固定初始镜像，不会自动固定后续 APT 包或本地 Git revision；首次复现必须记录实际版本并重新验证。

## 4. 快速开始

已存在开发容器时，不需要再次拉取镜像或重建容器。

在 Ubuntu 宿主机：

```bash
docker ps -a --filter name=ros2-rolling-dev

# 仅在容器已经停止时启动
docker start ros2-rolling-dev

# 普通用户进入已存在的开发容器
docker exec -it -u ubuntu -e HOME=/home/ubuntu ros2-rolling-dev bash
```

在容器内：

```bash
source /opt/ros/rolling/setup.bash
source .rolling/install/setup.bash
ros2 pkg prefix diff_drive_controller
```

预期最后一条指向当前工作区下的 `.rolling/install/diff_drive_controller`，而不是 `/opt/ros/rolling`。若 overlay 尚未生成，按 [BUILD.md](BUILD.md) 从头准备依赖并构建。

## 5. 开发与验证

开发日常只编译修改的目标包；首次构建或依赖变更时才构建依赖闭包。差速控制器单元测试基线已经经过实际执行，其他控制器、全量依赖测试、实时性能和实机功能并不因此获得验证。

| 文档 | 内容 |
| --- | --- |
| [Docker 配置](docs/docker-configuration.md) | 镜像拉取、digest、容器资源、挂载、UID/GID、可选 Compose |
| [构建与测试](BUILD.md) | 源码准备、rosdep、underlay、首次及增量构建、测试 |
| [操作与维护](docs/operations.md) | 权限、VS Code、镜像/容器生命周期、版本记录与迁移 |
| [故障处理](docs/troubleshooting.md) | ABI 不匹配、APT 文件冲突、OOM、警告、overlay |
| [验证记录](docs/validation.md) | 12 月 30 日的实际构建日志与测试结果、未验证范围 |

## 6. 维护约定

- Git 源码独立维护；不提交 `.rolling/`、备份构建目录、Docker image archive、凭据或本机环境文件。
- 不修改生产机器人容器，也不在此开发容器中自动启动真实设备节点。
- 只有需要访问硬件时另行评估设备映射和安全边界；默认不使用 privileged、Host 网络或额外设备权限。
- Compose 配置已提供；Dockerfile、CI、GHCR 镜像分发和 GitHub Pages 可后续独立建立；本次交付是已验证配置的文档，不代表这些自动化已经实现。

## 7. 新电脑快速部署

    git clone --recurse-submodules https://github.com/wdfk-prog/ros2-docker.git
    cd ros2-docker
    cp .env.example .env
    sed -i "s#^ROS2_WORKSPACE=.*#ROS2_WORKSPACE=$PWD#" .env
    docker pull ros:rolling-ros-base-resolute
    docker compose config --quiet
    docker compose up -d
    docker exec -it -u root ros2-rolling-dev bash

首次安装依赖及源码编译按照 [BUILD.md](BUILD.md) 执行。
