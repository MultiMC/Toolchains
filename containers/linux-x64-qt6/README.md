# linux-x64-qt6: lin64-qt6 toolchain

Image `multimc/toolchains/linux-x64-qt6:dev`: builds the Linux x86_64 Launcher against
Qt 6, from primary sources only. hopper's `launcher/steps/linux.sh` has the build steps.

    docker build -t multimc/toolchains/linux-x64-qt6:dev .

| Piece | From |
|-------|------|
| base | `debian:13` (13.8), pinned by digest |
| Qt 6.8.2 (qtbase, qtsvg), g++ 14.2, CMake 3.31.6, git, zlib | Debian 13's packages, as they are when the image is built |
| `/opt/jdk8`: Temurin JDK 8u504-b01, a javac that can still emit `-target 7` | Adoptium's release on github.com, checksum pinned in the Dockerfile (the same file as `../macos-osx64/tarballs`) |

## The base decides what the build runs on

The Linux builds run on the system's Qt, and a build needs at least the Qt it was made
against: the loader refuses an older one (the Design repo's `Updater.md`, Qt 6 variants). So
this image's Qt is the build's floor, Qt 6.8, and a newer base raises it for every user.
Debian 13 is the oldest stable distribution with that Qt. The glibc and libstdc++ the build
ends up needing (glibc 2.38, GLIBCXX 3.4.32) come with the base; every distribution with
Qt 6.8 has at least those.

Debian builds its Qt without `no_direct_extern_access`; Arch, for one, builds it with. An
executable built here without `-mno-direct-extern-access` doesn't start on such a Qt
("copy relocation against non-copyable protected symbol"). The Launcher's build sets the flag
itself, so check a build from a changed image on both kinds of system.

Verified 2026-11-30: builds the Launcher's `qt6` branch (4bf3d9e0, with the flag above) with
all 31 tests passing; hopper's compatibility gate measures x86_64, glibc 2.38, GLIBCXX
3.4.32, Qt 6.8, no private Qt API; the build starts on Arch-based CachyOS with Qt 6.12.
