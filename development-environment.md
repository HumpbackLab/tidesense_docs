# TideSense 与 TideSense Nano 开发环境

两款设备共用同一份源码目录、Podman 开发镜像和 TideConfigurator。只需连接设备、预览或部署发布包时，直接按[快速入门启动 TideConfigurator](quick-tutorial.md#tideconfigurator) 即可。

## 使用 Podman（推荐）

在 Ubuntu 电脑上执行。已有源码时直接进入 `tidesense` 根目录，从 `podman pull` 开始。

```bash
sudo apt update
sudo apt install -y git podman
git clone https://github.com/HumpbackLab/tidesense.git
cd tidesense
podman pull ghcr.io/humpbacklab/tidesense-dev:ubuntu24.04
./setup.sh
```

`./setup.sh` 使用上面拉取的镜像启动容器，工作目录是仓库根目录。平时重新进入只需执行 `./setup.sh`。更新镜像时，先退出容器，再在电脑上重跑最后两条命令。切换板型无需重新拉取镜像。

## 按板型编译固件（可选）

在开发容器的仓库根目录按板型选择一组命令。每组的第一条命令会按对应板型的清单克隆源码仓库。

### TideSense Nano（Hi3516CV610）

```bash
./scripts/repo_clone.sh --gitclone ./scripts/nano.xml
JOBS=4 bash scripts/nano/build.sh all
```

完整构建时，脚本也会按 `scripts/nano.xml` 补齐缺少的仓库。以后重新编译，只需执行第二条命令。

发布包为 `install/nano/tidesense-nano.tar.gz`。解压后按[串口烧写教程](nano-serial-flashing.md)写入 SPI NOR。

### TideSense（SG2002）

```bash
./scripts/repo_clone.sh --gitclone ./scripts/subtree.xml
source build/envsetup_soc.sh
defconfig sg2002_tidesense_arm64_sd
clean_all
build_all
```

将生成的 `install/soc_sg2002_tidesense_arm64_sd/tidesense-sdcard.img` 写入 SD 卡。

两款设备启动后，按[快速入门](quick-tutorial.md#usb-rndis)配置 USB 网络并连接 TideConfigurator。

## 可选：在 Ubuntu 24.04 x86_64 上直接安装依赖

若要直接在电脑上运行配置器，请先在 `tidesense` 根目录执行 `git clone https://github.com/HumpbackLab/tide_configurator.git`。已有 `tide_configurator/` 时跳过这一步。

安装 [SDK 基础镜像配方](https://github.com/HumpbackLab/tidesense/blob/master/scripts/dev-image/Containerfile.base) 中的常用系统工具：

```bash
sudo apt update
sudo apt install -y --no-install-recommends \
  autoconf automake bc binutils bison build-essential bzip2 ccache cmake \
  cpio device-tree-compiler dosfstools e2fsprogs file flex gawk gettext \
  git git-lfs libelf-dev libncurses-dev libssl-dev libtool libudev-dev \
  libusb-1.0-0-dev libxml2-dev lz4 mtools ninja-build openssh-client \
  patch pkg-config python3 python3-dev python3-pip python3-setuptools \
  python3-venv python3-yaml python3-jinja2 python3-colorama \
  python-is-python3 rsync sshpass swig tar texinfo unzip wget xz-utils zip \
  zlib1g-dev kmod libpcre3 squashfs-tools podman catatonit xxd ca-certificates curl gnupg
```

添加 ROS 2 软件源，再安装所选发行版的开发包；SDK 不限定 ROS 2 发行版：

```bash
sudo install -d -m 0755 /usr/share/keyrings
curl -fsSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key | \
  sudo tee /usr/share/keyrings/ros-archive-keyring.gpg > /dev/null
echo 'deb [arch=amd64 signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu noble main' | \
  sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
sudo apt update
ROS_DISTRO=jazzy  # 可改为 Ubuntu 24.04 上可用的 ROS 2 发行版
sudo apt install -y --no-install-recommends \
  "ros-$ROS_DISTRO-ros-base" "ros-$ROS_DISTRO-rmw-cyclonedds-cpp" ros-dev-tools
export TIDESENSE_ROS_SETUP="/opt/ros/$ROS_DISTRO/setup.bash"
```

SchurVINS 使用 Boost 1.74 头文件；Ubuntu 24.04 可按镜像的方式单独提取：

```bash
BOOST_DIR="$HOME/.local/share/tidesense-boost-1.74"
mkdir -p "$BOOST_DIR"
curl -fsSL https://archive.ubuntu.com/ubuntu/pool/main/b/boost1.74/libboost1.74-dev_1.74.0-14ubuntu3_amd64.deb \
  -o "$BOOST_DIR/libboost1.74-dev.deb"
dpkg-deb --fsys-tarfile "$BOOST_DIR/libboost1.74-dev.deb" | \
  tar --no-same-owner --no-same-permissions --no-overwrite-dir -xf - -C "$BOOST_DIR"
export BOOST_HEADERS="$BOOST_DIR/usr/include/boost"
```

按镜像使用的版本安装 [Node.js 22](https://nodejs.org/en/download/archive/v22)，再安装 TideConfigurator 的 Python 和前端依赖：

```bash
NODE_VERSION=v22.23.4
NODE_DIR="$HOME/.local/opt/node-$NODE_VERSION"
mkdir -p "$NODE_DIR"
curl -fsSL "https://nodejs.org/dist/$NODE_VERSION/node-$NODE_VERSION-linux-x64.tar.xz" | \
  tar -xJ --strip-components=1 -C "$NODE_DIR"
export PATH="$NODE_DIR/bin:$PATH"
python3 -m venv --system-site-packages tide_configurator/.venv
source tide_configurator/.venv/bin/activate
python3 -m pip install pycryptodome -r tide_configurator/requirements.txt
npm --prefix tide_configurator/frontend ci
npm --prefix tide_configurator/frontend run build
```

直接安装后，在当前终端执行 `./tide_configurator/run.sh`，浏览器打开 <http://127.0.0.1:8765>。新开终端时，先执行 `source tide_configurator/.venv/bin/activate`。查看实时轨迹还需执行 `source "$TIDESENSE_ROS_SETUP"`。
