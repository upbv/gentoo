# Gentoo Linux 安装指南（OpenRC · BIOS · VMware）

![Gentoo](https://img.shields.io/badge/Gentoo-Linux-54487A?logo=gentoo&logoColor=white)
![Init](https://img.shields.io/badge/init-OpenRC-4B8BBE)
![Boot](https://img.shields.io/badge/boot-BIOS%20%2B%20GRUB-555555)
![Kernel](https://img.shields.io/badge/kernel-6.18.67-333333)
![Desktop](https://img.shields.io/badge/desktop-Xfce%204.20-2284F2)
![SDDM](https://img.shields.io/badge/display%20manager-SDDM%200.21-3B4252)

> [!NOTE]
> 本指南记录了一次实际执行并验证通过的 Gentoo Linux 安装过程：在 VMware 虚拟机中从官方 LiveCD 启动，使用 `stage3-amd64-openrc` 安装到 20 GiB 磁盘，传统 BIOS + GRUB 引导，OpenRC 初始化系统，并安装 **Xfce 4.20 + SDDM** 桌面环境。

## 目录

- [环境信息](#环境信息)
- [安装流程总览](#安装流程总览)
- [1. 启动 LiveCD 并确认环境](#1-启动-livecd-并确认环境)
- [2. 分区、格式化与挂载](#2-分区格式化与挂载)
- [3. 下载并校验 stage3](#3-下载并校验-stage3)
- [4. 配置 make.conf、Portage 与 fstab](#4-配置-makeconfportage-与-fstab)
- [5. chroot 内同步 Portage 树](#5-chroot-内同步-portage-树)
- [6. 安装内核、GRUB 与工具](#6-安装内核grub-与工具)
- [7. 配置 GRUB 引导](#7-配置-grub-引导)
- [8. 系统基础配置（密码、SSH、服务、时间）](#8-系统基础配置密码ssh服务时间)
- [9. 卸载并重启](#9-卸载并重启)
- [10. 验证安装结果](#10-验证安装结果)
- [11. 安装 Xfce 桌面与 SDDM](#11-安装-xfce-桌面与-sddm)
- [常见问题与踩坑记录](#常见问题与踩坑记录)
- [参考链接](#参考链接)

## 环境信息

| 项目 | 值 |
| --- | --- |
| 虚拟机 | VMware Workstation（2 vCPU / 4 GiB RAM / 20 GiB SCSI 磁盘） |
| 引导固件 | 传统 BIOS（`/sys/firmware/efi` 不存在） |
| 安装介质 | Gentoo LiveCD（`gentoo.iso`，Live 内核 6.18.28） |
| 目标磁盘 | `/dev/sda` |
| 分区方案 | MBR（msdos）：sda1 15G ext4 `/`、sda2 488M vfat `/boot`、sda3 4.5G swap |
| 网络 | VMware NAT（vmnet8），网卡 `ens33`，DHCP 自动获取 |
| 安装后 IP | `192.168.100.159`（LiveCD 阶段为 `.158`，DHCP 重启后可能变化） |
| stage3 | `stage3-amd64-openrc-20261206T170153Z.tar.xz` |
| Portage 快照 | `gentoo-20261214.tar.xz`（`emerge-webrsync`，GPG 校验通过） |
| 内核 | `sys-kernel/gentoo-kernel-bin` 6.18.67 + dracut initramfs |
| 引导器 | GRUB 2.16-r2（`i386-pc`，安装到 `/dev/sda` MBR） |
| init 系统 | OpenRC |
| Profile | 基础安装 `default/linux/amd64/23.0` → 桌面安装 `default/linux/amd64/23.0/desktop` |
| 桌面环境 | Xfce 4.20 + SDDM 0.21（X11，modesetting + glamor） |
| 主机名 / 时区 | `gentoo` / `Asia/Shanghai`（硬件时钟 UTC） |
| 登录账号 | `root` / `login`（SSH）；`puppy` / `login`（桌面图形登录，wheel/audio/video/input/usb/render 组） |

### 分区与 UUID

| 分区 | 大小 | 文件系统 | 挂载点 | UUID |
| --- | --- | --- | --- | --- |
| `/dev/sda1` | 15 GiB | ext4（label `gentoo`） | `/` | `48ab7567-f0e9-4326-af78-7690b7fd16b5` |
| `/dev/sda2` | 488 MiB | vfat（label `BOOT`） | `/boot` | `EB4A-E63B` |
| `/dev/sda3` | 4.5 GiB | swap（label `swap`） | — | `f5c36537-c48a-4b5b-a98f-96c680a2bf56` |

## 安装流程总览

1. 启动 LiveCD，确认引导模式与磁盘设备
2. 分区、格式化、挂载分区和 swap
3. 下载并校验 stage3，解压到 `/mnt/gentoo`
4. 写入 `make.conf`、`fstab`、时区、主机名、DNS
5. 挂载 `/proc` `/sys` `/dev`，进入 chroot 同步 Portage 树
6. 安装二进制内核、GRUB、dosfstools
7. 安装 GRUB 到 MBR 并生成 `grub.cfg`
8. 设置 root 密码、SSH、服务、时钟
9. 卸载并重启进入新系统
10. SSH 验证挂载、网络、服务
11. 切换 desktop profile，安装 Xfce + SDDM，配置桌面用户与图形登录

## 1. 启动 LiveCD 并确认环境

从 LiveCD 启动后，以 `root` 登录（SSH 或虚拟机控制台）。

```bash
uname -a
# Linux livecd 6.18.28 ... x86_64

ls /sys/firmware/efi 2>/dev/null && echo "UEFI" || echo "BIOS"
# BIOS

lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT
ip -br a
```

> [!IMPORTANT]
> 分区和格式化会清空磁盘数据。开始前务必用 `lsblk` / `blkid` 确认目标磁盘确实是 `/dev/sda`，不要操作错盘。

> [!TIP]
> LiveCD 刚启动时 `sshd` 可能要等几分钟才可用；如果 SSH 连接被重置或拒绝，稍等片刻再试。

## 2. 分区、格式化与挂载

```bash
parted -s /dev/sda mklabel msdos \
  mkpart primary ext4 1MiB 15361MiB \
  mkpart primary fat32 15361MiB 15849MiB \
  mkpart primary linux-swap 15849MiB 100% \
  set 1 boot on

partprobe /dev/sda
udevadm settle

mkfs.ext4 -F -L gentoo /dev/sda1
mkfs.vfat -F 32 -n BOOT /dev/sda2
mkswap -L swap /dev/sda3

mount /dev/sda1 /mnt/gentoo
mkdir -p /mnt/gentoo/boot        # 必须在挂载根分区之后再创建
mount /dev/sda2 /mnt/gentoo/boot
swapon /dev/sda3
```

> [!TIP]
> 一定要**先挂载** `/dev/sda1` 到 `/mnt/gentoo`，再创建 `/mnt/gentoo/boot`。如果提前创建，挂载根分区后该目录会被覆盖隐藏，随后挂载 boot 分区会报 `mount point does not exist`。

确认结果：

```bash
lsblk -o NAME,SIZE,FSTYPE,LABEL,UUID,MOUNTPOINT
df -hT /mnt/gentoo /mnt/gentoo/boot
```

> [!NOTE]
> MBR 第一个分区从 1 MiB 开始，给 GRUB 的 `core.img` 留出足够空间（sectors 1–2047 的 gap），无需单独的 BIOS Boot 分区。

## 3. 下载并校验 stage3

```bash
BASE=https://mirrors.tuna.tsinghua.edu.cn/gentoo/releases/amd64/autobuilds/current-stage3-amd64-openrc
F=stage3-amd64-openrc-20261206T170153Z.tar.xz

cd /mnt
curl -fSL -o "$F" "$BASE/$F"
curl -fsSL -o "$F.sha256" "$BASE/$F.sha256"

sha256sum -c "$F.sha256"   # 输出 stage3-...tar.xz: OK
xz -t "$F" && echo "ARCHIVE OK"

tar xpJf "/mnt/$F" -C /mnt/gentoo \
  --xattrs --xattrs-include='*.*' --numeric-owner
```

> [!WARNING]
> **务必先校验再解压！** 本次安装中，原先放在 `/` 下的 `stage3-amd64-openrc-20261101T164556Z.tar.xz`（269 MB）与另一份副本 sha256 完全一致，但 `xz -t` 报 `压缩数据已损坏`，解压会中途失败并留下残缺的根文件系统。遇到损坏包时不要尝试继续修补，直接重新下载并校验。

> [!NOTE]
> `.sha256` 文件是 PGP 签名文本，`sha256sum -c` 会提示 `N lines are improperly formatted`，只要看到 `stage3-...tar.xz: OK` 即校验通过。更严格的校验可以先 `gpg --verify` 再核对摘要。

查看解压后的 `make.conf` 与 binhost 配置：

```bash
cat /mnt/gentoo/etc/portage/make.conf
cat /mnt/gentoo/etc/portage/binrepos.conf/gentoo.conf
```

## 4. 配置 make.conf、Portage 与 fstab

### 4.1 make.conf

向 `/mnt/gentoo/etc/portage/make.conf` 追加：

```ini
MAKEOPTS="-j3"
GENTOO_MIRRORS="https://distfiles.gentoo.org"
GRUB_PLATFORMS="pc"
```

> [!TIP]
> 本机是 BIOS 引导，所以 `GRUB_PLATFORMS="pc"`；同时这样能直接使用官方 binhost 预编译的 GRUB（默认包含 `grub_platforms_efi-64`，不含 `pc` 时会被忽略并退回源码编译）。UEFI 系统应改为 `GRUB_PLATFORMS="efi-64"`。

### 4.2 二进制包源（可选，国内加速）

编辑 `/mnt/gentoo/etc/portage/binrepos.conf/gentoo.conf`，把 `sync-uri` 换成清华镜像：

```ini
[gentoo]
priority = 1
sync-uri = https://mirrors.tuna.tsinghua.edu.cn/gentoo/releases/amd64/binpackages/23.0/x86-64
location = /var/cache/binhost/gentoo
verify-signature = true
```

### 4.3 fstab

写入 `/mnt/gentoo/etc/fstab`（使用上面各分区的实际 UUID）：

```text
UUID=48ab7567-f0e9-4326-af78-7690b7fd16b5  /      ext4  defaults,noatime  0 1
UUID=EB4A-E63B                             /boot  vfat  defaults,noatime  0 2
UUID=f5c36537-c48a-4b5b-a98f-96c680a2bf56  none   swap  sw                0 0
```

> [!NOTE]
> `/boot` 是 vfat，`fsck` pass 设为 2 需要 `fsck.vfat`，安装阶段会装上 `sys-fs/dosfstools`。若不想在启动时检查 vfat，可把最后两个字段改为 `0 0`。

### 4.4 主机名、时区、时钟、DNS

```bash
G=/mnt/gentoo

echo gentoo > "$G/etc/hostname"
sed -i 's/^hostname=.*/hostname="gentoo"/' "$G/etc/conf.d/hostname"

echo "Asia/Shanghai" > "$G/etc/timezone"
ln -sf /usr/share/zoneinfo/Asia/Shanghai "$G/etc/localtime"
sed -i 's/^clock=.*/clock="UTC"/' "$G/etc/conf.d/hwclock"

cp -L /etc/resolv.conf "$G/etc/resolv.conf"
```

### 4.5 挂载 chroot 伪文件系统

```bash
mount -t proc proc /mnt/gentoo/proc
mount --rbind /sys /mnt/gentoo/sys && mount --make-rslave /mnt/gentoo/sys
mount --rbind /dev /mnt/gentoo/dev && mount --make-rslave /mnt/gentoo/dev
```

> [!IMPORTANT]
> 进入 chroot 前必须挂载 `/proc`、`/sys`、`/dev`。缺少 `/dev` 时 `chroot /mnt/gentoo` 会直接报错：
> `Failed to validate a sane '/dev' ... Error: Failed to get a list of valid profiles`。

## 5. chroot 内同步 Portage 树

```bash
chroot /mnt/gentoo /bin/bash
source /etc/profile
emerge-webrsync
```

> [!NOTE]
> **snapshot 是干嘛的？**
> `snapshot` 指 Portage 的 ebuild 软件包树快照（`/var/db/repos/gentoo`）。stage3 只包含基础系统二进制，`/var/db/repos/gentoo` 是空的，没有软件仓库索引，`emerge` 无法解析依赖或安装任何新包。`emerge-webrsync` 会从镜像下载 `gentoo-YYYYMMDD.tar.xz` 快照（本次约 50 MB / 133k 个文件）并用 Gentoo 发布密钥做 GPG 验证，解压到 `/var/db/repos/gentoo`。也可以改用 `emerge --sync`（rsync，增量但首次较慢）。

本次同步结果：

```text
[ INFO] File .../gentoo-20261214.tar.xz verified successfully against the signature ...
[ INFO] - status: OpenPGPSignatureStatus.GOOD
[ INFO] - valid: True, trusted: True
```

## 6. 安装内核、GRUB 与工具

先让 `installkernel` 生成 initramfs：

```bash
mkdir -p /etc/portage/package.use
cat > /etc/portage/package.use/installkernel <<'EOF'
>=sys-kernel/installkernel-70-r1 dracut
EOF
```

安装软件包（优先使用 binhost 二进制包）：

```bash
emerge -uDN @world \
  sys-kernel/gentoo-kernel-bin \
  sys-boot/grub \
  sys-fs/dosfstools \
  --getbinpkg --binpkg-respect-use=y
```

> [!TIP]
> `--binpkg-respect-use=y` 会让 Portage 只使用 USE 匹配的二进制包，避免拉取不合适的预编译包。本次只有 `sys-kernel/installkernel` 和 `sys-boot/grub` 因 USE 不同而本地编译，其余全部来自镜像二进制包。

安装完成后 `/boot` 下会自动出现：

```text
/boot/vmlinuz-6.18.67-gentoo-dist-bin
/boot/initramfs-6.18.67-gentoo-dist-bin.img
/boot/System.map-6.18.67-gentoo-dist-bin
/boot/config-6.18.67-gentoo-dist-bin
```

> [!TIP]
> 可以用 `lsinitrd /boot/initramfs-*.img | grep -E 'mptspi|vmw_pvscsi|vfat'` 确认 initramfs 中包含存储控制器驱动；本机 `CONFIG_EXT4_FS=y` 是内置的，所以 initramfs 里不需要 `ext4.ko`。

## 7. 配置 GRUB 引导

```bash
sed -i 's|^#GRUB_CMDLINE_LINUX=""|GRUB_CMDLINE_LINUX="root=UUID=48ab7567-f0e9-4326-af78-7690b7fd16b5 rw"|' \
  /etc/default/grub

grub-install --target=i386-pc /dev/sda
grub-mkconfig -o /boot/grub/grub.cfg
```

预期输出：

```text
Installing for i386-pc platform.
Installation finished. No error reported.
Generating grub configuration file ...
Found theme: /boot/grub/themes/gentoo_glass/theme.txt
Found linux image: /boot/vmlinuz-6.18.67-gentoo-dist-bin
Found initrd image: /boot/initramfs-6.18.67-gentoo-dist-bin.img
done
```

检查生成的菜单项：

```bash
grep -nE 'menuentry|linux|initrd' /boot/grub/grub.cfg | head -20
```

> [!NOTE]
> Gentoo 的 `10_linux` 会自动探测根分区并添加 `root=UUID=...`，所以最终内核命令行里可能看到两个相同的 `root=UUID=...`（一个来自自动探测，一个来自 `GRUB_CMDLINE_LINUX`）。值相同，无副作用；末尾的 `rw` 会覆盖前面的 `ro`。

> [!IMPORTANT]
> 上面的命令仅适用于 **BIOS + MBR** 引导。UEFI 机器需要：vfat ESP 分区、`GRUB_PLATFORMS="efi-64"`、`grub-install --target=x86_64-efi --efi-directory=/boot --bootloader-id=gentoo`。

## 8. 系统基础配置（密码、SSH、服务、时间）

仍在 chroot 内执行：

```bash
# root 密码
echo "root:login" | chpasswd

# 生成 SSH 主机密钥
ssh-keygen -A

# 允许 root 密码登录（覆盖 Gentoo 默认 drop-in 中的 PasswordAuthentication no）
cat > /etc/ssh/sshd_config.d/10-root-login.conf <<'EOF'
PermitRootLogin yes
PasswordAuthentication yes
KbdInteractiveAuthentication yes
EOF
chmod 600 /etc/ssh/sshd_config.d/10-root-login.conf

# 启用服务
rc-update add sshd default
rc-update add dhcpcd default
```

> [!WARNING]
> `chpasswd` 会对过短的密码提示 `Weak password: too short.`，但仍会以 root 权限写入。`root:login` 仅适用于实验/内网环境，安装后请用 `passwd` 改成强密码。

> [!NOTE]
> OpenSSH 配置采用「先出现的值生效」。stage3 自带的 `/etc/ssh/sshd_config.d/9999999gentoo-pam.conf` 里写了 `PasswordAuthentication no`，因此自定义 drop-in 必须命名为 `10-*.conf` 这样字典序更靠前的文件才能覆盖它。可用 `sshd -T | grep -iE 'permitrootlogin|passwordauthentication'` 验证最终生效配置。

### 校准系统时钟与硬件时钟

LiveCD 会把 RTC 的本地时间当作 UTC，导致系统时间快 8 小时。设置正确 UTC 时间后写回 RTC：

```bash
date -u -s "2026-12-15 13:32:04"
hwclock --systohc --utc
date    # 应显示 CST（Asia/Shanghai）
```

## 9. 卸载并重启

```bash
sync
umount -R /mnt/gentoo/dev 2>/dev/null || umount -l /mnt/gentoo/dev
umount -R /mnt/gentoo/sys 2>/dev/null || umount -l /mnt/gentoo/sys
umount /mnt/gentoo/proc 2>/dev/null
umount /mnt/gentoo/boot
umount /mnt/gentoo
swapoff /dev/sda3 2>/dev/null

sync
reboot
```

> [!CAUTION]
> 重启前确认 `/mnt/gentoo`、`/mnt/gentoo/boot` 都已卸载且没有进程占用；否则可能写入不完整。卸载后可用 `mount | grep gentoo` 确认无残留。

> [!NOTE]
> 重启后 DHCP 可能分配新 IP（本次从 `192.168.100.158` 变为 `192.168.100.159`）。若 IP 变化，SSH 客户端会提示主机密钥不匹配（新系统的 host key 与 LiveCD 不同），先执行：
> `ssh-keygen -R 192.168.100.159` 再重新连接。

## 10. 验证安装结果

```bash
ssh root@192.168.100.159
```

```bash
hostname          # gentoo
uname -r          # 6.18.67-gentoo-dist-bin
cat /etc/gentoo-release   # Gentoo Base System release 2.18
date              # Tue Dec 15 21:36:47 CST 2026

lsblk -o NAME,SIZE,FSTYPE,LABEL,UUID,MOUNTPOINT
rc-service sshd status
rc-service dhcpcd status
rc-status
ip -br a
free -h
```

验证通过的状态：

| 检查项 | 结果 |
| --- | --- |
| 根文件系统 | `/dev/sda1` ext4 挂载在 `/`（15G） |
| boot | `/dev/sda2` vfat 挂载在 `/boot`（488M） |
| swap | `/dev/sda3` 4.5G 已启用 |
| 内核 | `6.18.67-gentoo-dist-bin` |
| 主机名 | `gentoo` |
| 时区 | CST（Asia/Shanghai） |
| 网络 | `ens33` 192.168.100.159/24，默认网关 192.168.100.2 |
| 服务 | `sshd`、`dhcpcd` 均为 started，无 failed 服务 |
| SSH | 0.0.0.0:22 / [::]:22 监听，root 密码登录成功 |
| 日志 | 无影响启动的错误（仅无线 regulatory.db 缺失等无害提示） |

## 11. 安装 Xfce 桌面与 SDDM

在基础系统验证通过后，以 root 通过 SSH 登录继续安装桌面。

| 组件 | 版本 / 软件包 |
| --- | --- |
| Profile | `default/linux/amd64/23.0/desktop` |
| 桌面 | Xfce 4.20（`xfce-base/xfce4-meta`、`x11-terms/xfce4-terminal`） |
| 显示管理器 | SDDM 0.21（`gui-apps/sddm`、`gui-apps/sddm-gentoo-config`） |
| Xorg | `x11-base/xorg-server` 21.1.26、`x11-base/xorg-drivers` |
| 字体 | `media-fonts/dejavu`、`media-fonts/noto-cjk` |
| 桌面用户 | `puppy` / `login`（wheel、audio、video、input、usb、render 组） |

### 11.1 切换 desktop profile 并预演

```bash
eselect profile set default/linux/amd64/23.0/desktop
eselect profile show

# 预演（不会真正安装）
emerge -puDN @world --getbinpkg --binpkg-respect-use=y
```

> [!TIP]
> desktop profile 会启用大量全局 USE（`X dbus elogind gtk gui opengl pipewire pulseaudio qt6 wayland ...`），触发一批已安装包重建。本次预演结果：`@world` 仅 147 个包（145 个二进制 + 2 个源码），几乎全部走 binhost，速度很快。

如果出现 USE 依赖缺失：

```text
emerge: there are no ebuilds built with USE flags to satisfy ">=dev-libs/libdbusmenu-16.04.0[gtk3]"
```

添加：

```bash
echo "dev-libs/libdbusmenu gtk3" >> /etc/portage/package.use/xfce
```

### 11.2 预演完整安装列表

```bash
emerge -puDN @world \
  xfce-base/xfce4-meta \
  x11-terms/xfce4-terminal \
  gui-apps/sddm \
  x11-base/xorg-server \
  x11-base/xorg-drivers \
  x11-apps/xinit \
  media-fonts/dejavu \
  media-fonts/noto-cjk \
  --getbinpkg --binpkg-respect-use=y
```

> [!IMPORTANT]
> 这是 2026-12 Portage 树中的包名：SDDM 已从旧文档常见的 `x11-misc/sddm` 迁移到 **`gui-apps/sddm`**，此外还有 `gui-apps/sddm-gentoo-config`（提供 `DisplayServer=x11` 配置和 `display-manager-init` 服务脚本）。

本次预演共 **312 个包**：303 个二进制包 + 9 个源码编译包（`xdg-utils`、`tumbler`、`xfburn`、`xfce4-settings`、`gvfs`、`pipewire`、`xfce4-panel`、`thunar`、`grub` 重建），均为中小型 C 包，没有 LLVM/Rust 级别的大包。

### 11.3 安装桌面

```bash
emerge -uDN @world \
  xfce-base/xfce4-meta \
  x11-terms/xfce4-terminal \
  gui-apps/sddm \
  x11-base/xorg-server \
  x11-base/xorg-drivers \
  x11-apps/xinit \
  media-fonts/dejavu \
  media-fonts/noto-cjk \
  --getbinpkg --binpkg-respect-use=y
```

> [!NOTE]
> 安装完成后 `/usr/share/xsessions/xfce.desktop`（X11 会话）由 `xfce4-session` 提供；`/usr/share/wayland-sessions/xfce-wayland.desktop` 是实验性 Wayland 会话。SDDM 主配置无需手写，`sddm-gentoo-config` 已放置 `/etc/sddm.conf.d/01gentoo.conf`（`DisplayServer=x11`）。

### 11.4 创建桌面用户并配置服务

```bash
useradd -m -G wheel,audio,video,input,usb,render -s /bin/bash puppy
echo "puppy:login" | chpasswd
id puppy

# SDDM 作为显示管理器
sed -i 's/^DISPLAYMANAGER=.*/DISPLAYMANAGER="sddm"/' /etc/conf.d/display-manager

# 服务依赖顺序：dbus + elogind 放 boot；display-manager-setup + display-manager 放 default
rc-update add dbus boot
rc-update add elogind boot
rc-update add display-manager-setup default
rc-update add display-manager default

# 可选：把 OpenRC 启动日志记录到 /var/log/rc.log，便于排查
sed -i 's/^#rc_logger="NO"/rc_logger="YES"/' /etc/rc.conf
```

> [!IMPORTANT]
> 服务依赖关系要配对：
> - `elogind` 的 init 脚本里有 `need dbus`，所以 `dbus` 与 `elogind` 应放在**同一 runlevel（boot）**；若 `dbus` 留在 default，`elogind` 在 boot 阶段可能无法启动。
> - `display-manager` 有 `need display-manager-setup`，必须把 `display-manager-setup` 加入某个 runlevel（这里放 default），否则 `display-manager` 会被跳过。

> [!NOTE]
> Xorg 对 VMware SVGA（vmwgfx）默认先尝试 `vmware` 驱动（未安装，会有一条非致命 `Failed to load module "vmware"` 警告），随后自动回退到内置的 `modesetting` 驱动，glamor 启用 OpenGL 4.6，工作正常。若想消除该警告，可把 `vmware` 加入 `VIDEO_CARDS` 并重装 `x11-base/xorg-drivers`。

### 11.5 首次启动时遇到的三个坑

重启后如果 SDDM 没出现或需要修复，检查以下几点。

#### 坑 1：OpenRC 缓存导致新服务开机不启动

现象：重启后 `dbus`、`elogind`、`display-manager` 状态为 stopped，`rc-status --all` 也看不到它们。

原因：基础安装时曾把系统时钟调快过 8 小时，安装早期生成的 `/var/cache/rc/deptree` 带有**未来时间戳**（12/16 05:28），OpenRC 认为缓存比后来安装的 init 脚本更新，始终不重建依赖树缓存，于是开机时忽略了新装的 `dbus`、`elogind`、`display-manager`、`display-manager-setup`。

修复：

```bash
# 1) 删除陈旧缓存并重新生成
rm -f /var/cache/rc/deptree /run/openrc/deptree
rc-status --all >/dev/null    # 触发重建
grep -c "display-manager" /run/openrc/deptree   # 应能查到

# 2) 修正所有未来时间戳的文件（mtime > 当前时间）
NOW=$(date '+%Y-%m-%d %H:%M:%S')
find /etc /usr /var /root /home /opt /srv /boot -newermt "$NOW" \
  -exec touch -h -d "$NOW" {} + 2>/dev/null

# 3) 确认服务顺序后再重启
rc-update show | grep -E "dbus|elogind|display-manager"
```

> [!CAUTION]
> 任何修改过系统时钟的操作都可能留下未来时间戳，进而触发 OpenRC `WARNING: clock skew detected!` 和依赖缓存失效。装完系统后应尽早校准时钟，并检查 `find /etc /usr /var -newermt "$(date)"` 是否为空。

#### 坑 2：elogind seat0 没有图形设备（`CanGraphical=no`）

现象：SDDM 进程启动但一直不拉起 Xorg；`loginctl show-seat seat0` 显示 `CanGraphical=no`；`udevadm info -q property -n /dev/dri/card0` 没有 `TAGS=:master-of-seat:seat:`。

原因：elogind 的 udev 规则是本次安装才落盘的，而 udev 在开机早期已加载完规则；运行中又未重新触发设备事件。

修复（手动启动服务时用；正常重启后 udev 会在开机时自动打标签）：

```bash
udevadm control --reload
udevadm trigger --action=change
udevadm info -q property -n /dev/dri/card0 | grep -E 'TAGS|ID_SEAT'
loginctl show-seat seat0 | grep CanGraphical    # CanGraphical=yes
```

#### 坑 3：默认选到 Xfce Wayland 会话导致崩溃 / SDDM 卡在 VT8

现象：SDDM 登录界面默认会话是 `Xfce Session (Wayland)`，登录后 `startxfce4 --wayland` 立即退出（exit code 1），SDDM 重试显示时 Xorg 停在 `vt_event_wait`，界面不再出现。

修复：

```bash
# 禁用实验性 Wayland 会话（只保留 X11 的 xfce.desktop）
mv /usr/share/wayland-sessions/xfce-wayland.desktop \
   /usr/share/wayland-sessions/xfce-wayland.desktop.disabled

# 固定 SDDM 记住的默认会话为 X11 Xfce
cat > /var/lib/sddm/state.conf <<'EOF'
[Last]
User=puppy
Session=/usr/share/xsessions/xfce.desktop
EOF
chown sddm:sddm /var/lib/sddm/state.conf
```

另外，开机时 SDDM 通过 `VT_OPENQRY` 选择第一个空闲 VT；如果它比 tty1–6 的 agetty 先启动，会抢到 VT2 而不是 VT7。调整 `/etc/inittab`，把 `c1`–`c6` 的 agetty 放到 `l3` 之前：

```text
l2:2:wait:/sbin/openrc nonetwork
c1:12345:respawn:/sbin/agetty --noclear 38400 tty1 linux
c2:2345:respawn:/sbin/agetty 38400 tty2 linux
...
c6:2345:respawn:/sbin/agetty 38400 tty6 linux
l3:3:wait:/sbin/openrc default
```

> [!TIP]
> SDDM 日志是 `/var/log/sddm.log`，Xorg 日志是 `/var/log/Xorg.0.log`，OpenRC 启动记录是 `/var/log/rc.log`。`rc-service display-manager status`、`ps aux | grep -E 'sddm|Xorg|xfce'`、`loginctl list-sessions` 可以快速定位图形登录问题。

### 11.6 验证桌面

```bash
# 服务状态
rc-service dbus status
rc-service elogind status
rc-service display-manager status
rc-status --all

# 会话与进程
loginctl show-seat seat0 | grep -E 'CanGraphical|ActiveSession'
loginctl list-sessions
ps -eo user,pid,cmd | grep -E 'xfce4-session|xfwm4|xfdesktop|xfce4-panel|sddm|/usr/bin/X' | grep -v grep

# 显卡驱动
grep -E 'using VT number|modesetting|glamor: Using|EE\)' /var/log/Xorg.0.log
cat /sys/class/tty/tty0/active
```

验证通过的状态：

| 检查项 | 结果 |
| --- | --- |
| SDDM | `display-manager` started，SDDM 0.21 运行中 |
| 显示服务器 | Xorg 21.1.26 在 VT7，`modesetting` 驱动 + glamor OpenGL 4.6（vmwgfx） |
| elogind seat0 | `CanGraphical=yes`，`ActiveSession=1` |
| 登录用户 | `puppy` 在 tty7 active；会话命令 `startxfce4` |
| Xfce 进程 | `xfce4-session`、`xfwm4`、`xfsettingsd`、`xfce4-panel`、`xfdesktop`、`xfce4-power-manager`、`xfce4-terminal` 等 |
| 音频 | `wireplumber` + `pipewire` + `pipewire-pulse` 自动启动 |
| 服务 | boot：`dbus`、`elogind`；default：`display-manager-setup`、`display-manager`、`sshd`、`dhcpcd` |
| 重启日志 | `/var/log/rc.log` 最新一次 boot/default 无 error/failed/clock skew |
| 磁盘占用 | `/` 已用约 6.2G / 15G（剩余约 7.8G） |
| 网络 | `ens33` 192.168.100.159/24 不变 |

> [!TIP]
> 桌面用户 `puppy` 的密码与 root 一样是 `login`，仅适合实验环境，安装完成后可用 `passwd puppy` 修改。如果需要图形音量控制，另行安装 `media-sound/pavucontrol`。

## 常见问题与踩坑记录

### stage3 解压报 `Compressed data is corrupt`

> [!WARNING]
> 不要用 `xz -t` 没通过的文件。重新从镜像下载当前 `current-stage3-amd64-openrc` 下的版本，并用 `.sha256` 校验后再解压。

### 重启后磁盘分区"消失"

> [!CAUTION]
> 本次安装中途虚拟机重启后 `/dev/sda` 的 MBR 变成全 0（`fdisk -l` 显示 20 GiB 但无分区，`file -s /dev/sda` 为 `data`，MBR 前 512 字节全零）。安装前请再次用 `lsblk` / `blkid` 确认分区仍在；如已丢失且盘上无数据，按第 2 步重新分区格式化。

### `mount: /mnt/gentoo/boot: mount point does not exist`

> [!TIP]
> `mkdir -p /mnt/gentoo/boot` 要在 `mount /dev/sda1 /mnt/gentoo` **之后**执行，否则目录会被挂载点覆盖。

### `Failed to validate a sane '/dev'` / `Failed to get a list of valid profiles`

> [!TIP]
> chroot 前没挂载 `/proc` `/sys` `/dev`。按 4.5 节挂载后重试。

### `emerge` 找不到包或没有 profile

> [!NOTE]
> stage3 解压后 `/var/db/repos/gentoo` 是空的，需要先 `emerge-webrsync`（或 `emerge --sync`）生成 Portage 树，`make.profile` 指向的 profile 目录才会存在。

### SSH 能连端口但立刻被重置 / 连接被拒绝

> [!TIP]
> 刚启动的 LiveCD 可能还没启动完 `sshd`；等一两分钟再连。若提示 host key 变化，执行 `ssh-keygen -R <ip>`。

### 桌面安装后重启，`dbus` / `elogind` / `display-manager` 没随系统启动

> [!TIP]
> 检查 `/var/cache/rc/deptree` 是否带未来时间戳导致 OpenRC 缓存未更新。删除缓存重建依赖树并修正未来 mtime，详见 [11.5 坑 1](#坑-1openrc-缓存导致新服务开机不启动)。

### SDDM 登录后立即回到登录界面 / 卡在 VT8

> [!WARNING]
> 默认会话误选了实验性的 `Xfce Session (Wayland)`（`startxfce4 --wayland` 会崩溃）。禁用 `xfce-wayland.desktop` 并在 `/var/lib/sddm/state.conf` 固定为 `/usr/share/xsessions/xfce.desktop`，详见 [11.5 坑 3](#坑-3默认选到-xfce-wayland-会话导致崩溃--sddm-卡在-vt8)。

### SDDM 开机抢到 VT2 而不是 VT7

> [!NOTE]
> SDDM 用 `VT_OPENQRY` 选第一个空闲 VT。把 `/etc/inittab` 中的 `c1`–`c6` agetty 行移到 `l3` 之前，让 tty1–6 先被占用，SDDM 就会稳定使用 VT7。

## 参考链接

- [Gentoo Handbook: AMD64](https://wiki.gentoo.org/wiki/Handbook:AMD64)
- [Gentoo Downloads（stage3 与 LiveCD）](https://www.gentoo.org/downloads/)
- [Gentoo Binary Package Host 说明](https://wiki.gentoo.org/wiki/Binary_package_host)
- [清华大学开源软件镜像站 · Gentoo](https://mirrors.tuna.tsinghua.edu.cn/gentoo/)
- [GRUB2 Quick Start](https://wiki.gentoo.org/wiki/GRUB2_Quick_Start)
- [Gentoo Wiki: Xfce](https://wiki.gentoo.org/wiki/Xfce)
- [Gentoo Wiki: SDDM](https://wiki.gentoo.org/wiki/SDDM)
- [Gentoo Wiki: Elogind](https://wiki.gentoo.org/wiki/Elogind)
