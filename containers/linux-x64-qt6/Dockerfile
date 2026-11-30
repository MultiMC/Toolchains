# syntax=docker/dockerfile:1
# MultiMC lin64-qt6 toolchain: builds the Linux x86_64 Launcher against the distribution's
# Qt 6, from primary sources only:
#
#   docker build -t multimc/toolchains/linux-x64-qt6:dev .
#
# The base is Debian 13, pinned by digest. Its Qt is what makes the build's Qt floor: the
# Launcher runs on the system's Qt, and needs at least the Qt it was built against (the
# Design repo's Updater.md, Qt 6 variants). See README.md before changing the base.

FROM debian@sha256:3cda3ca472ce45507a5109c6a3907093e24d9ae67d55954c9a07a45665dafba2
ENV LANG=C.UTF-8 DEBIAN_FRONTEND=noninteractive

# Qt 6's qtbase (Core, Gui, Widgets, Network, Concurrent, Xml, DBus, OpenGL, Test) and
# qtsvg, with the compiler and tools the build steps use
RUN apt-get update && apt-get install -y --no-install-recommends \
        g++ make cmake git ca-certificates \
        qt6-base-dev qt6-svg-dev libgl-dev zlib1g-dev \
    && rm -rf /var/lib/apt/lists/*

# A javac that can still emit -target 7 (the Launcher's jars; Debian 13's JDKs can't).
# Temurin 8u504-b01, the same build the macos-osx64 image has; the checksum is that file's.
ADD --checksum=sha256:9c70e102f527ac674ac2fe9c7d47b9a04e2d19842ba5ab8e9b33f368bbadfaea \
    https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u504-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u504b01.tar.gz /tmp/jdk8.tar.gz
RUN mkdir -p /opt/jdk8 && tar -C /opt/jdk8 --strip-components=1 -xzf /tmp/jdk8.tar.gz && rm /tmp/jdk8.tar.gz
ENV PATH=/opt/jdk8/bin:$PATH JAVA_HOME=/opt/jdk8

RUN g++ --version && cmake --version && qmake6 -query QT_VERSION && javac -version
LABEL org.opencontainers.image.title="MultiMC lin64-qt6 toolchain"
# Links the package to its repository when it is first published on ghcr.io
LABEL org.opencontainers.image.source="https://github.com/MultiMC/Toolchains"
