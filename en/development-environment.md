---
title: TideSense and TideSense Nano Development Environment
description: Use one Podman image for both boards, run TideConfigurator and build either the Nano SPI NOR firmware or the TideSense SD card image.
---

# TideSense and TideSense Nano Development Environment

Both boards share one source tree, Podman image and TideConfigurator installation. To connect, preview or deploy a release package, follow [Start TideConfigurator](quick-tutorial.md#tideconfigurator) in the quick start.

## Use Podman (recommended)

Run these commands on Ubuntu. If you already have the source, go to the `tidesense` root and start with `podman pull`.

```bash
sudo apt update
sudo apt install -y git podman
git clone https://github.com/HumpbackLab/tidesense.git
cd tidesense
podman pull ghcr.io/humpbacklab/tidesense-dev:ubuntu24.04
./setup.sh
```

`./setup.sh` starts the container from the image you just pulled and opens a shell at the repository root. Run `./setup.sh` alone to return later. To update the image, exit the container and repeat the last two commands on the host. You can switch boards without pulling the image again.

## Build firmware for your board (optional)

Choose one set of commands below and run it from the repository root in the development container. The first command clones the repositories listed in the manifest for your board.

### TideSense Nano (Hi3516CV610)

```bash
./scripts/repo_clone.sh --gitclone ./scripts/nano.xml
JOBS=4 bash scripts/nano/build.sh all
```

The full build also checks `scripts/nano.xml` and fetches any missing repositories. For subsequent builds, run only the second command.

Extract `install/nano/tidesense-nano.tar.gz` and follow the [UART flashing guide](nano-serial-flashing.md) to write the SPI NOR flash.

### TideSense (SG2002)

```bash
./scripts/repo_clone.sh --gitclone ./scripts/subtree.xml
source build/envsetup_soc.sh
defconfig sg2002_tidesense_arm64_sd
clean_all
build_all
```

Write the resulting `install/soc_sg2002_tidesense_arm64_sd/tidesense-sdcard.img` to an SD card.

Once either board boots, follow the [quick start](quick-tutorial.md#usb-rndis) to set up USB networking and connect with TideConfigurator.

## Optional native installation on Ubuntu 24.04 x86_64

To run TideConfigurator directly on the host, run `git clone https://github.com/HumpbackLab/tide_configurator.git` from the `tidesense` root first. Skip this step if `tide_configurator/` already exists.

Install the common system tools from the [SDK base image recipe](https://github.com/HumpbackLab/tidesense/blob/master/scripts/dev-image/Containerfile.base):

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

Add the ROS 2 package repository and install the development packages for your chosen distribution. The SDK does not require a specific ROS 2 distribution:

```bash
sudo install -d -m 0755 /usr/share/keyrings
curl -fsSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key | \
  sudo tee /usr/share/keyrings/ros-archive-keyring.gpg > /dev/null
echo 'deb [arch=amd64 signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu noble main' | \
  sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
sudo apt update
ROS_DISTRO=jazzy  # Change to another ROS 2 distribution available for Ubuntu 24.04 if needed
sudo apt install -y --no-install-recommends \
  "ros-$ROS_DISTRO-ros-base" "ros-$ROS_DISTRO-rmw-cyclonedds-cpp" ros-dev-tools
export TIDESENSE_ROS_SETUP="/opt/ros/$ROS_DISTRO/setup.bash"
```

SchurVINS uses Boost 1.74 headers. On Ubuntu 24.04, extract them separately as the development image does:

```bash
BOOST_DIR="$HOME/.local/share/tidesense-boost-1.74"
mkdir -p "$BOOST_DIR"
curl -fsSL https://archive.ubuntu.com/ubuntu/pool/main/b/boost1.74/libboost1.74-dev_1.74.0-14ubuntu3_amd64.deb \
  -o "$BOOST_DIR/libboost1.74-dev.deb"
dpkg-deb --fsys-tarfile "$BOOST_DIR/libboost1.74-dev.deb" | \
  tar --no-same-owner --no-same-permissions --no-overwrite-dir -xf - -C "$BOOST_DIR"
export BOOST_HEADERS="$BOOST_DIR/usr/include/boost"
```

Install [Node.js 22](https://nodejs.org/en/download/archive/v22) using the version from the development image, then install TideConfigurator's Python and frontend dependencies:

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

After the native installation, run `./tide_configurator/run.sh` in the same terminal and open <http://127.0.0.1:8765>. In a new shell, run `source tide_configurator/.venv/bin/activate` first. For the live trajectory, also run `source "$TIDESENSE_ROS_SETUP"`.
