# Docker 配置与初始化

[返回 README](../README.md) ｜ [构建与测试](../BUILD.md)

## 1. 宿主机准备

在 Ubuntu 宿主机执行：

```bash
# 核对系统、处理器架构、Docker 状态和磁盘
cat /etc/os-release
uname -m
docker version
df -h /
free -h
swapon --show
id
```

如果 Docker 已经安装并正常运行，不需要重新安装。该流程不依赖宿主机 `/opt/ros/jazzy`。现有其他 ROS 容器和镜像不参与 Rolling 初始化。

## 2. 下载官方镜像

```bash
# 读取官方镜像索引，核对当前版本而非假设 rolling tag 永远不变
docker buildx imagetools inspect docker.io/library/ros:rolling-ros-base-resolute

# 常规下载
docker pull ros:rolling-ros-base-resolute
```

2026-12-30 验证的多平台索引 digest：

```text
sha256:302c8389cf66783fd1d00e66ee0a32b69d45a04efcfe25663c6b5f2845b3a7d4
```

对应 linux/amd64 manifest：

```text
sha256:055b49c2b461054b64423276a4b76f7c5de334ebc27fd4e16c20b17ef1380622
```

需要固定历史基础版本时，可尝试直接从官方仓库拉取索引 digest（远端仍保留该版本才可用）：

```bash
docker pull docker.io/library/ros@sha256:302c8389cf66783fd1d00e66ee0a32b69d45a04efcfe25663c6b5f2845b3a7d4
docker tag docker.io/library/ros@sha256:302c8389cf66783fd1d00e66ee0a32b69d45a04efcfe25663c6b5f2845b3a7d4 ros:rolling-ros-base-resolute
```

网络较慢时，曾通过 DaoCloud 镜像加速完成下载。

```bash
docker pull m.daocloud.io/docker.io/library/ros:rolling-ros-base-resolute
```

核对 pull 输出中的 digest 与官方 `imagetools inspect` 的 digest 一致后，再添加本地官方名称：

```bash
docker tag m.daocloud.io/docker.io/library/ros:rolling-ros-base-resolute ros:rolling-ros-base-resolute
```

tag 只是镜像名称引用，不复制所有层。镜像站不必永久配置到 Docker daemon；若 digest 不符，停止使用该镜像，改从官方来源获取。下载中断通常不需要清理已获取的镜像层，先重试或换镜像源。

## 3. 镜像级冒烟检查

```bash
docker run --rm --pull=never ros:rolling-ros-base-resolute bash -c 'grep -E "^(VERSION_ID|VERSION_CODENAME)=" /etc/os-release; printenv ROS_DISTRO; command -v ros2; command -v colcon; command -v rosdep'
```

参考输出：

```text
VERSION_ID="26.04"
VERSION_CODENAME=resolute
rolling
/opt/ros/rolling/bin/ros2
/usr/bin/colcon
/usr/bin/rosdep
```

这里只验证基础镜像；未安装额外项目依赖，也没有编译控制框架。

## 4. 持久开发容器

先检查现有容器：

```bash
docker ps -a --filter name=ros2-rolling-dev
```

如果已存在同名开发容器，使用 `docker inspect ros2-rolling-dev` 和 [日常操作](operations.md) 核对，不重复创建。首次创建时：

```bash
# 提前准备真实源码目录，使用不含空格的路径
mkdir -p "$HOME/share/ros2-docker"

# 建立持久容器，限制资源，保留宿主机/容器的相同源码路径
docker run -d --pull=never \
  --name ros2-rolling-dev \
  --init \
  --memory 2g --memory-swap 3g \
  --mount type=bind,source="$HOME/share/ros2-docker",target="$HOME/share/ros2-docker" \
  --workdir "$HOME/share/ros2-docker" \
  ros:rolling-ros-base-resolute sleep infinity
```

| 参数 | 职责 |
| --- | --- |
| `-d` | 后台保持开发容器 |
| `--name` | 固定名称，不使用变化的容器 ID |
| `--init` | 由 init 帮助回收子进程 |
| `--pull=never` | 使用已经核对的本地镜像 |
| `--mount type=bind` | 真实源码和构建产物都存于宿主机工作区 |
| `--workdir` | 默认进入工作区 |
| `sleep infinity` | 保持容器存活，不启动 ROS 节点 |
| `--memory 2g` | 容器物理内存硬限额 |
| `--memory-swap 3g` | 总计 RAM + Swap 的限额，不是额外 3 GiB Swap |

资源上限适用于 Docker/Linux 已支持相应 memory cgroup 的环境。它降低宿主机全局 OOM 风险，不保证所有源码在限额内编译成功。

核对：

```bash
docker inspect --format '{{.HostConfig.Memory}} {{.HostConfig.MemorySwap}}' ros2-rolling-dev
docker inspect --format '{{range .Mounts}}{{println .Source "->" .Destination}}{{end}}' ros2-rolling-dev
docker exec ros2-rolling-dev getent passwd "$(id -u)"
docker exec ros2-rolling-dev getent group "$(id -g)"
```

实际宿主机 UID/GID=1000，镜像中 `ubuntu` UID/GID 也为 1000。因此日常使用普通用户即可直接修改共享目录。其他机器若 UID/GID 不匹配，先适配用户映射，不要对整个工作区执行递归 chmod/chown。

### 对现有容器设置限额

```bash
docker update --memory 2g --memory-swap 3g ros2-rolling-dev
```

该命令已在实际开发容器执行成功，无需重建。

## 5. 可选 Compose 配置（迁移模板）

本项目当前以 `docker run` 实际完成配置，下面是一个等效方向的 Compose 样例，尚未在该容器执行迁移。未来若新建环境仓库，可将它保存为 `compose.yaml`。

```yaml
services:
  rolling-dev:
    image: ${ROS2_IMAGE:-ros:rolling-ros-base-resolute}
    pull_policy: never
    container_name: ros2-rolling-dev
    init: true
    command: ["sleep", "infinity"]
    mem_limit: 2g
    memswap_limit: 3g
    working_dir: "${ROS2_WORKSPACE:?set ROS2_WORKSPACE}"
    volumes:
      - type: bind
        source: "${ROS2_WORKSPACE:?set ROS2_WORKSPACE}"
        target: "${ROS2_WORKSPACE:?set ROS2_WORKSPACE}"
```

对应 `.env.example` 示例（复制为 `.env` 后填写真实绝对路径，不使用字面量 `~`）：

```dotenv
ROS2_WORKSPACE=/home/wdfk/share/ros2-docker
```

在保存 Compose 配置的目录检查：

```bash
docker compose config --quiet
docker compose config --images
docker compose config
```

需要新建容器且确认没有同名现有容器时，才执行 `docker compose up -d`。Compose 不能直接接管一个用 `docker run` 创建且同名的容器；也不要为迁移直接删除其中已安装的 APT 依赖。现有容器继续使用 `docker exec` 即可。若采用快照或 Dockerfile 重建，先完成 [备份](operations.md#5-镜像备份与迁移) 并独立验证新容器。

## 6. 网络及设备边界

默认 bridge 网络满足包下载和本地容器内测试。不默认开启 `--network host`、`--privileged`、`--device` 或额外 capabilities。Docker 内 ROS 2 发现其他设备涉及 DDS、网络与域设置；本次 44 项测试没有验证跨容器 DDS 或真实硬件。
