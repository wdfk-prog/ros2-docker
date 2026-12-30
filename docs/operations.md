# 日常操作、开发与迁移

[返回 README](../README.md) ｜ [构建与测试](../BUILD.md) ｜ [Docker 配置](docker-configuration.md)

## 1. 容器生命周期

以下命令均在 Ubuntu 宿主机执行。

```bash
# 查看名称、状态、镜像
docker ps -a --filter name=ros2-rolling-dev

# 核对工作区映射与资源设置
docker inspect --format '{{range .Mounts}}{{println .Source "->" .Destination}}{{end}}' ros2-rolling-dev
docker inspect --format '{{.HostConfig.Memory}} {{.HostConfig.MemorySwap}}' ros2-rolling-dev

# 容器关闭后才执行启动
docker start ros2-rolling-dev

# 正常开发以普通用户进入
docker exec -it -u ubuntu -e HOME=/home/ubuntu ros2-rolling-dev bash
```

在容器里使用 `exit` 只关闭当前 shell，不会停止以 sleep infinity 运行的持久容器。如果宿主机提示符仍为 `ubuntu@<容器ID>` 或 `root@<容器ID>`，说明尚未回到宿主机，Docker CLI 和宿主机 systemd 日志不一定可用。

需要安装系统依赖时，从宿主机另开窗口执行：

```bash
docker exec -it -u root ros2-rolling-dev bash
```

不必为 ubuntu 设置 sudo 密码。安装结束后退出 root shell，切回普通用户进行源码构建。宿主机 UID/GID=1000 时，普通用户和共享目录所有者匹配。

暂时不用时，先结束容器内正在运行的构建、测试和 shell，再在宿主机：

```bash
docker stop ros2-rolling-dev
```

重新 `docker start` 会保留容器可写层的依赖和配置。删除并重建容器则不会保留这些内容。

## 2. VS Code 源码导航

推荐宿主机使用 VS Code Remote-SSH，打开完整工作区：

```text
~/share/ros2-docker
```

容器内编译数据库位置：

```text
.rolling/build/diff_drive_controller/compile_commands.json
.rolling/build/controller_manager/compile_commands.json
.rolling/build/hardware_interface/compile_commands.json
```

在容器内检查：

```bash
ls -l .rolling/build/diff_drive_controller/compile_commands.json
head -n 12 .rolling/build/diff_drive_controller/compile_commands.json
```

同一绝对路径的 bind mount 使本地源码路径在编译数据库中可以复用；但容器内部的 `/opt/ros/rolling/include`、生成头和编译器是否在 VS Code 当前 extension host 可见，仍取决于编辑器运行环境。宿主机 Remote-SSH 不会自动获得容器的系统目录或编译器。

如果需要完整 C/C++ IntelliSense，可在 VS Code 连接 Ubuntu 宿主机后，通过 Dev Containers 扩展选择 **Attach to Running Container**，选中 `ros2-rolling-dev`，打开同一工作区。扩展实际运行在容器中时，可同时访问容器头文件和本地源码。该编辑器接入方式为推荐配置，未在本次现场记录中验收。

例如使用 Microsoft C/C++ 扩展的独立 `.vscode/c_cpp_properties.json` 配置模板：

```json
{
  "configurations": [
    {
      "name": "ROS2 Rolling - diff_drive_controller",
      "compilerPath": "/usr/bin/g++",
      "compileCommands": "${workspaceFolder}/.rolling/build/diff_drive_controller/compile_commands.json",
      "intelliSenseMode": "linux-gcc-x64"
    }
  ],
  "version": 4
}
```

以编译数据库中的真实编译参数、C++ 标准及宏为准。其他包配置使用其对应数据库。不要用一个控制器的编译数据库假定所有包都具备相同宏、include 路径和编译标准。容器环境中的精确配置需以编译器实际路径及数据库为准。

4 GiB 虚拟机编译期间建议关闭无关 VS Code 窗口或暂停大型索引；历史 OOM 记录中 cpptools-srv2 曾使用约 804 MiB 匿名 RSS。编辑器导航与源码构建是两个独立验收项。

## 3. 文件权限与磁盘

```bash
# 宿主机：只检查、不要盲目递归修改权限
ls -ld "$HOME/share/ros2-docker" "$HOME/share/ros2-docker/.rolling"
docker system df
df -h /
```

若之前用 root 编译，先核对实际生成目录的 ownership。只在确认 `.rolling/` 是本工作区独立构建产物、且没有构建进程运行时，针对确认需要修复的生成文件/目录修改 owner；不对共享目录或全部源码执行全局 chown/chmod。

Docker 显示的映像使用空间、可回收构建缓存和虚拟机剩余空间并非同一指标。历史构建缓存清理回收 6.611 GB 的 cache 记录，但不保证磁盘可用空间恰好增长同一数值。

```bash
docker system df -v
docker buildx du
```

仅在确认不再需要构建缓存时，可手工执行 `docker buildx prune --all`。这会丢失构建缓存并使后续镜像重建更慢。不要运行未限定范围的 `docker system prune -a --volumes`，也不要手工删除 Docker/containerd 数据目录。旧 ROS1 开发容器即使处于 Exited 状态也有保留价值。

## 4. 版本记录

Rolling 包和 master 源码每天可能变化。以下清单建议归档在环境仓库发布记录或本机独立目录（不把凭据包含进去）。

宿主机：

```bash
cd "$HOME/share/ros2-docker"
docker version
docker image inspect ros:rolling-ros-base-resolute --format '{{json .RepoDigests}}'

# 记录实际源码提交，不只记录分支名称
git -C ros2_control rev-parse HEAD
git -C ros2_controllers rev-parse HEAD
git -C control_toolbox rev-parse HEAD
git -C realtime_tools rev-parse HEAD
git -C control_msgs rev-parse HEAD
git -C ros2_control_cmake rev-parse HEAD
```

在容器内：

```bash
cat /etc/os-release
gcc --version
g++ --version
cmake --version

# 保存实际已安装软件包及版本清单（只输出 installed 行）
dpkg-query -W -f='${db:Status-Abbrev}\t${Package}\t${Version}\n' 'ros-rolling-*' | grep '^ii '

# 核对关键构建配置
grep -E '^(CMAKE_BUILD_TYPE|CMAKE_CXX_FLAGS_DEBUG|BUILD_TESTING):' .rolling/build/controller_manager/CMakeCache.txt
grep -E '^(CMAKE_BUILD_TYPE|CMAKE_CXX_FLAGS_DEBUG|BUILD_TESTING):' .rolling/build/diff_drive_controller/CMakeCache.txt
```

完整复现还需要相关系统依赖版本和可用的仓库快照/镜像。在基线环境稳定后，不建议日常自动升级 Rolling，只在明确的更新窗口重新检查依赖和测试。

## 5. 镜像备份与迁移

实际开发依赖是在现有容器内通过 APT 和 rosdep 安装的，**直接 docker save 官方基础镜像不会保存这些改动**。优先将确定的依赖和版本整理成 Dockerfile/可重复安装流程。需要临时备份当前经过验证的可写层时，可以额外建立本地快照；下面为迁移示例，未执行。

前置检查：确保无编译进程、结束开发 shell；确认容器内无私有密钥、token、缓存凭据或不应保存的秘密。不要将未审计的快照发布到公共仓库。

```bash
# 宿主机：确认快照名称不存在，保留原容器
docker image ls ros2-rolling-dev
docker stop ros2-rolling-dev

# 快照包含容器可写层，不包含 bind mount 的源码/编译产物
docker commit ros2-rolling-dev ros2-rolling-dev:baseline-20261230

# 校验本地镜像存在，再导出到独立目录
docker image inspect ros2-rolling-dev:baseline-20261230
mkdir -p "$HOME/docker-images"
cd "$HOME/docker-images"
docker save -o ros2-rolling-dev-baseline-20261230.tar ros2-rolling-dev:baseline-20261230
sha256sum ros2-rolling-dev-baseline-20261230.tar > ros2-rolling-dev-baseline-20261230.tar.sha256

# 恢复原容器
docker start ros2-rolling-dev
```

在目标 Ubuntu 宿主机复制归档与 SHA256 文件，再执行：

```bash
sha256sum -c ros2-rolling-dev-baseline-20261230.tar.sha256
docker load -i ros2-rolling-dev-baseline-20261230.tar
docker image inspect ros2-rolling-dev:baseline-20261230
```

镜像校验通过后，依据 [Docker 配置](docker-configuration.md#4-持久开发容器) 新建目标容器，将基础镜像名称替换为快照 tag。工作区源码通过独立 Git 仓库同步。换目录或换机器后 CMake 缓存和生成文件可能包含旧绝对路径，应新建 `.rolling` 构建目录并重新验证，不把旧构建结果作为可移植安装包。

安全顺序：先保留旧容器 → 验证新镜像、源码闭包和测试 → 再决定是否删除旧容器。Compose、GHCR 发布、CI 和 Pages 文档构建未部署，不在本次快照迁移结果中。
