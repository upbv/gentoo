# Gentoo Linux 安装指南（OpenRC · BIOS · VMware）

![Gentoo](https://img.shields.io/badge/Gentoo-Linux-54487A?logo=gentoo&logoColor=white)
![Init](https://img.shields.io/badge/init-OpenRC-4B8BBE)
![Boot](https://img.shields.io/badge/boot-BIOS%20%2B%20GRUB-555555)
![Kernel](https://img.shields.io/badge/kernel-6.18.67-333333)

> [!NOTE]
> 本指南记录了一次实际执行并验证通过的 Gentoo Linux 安装过程：在 VMware 虚拟机中从官方 LiveCD 启动，使用 `stage3-amd64-openrc` 安装到 20 GiB 磁盘，传统 BIOS + GRUB 引导，OpenRC 初始化系统。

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
| 主机名 / 时区 | `gentoo` / `Asia/Shanghai`（硬件时钟 UTC） |
| 登录账号 | `root` / `login`（实验环境，建议安装后立即修改） |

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

## 参考链接

- [Gentoo Handbook: AMD64](https://wiki.gentoo.org/wiki/Handbook:AMD64)
- [Gentoo Downloads（stage3 与 LiveCD）](https://www.gentoo.org/downloads/)
- [Gentoo Binary Package Host 说明](https://wiki.gentoo.org/wiki/Binary_package_host)
- [清华大学开源软件镜像站 · Gentoo](https://mirrors.tuna.tsinghua.edu.cn/gentoo/)
- [GRUB2 Quick Start](https://wiki.gentoo.org/wiki/GRUB2_Quick_Start)
