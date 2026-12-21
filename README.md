# SUBAO MT7981 Kwrt 25.12 适配 + GitHub Actions 云编译

目标：在 Kwrt 25.12（`mediatek/filogic`，基于 OpenWrt 25.12）中新增 SUBAO MT7981 型号，并通过 GitHub Actions 云端编译出固件。

## 目录结构

```text
.
├── .github/
│   └── workflows/
│       └── build-subao.yml          # GitHub Actions 云编译工作流
└── devices/
    └── mediatek_filogic/
        ├── .config                  # 只启用 subao_mt7981，关闭全量 profile/kmod
        ├── diy/
        │   ├── target/linux/mediatek/dts/mt7981b-subao-mt7981.dts
        │   └── target/linux/mediatek/
        │       ├── dts/mt7981b-subao-mt7981.dts
        │       └── filogic/base-files/
        │           ├── etc/uci-defaults/
        │           │   ├── 99_luci_theme_argon   # 首次启动把 Argon 设为默认 LuCI 主题
        │           │   └── 99_luci_ucode_prefix  # 首次启动写入 uhttpd ucode_prefix
        │           └── lib/preinit/
        │               └── 79_expand_rootfs_data # 首次启动把旧 64MiB 的 rootfs_data 迁移/扩展到完整 98MiB UBI
        └── patches/
            └── zz-subao-mt7981.patch
```

- `build-subao.yml`：把 OpenWrt、Kwrt `devices/` 和全部 feed 固定到 Kwrt 25.12 官方在线构建所用的同一批提交（见下文“opkg 软件源对齐”），用本项目文件覆盖后编译，只编 `subao_mt7981` 一个设备；不依赖任何 Kwrt 私有 Secrets。
- `mt7981b-subao-mt7981.dts`：SUBAO 的 DTS（网口 / LED / Key 按原 DTS 映射，其余使用 25.12 标准写法）。
- `zz-subao-mt7981.patch`：在 `02_network` 中把 `subao,mt7981` 绑定为 LAN=`lan1~lan4`、WAN=`eth1`。
- `build-subao.yml` 在应用补丁后，会直接向 `target/linux/mediatek/image/filogic.mk` 末尾追加 `Device/subao_mt7981` 定义（不再依赖容易因上游更新而失效的 hunk 上下文）。
- `.config`：启用 `subao_mt7981`，关闭 `TARGET_MULTI_PROFILE` / `TARGET_ALL_PROFILES` / `ALL_NONSHARED` / `ALL_KMODS`，避免云主机上编译全部设备导致超时；同时关闭 `luci-nginx`，改用 OpenWrt 标准的 uhttpd 版 LuCI（`luci` / `luci-base` / `uhttpd` / `uhttpd-mod-ubus` / `uhttpd-mod-ucode` 及常用 `luci-app-*` 插件全部显式选中），并显式选中 `luci-theme-argon`（同时保留 `luci-theme-bootstrap`，它仍是 `luci-light` 的依赖）。
- `99_luci_ucode_prefix`：首次启动时执行的 uci-defaults 脚本，为 uhttpd 写入 `ucode_prefix`，确保 OpenWrt 25.12 的 ucode 版 LuCI 能通过 `uhttpd-mod-ucode` 正常运行。
- `99_luci_theme_argon`：首次启动时执行的 uci-defaults 脚本，把 `luci.main.mediaurlbase` 设为 `/luci-static/argon`（Argon 自带的 `30_luci-theme-argon` 只注册主题、不会切换默认主题）。
- `79_expand_rootfs_data`：preinit 阶段的可选迁移脚本，专门处理从旧 64 MiB `ubi` 布局升级到新 98 MiB 布局后 `rootfs_data` 仍是旧容量的问题（详见下文“UBI 最大化 + 内置 PassWall”）。
- `.config` 另外显式预选了 `luci-app-passwall`（开启 Xray、sing-box、nftables 透明代理）、`sing-box`、`xray-core`、`dnsmasq-full`、`ubi-utils`；`CONFIG_XRAY_CORE_NAIVE` 保持关闭；为控制镜像体积、保证仍能写入旧 64 MiB UBI 完成升级，显式关闭了可选的 `INCLUDE_Geoview`（会额外带入约 3 MB 压缩包）。

## 云编译步骤（不需要 Fork Kwrt，也不需要配置 Secrets）

### 1. 在 GitHub 新建一个空仓库

例如 `subao-kwrt-build`。建议使用 **Public** 仓库（公开仓库的 Actions 一般不计入私有仓库免费额度）。

### 2. 把本项目推到该仓库

在装有 Git 的电脑上执行（需要把本目录 `subao-kwrt` 整个上传，包括隐藏目录 `.github`）：

```bash
cd subao-kwrt
git init
git add .
git commit -m "Add SUBAO MT7981 Kwrt 25.12 build"
git branch -M main
git remote add origin https://github.com/<你的GitHub用户名>/<仓库名>.git
git push -u origin main
```

认证请用浏览器登录 / GitHub Desktop / Personal Access Token，不要把账号密码发给任何人。

如果不方便用 Git，也可以在 GitHub 网页仓库里手动创建同样路径的文件：

```text
.github/workflows/build-subao.yml
devices/mediatek_filogic/.config
devices/mediatek_filogic/diy/target/linux/mediatek/dts/mt7981b-subao-mt7981.dts
devices/mediatek_filogic/diy/target/linux/mediatek/filogic/base-files/etc/uci-defaults/99_luci_theme_argon
devices/mediatek_filogic/diy/target/linux/mediatek/filogic/base-files/etc/uci-defaults/99_luci_ucode_prefix
devices/mediatek_filogic/diy/target/linux/mediatek/filogic/base-files/lib/preinit/79_expand_rootfs_data
devices/mediatek_filogic/patches/zz-subao-mt7981.patch
```

注意：网页方式需要分别创建 `.github/workflows` 这种多级目录，或使用 GitHub Desktop 拖入整个文件夹。

### 3. 触发编译

- 推到 `main` / `master` 后会自动触发一次；
- 也可以在仓库的 **Actions** 页面选择 `Build SUBAO MT7981 (Kwrt 25.12)` → **Run workflow** 手动触发；
- 需要清掉工具链缓存重编时，勾选 `clean_cache`。

首次编译一般约 1–3 小时（GitHub 免费 runner 4 核，取决于 Kwrt 25.12 当时的 feeds 和包数量），请耐心等待。工具链缓存命中后，后续只改 DTS/LED 等再编会明显更快。

### 4. 下载固件

编译成功后，在该次 Actions 运行页面底部下载 Artifact：

```text
kwrt-25.12-subao_mt7981-<run_number>
```

解压后得到：

```text
kwrt-mediatek-filogic-subao_mt7981-squashfs-sysupgrade.bin   # 正式刷机固件（约 17MB）
kwrt-mediatek-filogic-subao_mt7981-initramfs-kernel.bin      # initramfs 临时引导固件（约 16MB）
kwrt-mediatek-filogic-subao_mt7981.manifest
sha256sums
```

### opkg 软件源对齐（`opkg update` 404 的根本修复）

第 13 次固件刷机后 `opkg update` 报错，原因是目标 kmod feed 404：

```text
https://dl.openwrt.ai/releases/25.12/targets/mediatek/filogic/6.12.122/Packages.gz  -> 404
https://dl.openwrt.ai/releases/25.12/targets/mediatek/filogic/6.12.121/Packages.gz  -> 200
```

Kwrt 的 `diy.sh` 会把目标包源改写成 `targets/<target>/$(LINUX_VERSION)`，而 2026-12-18 当天 `openwrt-25.12` 分支 HEAD 已经是内核 `6.12.122`，`dl.openwrt.ai` 上只有 Kwrt 25.12 官方构建所用的 `6.12.121` 目标源，于是 `opkg update` 在目标源处 404。

修复方式是让本地构建与 Kwrt 25.12 官方在线构建对齐到同一批提交，而不是禁用这个源：

| 组件 | 固定提交 | 说明 |
| --- | --- | --- |
| OpenWrt `openwrt-25.12` | `5b958f86463e2db33625026e897fa2e5a12a2661` | `version.buildinfo` 为 `r33475-5b958f8646`，内核 `6.12.121` |
| Kwrt `25.12` `devices/` | `a25f04ce829a740e8a4565b485262361f4cd461b` | 2026-12-09，官方构建同期的 `devices/common` 与 `devices/mediatek_filogic` |
| feed `packages` | `edfb777ba8f968e7b937bc887ec9016441145f1a` | 来自官方 `feeds.buildinfo` |
| feed `luci` | `beae2460a7251e7060bc7d4bd0ca697f8b0c03fc` | 来自官方 `feeds.buildinfo` |
| feed `routing` | `bfe1c696846e6c5bf69df97d155f639879cf9729` | 来自官方 `feeds.buildinfo` |
| feed `video` | `094bf58da6682f895255a35a84349a79dab4bf95` | 来自官方 `feeds.buildinfo` |
| feed `kiddin9` | `36c6e9b360598ce47a962cf14766611946aa393c` | 来自官方 `feeds.buildinfo`，提供 `luci-theme-argon` 等包 |

工作流会在 `feeds.conf.default` 中写入对应 `^<commit>` 固定版本，并在 `diy.sh` 之前移除它向 `feeds.conf.default` 追加的未固定 `kiddin9` 源及删除 `telephony` 源的行；克隆后先 `git rev-parse HEAD` 校验 OpenWrt / Kwrt，配置完成后再次校验 5 个 feed 的 checkout 提交、从 `target/linux/generic/kernel-6.12` 推导出的 `LINUX_VERSION`，并用 `curl -fsSIL` 实测 `targets/mediatek/filogic/${LINUX_VERSION}/Packages.gz` 返回 200，随后编译还会检查最终 manifest 的 `kernel - 6.12.121` 与 `luci-theme-argon` 及其依赖。

这样固件的 ABI / vermagic、内核版本、kmod 源和用户态包源都对应 `dl.openwrt.ai` 上的 Kwrt 25.12 官方构建，`opkg update` 可以正常访问目标源，插件可以直接 `opkg install`。

> 后续如果 `dl.openwrt.ai` 上 Kwrt 25.12 官方构建整体升级到更新的内核/feed，只需在 `build-subao.yml` 顶部的 `KWRT_COMMIT`、`OPENWRT_COMMIT`、`FEED_*_COMMIT` 与 `CACHE_MIXKEY` 中同步更新即可；不要只改动其中一个版本。

### 已验证的云端构建

#### 第 10 次运行（首次编译成功，但无 Web 界面）

2026-12-18 第 10 次运行（commit `601094c`）已成功编译，耗时约 1 小时 31 分钟：

- 运行页面：https://github.com/juncaixingchi2026/subao-kwrt-build/actions/runs/50246732591
- Artifact：`kwrt-25.12-subao_mt7981-10`

但第 10 次固件刷入后设备虽然能启动（procd / dropbear / hostapd / netifd / rpcd 等正常），却没有 Web 管理界面。检查编译日志发现是 Kconfig 循环依赖：

```text
symbol PACKAGE_nginx-ssl is selected by PACKAGE_luci-nginx
symbol PACKAGE_luci-nginx depends on PACKAGE_nginx-ssl
```

Kwrt 公共配置默认选择 `luci-nginx`，而 OpenWrt 25.12 的 `nginx-ssl` 带 `PROVIDES:=nginx`，与 `luci-nginx` 形成递归依赖，`defconfig` 直接把 nginx / `luci-nginx` 丢弃了。

#### 修复方案（第 13 次运行）

- 在 `devices/mediatek_filogic/.config` 中显式设置 `# CONFIG_PACKAGE_luci-nginx is not set`，改用 OpenWrt 官方默认的 uhttpd 版 LuCI：`CONFIG_PACKAGE_luci=y`、`luci-base`、`luci-theme-bootstrap`、`luci-app-firewall`、`luci-app-package-manager`、`luci-app-upnp`、`luci-app-quickactions`、`luci-app-crontab-wizard`、`luci-app-fan`、`luci-app-footstrap-files`、`uhttpd`、`uhttpd-mod-ubus`、`uhttpd-mod-ucode` 等。
- 新增 `devices/mediatek_filogic/diy/target/linux/mediatek/filogic/base-files/etc/uci-defaults/99_luci_ucode_prefix`：首次启动时检查并写入 `uhttpd.main.ucode_prefix='/cgi-bin/luci=/usr/share/ucode/luci/uhttpd.uc'`。`luci-base` 的 postinst 在固件构建阶段（`PKG_INSTROOT` 非空）不会执行，所以需要这个脚本在设备首次启动时补齐。
- 工作流在复制 `diy/` 后检查 `99_luci_ucode_prefix` 是否存在；在两次 `make defconfig` 之后强制校验 LuCI/uhttpd 配置项仍在 `.config` 中且 `luci-nginx` 未被启用，缺失会直接让 Configure 步骤失败（不再等到刷机后才发现没有 Web）。
- 工作流在编译完成检查最终 `.manifest`，确认 `luci`、`luci-light`、`luci-base`、`luci-mod-admin-full`、`luci-compat`、`luci-lua-runtime`、`luci-theme-bootstrap`、各 `luci-app-*` 插件、`rpcd-mod-ucode`、`uhttpd`、`uhttpd-mod-ubus`、`uhttpd-mod-ucode` 都已真正打进固件，缺失则报错且不上传产物。

第 11、12 次运行只用于验证配置，已主动取消。第 13 次运行（commit `5dbf1ec`，2026-12-18）**已成功**：

- 运行页面：https://github.com/juncaixingchi2026/subao-kwrt-build/actions/runs/50270216917
- Artifact：`kwrt-25.12-subao_mt7981-13`（约 31 MB，2027-01-17 过期）
- 总耗时约 58 分钟（编译步骤约 50 分钟，命中工具链缓存）
- `Configure with defconfig`、`Locate firmware` 的包校验均通过；最终 manifest 已确认包含上述全部 LuCI/uhttpd 包（含 `uhttpd-mod-ucode`）。

#### 第 14 次运行（固定内核 / feed 对齐 `dl.openwrt.ai`、默认 Argon，已成功）

2026-12-18 第 14 次运行（PR #2 合并提交 `98fe284`，含固定 OpenWrt `5b958f8646`、Kwrt `a25f04ce`、全部 feed 固定提交、`luci-theme-argon` 与默认主题 uci-defaults）**已成功**：

- 运行页面：https://github.com/juncaixingchi2026/subao-kwrt-build/actions/runs/50284129834
- Artifact：`kwrt-25.12-subao_mt7981-14`（32,817,459 字节，约 31.3 MB，2027-01-17 过期）
- 总耗时约 1 小时 48 分钟（11:17:30 → 13:05:40 UTC）；因 `CACHE_MIXKEY` 改为 `subao_mt7981-k6121-official-feeds` 隔离旧缓存，本次为冷缓存编译，编译步骤约 100 分钟（11:25:10 → 13:05:24 UTC）
- 镜像文件：`kwrt-mediatek-filogic-subao_mt7981-squashfs-sysupgrade.bin`（17 MB，21:01）、`kwrt-mediatek-filogic-subao_mt7981-initramfs-kernel.bin`（16 MB，21:01）、`.manifest`（7.4 KB）、`sha256sums`
- `Verify pinned sources, kernel and Kwrt feed` 通过：OpenWrt HEAD = `5b958f86463e2db33625026e897fa2e5a12a2661`，Kwrt HEAD = `a25f04ce829a740e8a4565b485262361f4cd461b`，5 个 feed checkout 全部等于固定提交，推导出 `Kernel: 6.12.121`，`https://dl.openwrt.ai/releases/25.12/targets/mediatek/filogic/6.12.121/Packages.gz` 实测可达（HTTP 200）
- 最终 manifest 校验通过，包含：
  - `kernel - 6.12.121~1-r1`
  - `luci-theme-argon - 3.2.1-r53`（固定 kiddin9 提交构建的版本；`dl.openwrt.ai` 当前已有 `3.2.2-r55`，刷机后可 `opkg upgrade luci-theme-argon`）
  - `luci - 27.342.43300~beae246`、`luci-base - 27.343.83369~36c6e9b`、`luci-light`、`luci-compat`、`luci-mod-admin-full`、`luci-app-firewall`、`luci-app-package-manager`、`luci-app-upnp`、`luci-app-quickactions`、`luci-app-crontab-wizard`、`luci-app-fan`、`luci-app-footstrap-files`
  - `luci-theme-bootstrap - 27.342.43300~beae246`（保留为依赖）、`uhttpd` / `uhttpd-mod-ubus` / `uhttpd-mod-ucode - 2026.11.05~93b05e0b-r1`
- `diy.sh` 应用 Kwrt 补丁与本项目 `zz-subao-mt7981.patch` 时仅有正常的 fuzz/offset 提示，全部成功；`02_network` 的 `subao,mt7981` 绑定已生效

失败时也会上传 `build-failure-log-<run_number>`，里面有最后 3000 行编译日志，并附带最近修改的 OpenWrt 单包日志（`openwrt/logs/**/*.txt`），方便定位；也可以直接看 Actions 日志。

第 15、16、17 次构建的失败均已定位并修正：第 15 次是校验脚本误把虚拟包名 `nftables` 当作实际包名（固定 feeds 中实际安装的是提供 `nftables` 能力的 `nftables-json`）；第 16 次编译时 `xray-core 26.11.9` 的 `go.mod` 要求 `go 1.27`，而固定 feeds 默认 Go 为 `1.26.11`，在 `GOTOOLCHAIN=local` 下直接失败；第 17 次只是新增的 `golang1.27/Makefile` 校验路径写成了 `package/feeds/...`，实际应在 `feeds/packages/...`。现在仅把 `xray-core` 的构建依赖切换为固定 feeds 自带的 `golang1.27`（`1.27.4`），`sing-box` 仍使用默认 Go `1.26.11`。

### UBI 最大化 + 内置 PassWall（第 15 次运行起）

为了一次性解决 overlay 空间不足和刷机后再装 PassWall 可能失败的问题，本仓库做了以下改动：

1. **最大化 `ubi` 分区（98 MiB，并移除 `config2`）**
   - DTS 中 `ubi` 从 `reg = <0x580000 0x4000000>`（64 MiB）改为 `reg = <0x580000 0x6200000>`（98 MiB），结束地址为 `0x6780000`。
   - 这会吸收原厂布局中 `ubi` 之后未使用的 33 MiB 空档（原 `firmware_backup` / `zrsave` 区域），并把原 `config2`（`0x6680000 +0x100000`，1 MiB）一并并入 `ubi`；DTS 分区表中不再声明 `config2`。**注意：原 `config2` 的内容会被 UBI 擦除/覆盖；刷机前必须完整备份原厂全部分区（尤其 `factory`、原 `config2` 等）并确认串口/U-Boot 救砖手段**。
   - `filogic.mk` 的 `IMAGE_SIZE` 同步改为 `100352k`（= `0x6200000` 字节，98 MiB），与 DTS 分区大小一致。
   - 工作流会校验 DTS 中 `ubi` 为 `reg = <0x580000 0x6200000>`、结束于 `0x6780000`，确认 `config2` 已从分区表中移除，并校验 `IMAGE_SIZE` 与之匹配。
2. **预编译 PassWall**
   - 固件内置 `luci-app-passwall`、`sing-box`、`xray-core`、`dnsmasq-full`、`ubi-utils` 及 PassWall 依赖的 nftables/kmod 包；PassWall 默认配置为未启用（`option enabled '0'`），首次启动不会改动现有网络，配置好节点后再启用即可。可选组件 Geoview 因体积较大（约 3 MB 压缩包）而关闭，其余 PassWall 默认组件（SmartDNS、ShadowsocksR-libev、Simple-Obfs 等）保持默认。
   - 工作流在 `defconfig` 后和最终 `.manifest` 中都会校验这些包及 `INCLUDE_Xray` / `INCLUDE_SingBox` / `Nftables_Transparent_Proxy` 选项，并检查 `sysupgrade.bin` 不超过旧 64 MiB UBI 布局的安全升级阈值（56 MiB），避免从 Build #14 升级时旧布局写不下。
3. **首次启动自动扩展 `rootfs_data`（`79_expand_rootfs_data`）**
   - 仅把 UBI 的 `rootfs_data` 卷调大并不足以扩大已有 UBIFS：UBIFS 在格式化时把 `max_leb_cnt` 写入超级块，之后挂载不会超过旧上限。
   - 从旧布局 sysupgrade 时，旧固件的 `nand.sh` 仍会按旧 DTB 重建 `rootfs_data`；新内核以 98 MiB DTB 启动后可能多出少量空闲 PEB（例如从 97 MiB 升到 98 MiB 仅新增 8 PEB / 1 MiB）。`79_expand_rootfs_data` 在 `80_mount_root` 之前运行：只要发现至少 1 个空闲 PEB，就把旧 `rootfs_data` 内容（包括配置备份 `/sysupgrade.tgz`）完整打包到 `/tmp`（tmpfs），校验归档后删除旧卷，用 `ubimkvol -m` 在完整 UBI 上重建卷，挂载让内核按新容量自动格式化 UBIFS，再把内容原样恢复并卸载；随后 `80_mount_root` 正常挂载 overlay 并完成配置恢复。
   - 脚本每次启动都会先尝试挂载 `rootfs_data` 检查可用性；如果挂载失败（例如 sysupgrade 后 UBIFS 日志损坏或卷未格式化），会删除损坏卷、用 `ubimkvol -m` 重建满容量空卷，并立即挂载一次让内核格式化 UBIFS 后再卸载，使 `80_mount_root` 能以可写 overlay 启动。此分支无法保留旧 overlay 内容，但不会卡在只读根文件系统。`rootfs_data` 卷缺失且 UBI 有空闲 PEB 时也会自动创建并格式化。
   - 脚本仍设计为非致命：备份/校验/卸载失败会在删除旧卷前退出并保留旧卷；重建满容量卷后若挂载失败会重试按旧 PEB 数重建旧大小卷；只有重建、格式化或恢复阶段的极少数失败会留下空/部分 overlay，但不会变砖，可通过串口重新配置或重建卷。
   - 迁移完成后可用 `ubinfo -a`、`df -h` 检查 overlay 是否接近 98 MiB UBI 的可用容量。

#### 第 27 次运行（修复 `rootfs_data` 迁移/自动重建逻辑，已成功）

2026-12-21 第 27 次运行（提交 `350410e437127432877dea047a323487b35ce44d`）**已成功**，运行总耗时 53 分 59 秒（任务 53 分 36 秒）：

- 运行页面：https://github.com/juncaixingchi2026/subao-kwrt-build/actions/runs/50719858109
- Artifact：`kwrt-25.12-subao_mt7981-27`（id `17406775325`，83,230,257 字节，约 79.4 MB，2027-01-20 过期；digest `sha256:c2be29bbfb2728a44fe218ef1c01264397078946b4fa8a260079aa5e07c7b83a`）
- 镜像文件：`kwrt-mediatek-filogic-subao_mt7981-squashfs-sysupgrade.bin` **44,830,981 字节（约 42.75 MiB）**，低于旧 64 MiB UBI 布局的 56 MiB 安全升级阈值（余量约 13.25 MiB）；`initramfs-kernel.bin` 约 37 MB；`.manifest` 8.1 KB
- 第 6 步校验通过：`79_expand_rootfs_data` 的 `sh -n` 语法检查通过；确认包含“无法挂载 `rootfs_data` 时重建满容量卷并格式化”的 `cannot mount rootfs_data; recreating empty full-size volume` / `expand_ubi_format_volume` 逻辑，且工作流拒绝旧的 `free_kb.*-ge 4096` 阈值；DTS 中 `ubi` 为 `reg = <0x580000 0x6200000>`（98 MiB，结束于 `0x6780000`），无 `config2`，`IMAGE_SIZE := 100352k`
- 修复内容：只要有至少 1 个空闲 PEB 就迁移扩容（97 → 98 MiB 新增 8 PEB / 1 MiB 也会执行），并且每次启动检查 `rootfs_data` 可挂载性；挂载失败时删除损坏卷、用 `ubimkvol -m` 重建满容量空卷，挂载一次让内核自动格式化 UBIFS 后再卸载，随后交给 `80_mount_root` 正常挂载
- 第 14 步 manifest 校验通过，关键包与 Build #25 一致：`kernel - 6.12.121~1-r1`、`luci-theme-argon - 3.2.1-r53`、`luci-app-passwall - 26.12.1-r412`、`sing-box - 1.14.8-r41`、`xray-core - 26.11.9-r34`、`dnsmasq-full - 2.93-r4`、`ubi-utils - 2.3.0-r1`、`nftables-json - 1.1.6-r2`、`ipt2socks - 1.1.4-r1`
- 中间触发的第 26 次运行（`ff49b63`）已取消，第 27 次对应包含脚本与工作流校验的最终完整提交
- 刷入后仍需按上文串口恢复命令先重建损坏的 `rootfs_data`（或刷入本版后由新的 preinit 自动修复），再确认 LAN/LuCI 恢复

#### Build #25 刷机后 `rootfs_data` 挂载失败（仅 `eth0`）的定位与修复

Build #25 刷入后，内核已正确识别 98 MiB UBI（`ubi0: attached mtd4 (name "ubi", size 98 MiB)`，784 PEB），但串口日志显示 `UBIFS (ubi0:2): recovery needed` / `no UBIFS nodes found at the log head LEB 5:0`，`mount_root` 挂载 `/dev/ubi0_2` 失败后根文件系统保持只读，`02_network` 无法生成 `/etc/board.json` 和网络配置；因此 `ifconfig` 只显示未配置的 `eth0`（`lan1`~`lan4` 未拉起），并非 DTS 网口丢失。

根因：Build #25 中的 `79_expand_rootfs_data` 仍使用 `free_kb >= 4096` 阈值；97 MiB → 98 MiB 只新增 8 PEB（1 MiB）空闲空间，脚本直接返回，没有修复 sysupgrade 后损坏的 `rootfs_data`。修复版改为只要有空闲 PEB 就迁移，并且每次启动都会检测并重建不可挂载的 `rootfs_data`，随后立即格式化。

如果设备当前停留在该状态的串口 shell，可先确认 `ubi0` 为固件 UBI 且 `rootfs_data` 是 `ubi0_2`，再执行以下仅针对 UBI 卷的恢复命令（不会改动 `kernel`/`rootfs` 卷；**不要**对 `/dev/mtd4` 执行 `ubiformat`）：

```sh
ubinfo -a
ubirmvol /dev/ubi0 -N rootfs_data
ubimkvol /dev/ubi0 -N rootfs_data -m
mkdir -p /tmp/ovl
mount -t ubifs /dev/ubi0_2 /tmp/ovl
umount /tmp/ovl
reboot
```

`ubimkvol -m` 重建的满容量空卷会在 `mount -t ubifs` 时由内核自动格式化；重启后 `mount_root` 应能正常挂载 overlay，并重新生成默认网络配置（LAN 恢复）。原 overlay 中的配置因损坏无法恢复。

#### 登录页间距修复（Argon 3.x 经典登录布局）

`luci-theme-argon 3.2.1-r53`（上游 3.x 的默认 `classic` 登录样式）在桌面高屏上会把登录表单垂直居中：`.login-page .login-form .form-login` 使用 `margin-block: auto; padding-block: 2rem;`，在 1290x894 视口中 `margin-block` 被解析为上下各 233px，导致 Logo 底部（y=100）到用户名输入框（y=365）之间出现约 265px 空白；而旧版 Argon 2.x 的登录表单紧跟 Logo 下方。该间距问题是 Argon 3.x 默认样式行为，不是 Kwrt 配置损坏，`centered` 样式则自带 `margin-block: 0; padding-block: 0;` 不受影响。

修复方式：在工作流中于编译前直接用 `sed` 修改 `feeds/kiddin9/luci-theme-argon` 的 `htdocs/luci-static/argon/css/base.css` 与 `less/sysauth.less`，把经典布局的 `.form-login` 改为 `margin-block: 0; padding-block: 3.125rem 2rem;`（Logo 底部到用户名输入框约 50px，与顶部 50px 留白呼应，用户名/密码间距仍为 20px，登录按钮间距仍为 24px）。工作流会在修改前后校验对应行已生效。已在浏览器实测确认经典布局恢复紧凑且 `centered` 样式不受影响。最初尝试的 `patch` 方式在 Build #20 因 `patch` 上下文/行尾匹配失败，改为 `sed` 后 Build #22 通过修改与校验步骤。

#### 第 25 次运行（移除 `config2`，98 MiB UBI，已成功）

2026-12-21 第 25 次运行（提交 `97a12d5b14264a4354ba8c433d3ff9071a59a88f`）**已成功**，总耗时 53 分 1 秒：

- 运行页面：https://github.com/juncaixingchi2026/subao-kwrt-build/actions/runs/50703892004
- Artifact：`kwrt-25.12-subao_mt7981-25`（id `17400080744`，83,229,354 字节，约 79.4 MB，2027-01-20 过期；digest `sha256:c62824583aacaec96e3f03afd66d2f4827c1907d3eb4d83e057fc06df421a4cb`）
- 镜像文件：`kwrt-mediatek-filogic-subao_mt7981-squashfs-sysupgrade.bin` **44,830,981 字节（约 42.75 MiB）**，低于旧 64 MiB UBI 布局的 56 MiB 安全升级阈值（余量约 13.25 MiB）；`initramfs-kernel.bin` 约 37 MB；`.manifest` 8.1 KB
- DTS/工作流校验确认：`ubi` 为 `reg = <0x580000 0x6200000>`（98 MiB，结束于 `0x6780000`），DTS 中已移除 `config2`，`IMAGE_SIZE := 100352k`，preinit 脚本语法检查通过
- Argon 经典登录页 `sed` 修改与修改后校验仍通过；编译日志确认编译了 `feeds/kiddin9/luci-theme-argon`、`feeds/kiddin9/sing-box`、`feeds/kiddin9/xray-core`，`Build finished at Mon Dec 21 09:47:08 CST 2026`
- manifest 关键包：`kernel - 6.12.121~1-r1`、`luci-theme-argon - 3.2.1-r53`、`luci-app-passwall - 26.12.1-r412`、`sing-box - 1.14.8-r41`、`xray-core - 26.11.9-r34`、`dnsmasq-full - 2.93-r4`、`ubi-utils - 2.3.0-r1`、`nftables-json - 1.1.6-r2`、`ipt2socks - 1.1.4-r1`
- 由于分文件提交，中间触发的第 23、24 次运行已取消，第 25 次对应最终完整提交

#### 第 22 次运行（Argon 经典登录页间距修复，已成功）

2026-12-19 第 22 次运行（提交 `48ddc06acece2dd24573e9c27852cb28c0341bdb`）**已成功**，总耗时约 1 小时 18 分钟：

- 运行页面：https://github.com/juncaixingchi2026/subao-kwrt-build/actions/runs/50432122796
- Artifact：`kwrt-25.12-subao_mt7981-22`（id `17290360059`，83,235,012 字节，约 79.4 MB，2027-01-18 过期）
- 镜像文件：`kwrt-mediatek-filogic-subao_mt7981-squashfs-sysupgrade.bin` **44,841,221 字节（约 42.76 MiB）**，仍低于旧 64 MiB UBI 布局的 56 MiB 安全升级阈值；`initramfs-kernel.bin` 约 37 MB；`.manifest` 8.1 KB
- `Apply Kwrt customizations and SUBAO patch` 中 Argon 登录页 CSS 修改与修改后校验通过；编译日志确认重新编译了 `feeds/kiddin9/luci-theme-argon`，并包含 `golang1.26` / `golang1.27`、`xray-core`、`sing-box`
- manifest 关键包保持不变：`kernel - 6.12.121~1-r1`、`luci-theme-argon - 3.2.1-r53`、`luci-app-passwall - 26.12.1-r412`、`sing-box - 1.14.8-r41`、`xray-core - 26.11.9-r34`、`dnsmasq-full - 2.93-r4`、`ubi-utils - 2.3.0-r1` 等
- 刷入后如仍显示旧页面，请清理浏览器缓存或强制刷新，获取新的带 `?v=` 版本参数的 `/luci-static/argon/css/base.css`

#### 第 18 次运行（当时为 97 MiB UBI + 内置 PassWall，已成功；已被后续 98 MiB 布局取代）

2026-12-19 第 18 次运行（提交 `63009cd410388f667debd7c84a13e4a94965c228`）**已成功**（总耗时约 1 小时 4 分钟，得益于 Build #16 留下的编译缓存）：

- 运行页面：https://github.com/juncaixingchi2026/subao-kwrt-build/actions/runs/50335201319
- Artifact：`kwrt-25.12-subao_mt7981-18`（id `17248538519`，83,236,126 字节，约 79.4 MB，2027-01-17 过期）
- 镜像文件：`kwrt-mediatek-filogic-subao_mt7981-squashfs-sysupgrade.bin` **44,830,981 字节（约 42.75 MiB）**，低于旧 64 MiB UBI 布局的 56 MiB 安全升级阈值（余量约 13.25 MiB）；`kwrt-mediatek-filogic-subao_mt7981-initramfs-kernel.bin` 约 37 MB；`.manifest` 8.1 KB
- 最终 manifest 校验通过，新增内容包含：
  - `kernel - 6.12.121~1-r1`
  - `luci-app-passwall - 26.12.1-r412`、`sing-box - 1.14.8-r41`、`xray-core - 26.11.9-r34`、`dnsmasq-full - 2.93-r4`、`ubi-utils - 2.3.0-r1`
  - `nftables-json - 1.1.6-r2`（提供 `nftables`）、`ipt2socks - 1.1.4-r1`、`kmod-tun` / `kmod-inet-diag` / `kmod-netlink-diag` / `kmod-nft-socket` / `kmod-nft-tproxy` 均为 `6.12.121-r1`
  - 原有 `luci-theme-argon - 3.2.1-r53`、`uhttpd - 2026.11.05~93b05e0b-r1` 等全部保留
- 编译日志显示 `golang1.26 host-compile`（供 `sing-box`）与 `golang1.27 host-compile`（供 `xray-core`）均成功，`xray-core` 和 `sing-box` 编译通过，`Build finished` 正常

设备端自检命令：

```sh
uname -r
ubinfo -a
df -h
opkg list-installed | grep -E 'passwall|sing-box|xray|ubi-utils|dnsmasq'
fw4 check
fw4 reload
logread | grep -iE 'expand_rootfs_data|passwall|segfault|nft|fw4|opkg' | tail -n 80
```

- 正常情况下 `/overlay` 容量应远大于旧的 64 MiB 布局，`opkg list-installed` 应包含 `luci-app-passwall`（固定 kiddin9 提交中的 `26.12.1-r412`）、`sing-box`、`xray-core`、`dnsmasq-full`、`ubi-utils`。
- 如果自动迁移因 `/tmp` 空间不足等异常未生效：设备仍会使用旧容量的 overlay 正常启动，此时**不要手工删除 `rootfs_data` 或强行重刷**；先保存 `logread`、`ubinfo -a`、`df -h` 输出，再排查。只有出现上文 `mount_root` 挂载失败、根文件系统只读的情况时，才按恢复命令重建 `rootfs_data`。
- 不要执行 `opkg upgrade` 做全量升级；如需验证源，只执行 `opkg update`。

## 工作流做了什么

1. 按顶部固定的 `OPENWRT_COMMIT` 浅克隆 OpenWrt `openwrt-25.12`（`5b958f8646`，内核 `6.12.121`）。
2. 按 `KWRT_COMMIT` 稀疏拉取 Kwrt `25.12` 的 `devices/common` 和 `devices/mediatek_filogic`（`a25f04ce`，与 Kwrt 官方在线构建同期）；克隆后校验两者 `git rev-parse HEAD` 与固定值一致。
3. 用本仓库的 `devices/` 覆盖 Kwrt 对应文件。
4. 在 `diy.sh` 执行前把 `feeds.conf.default` 写成带 `^<commit>` 的固定版本（`packages` / `luci` / `routing` / `video` / `kiddin9`），并从复制过来的 `devices/common/diy.sh` 中移除未固定的 `kiddin9` 追加行和 `telephony` 删除行。
5. 执行 Kwrt 的 `devices/common/diy.sh`（更新/安装全部固定 feed、应用 Kwrt 定制），然后把固定 kiddin9 提交中 `xray-core` 的 `PKG_BUILD_DEPENDS` 从 `golang/host` 改成固定 `packages` feed 自带的 `golang1.27/host`（Go `1.27.4`，满足其 `go.mod` 的 `go 1.27` 要求；`sing-box` 继续用默认 Go `1.26.11`）；随后用 `sed` 修改 `feeds/kiddin9/luci-theme-argon` 的 `base.css` / `sysauth.less`，消除 Argon 3.x 经典登录页 Logo 与账号/密码之间过大的空白并校验修改已生效。
6. 写入 `.config`（Kwrt 公共配置 + SUBAO 目标配置）。
7. 执行 Kwrt 的 `devices/mediatek_filogic/diy.sh`，复制 `diy/` 文件（包含 SUBAO DTS、`79_expand_rootfs_data` preinit 脚本和 `99_luci_ucode_prefix` / `99_luci_theme_argon` uci-defaults），并校验 preinit 脚本语法、DTS 中 `ubi` 分区 `reg = <0x580000 0x6200000>`（结束于 `0x6780000`）且已移除 `config2`。
8. 应用 Kwrt `devices/mediatek_filogic/patches/` 下的补丁 + 本项目 `zz-subao-mt7981.patch`。
9. 向 `filogic.mk` 末尾追加 `Device/subao_mt7981` 定义（`IMAGE_SIZE := 100352k`）。
10. `make defconfig`，关闭通用 wireless kmod 后再 `make defconfig`，并校验：
    - 只启用了 `subao_mt7981` 一个设备；
    - `luci`、`luci-light`、`luci-base`、`luci-mod-admin-full`、`luci-compat`、`luci-theme-bootstrap`、`luci-theme-argon`、常用 `luci-app-*` 插件、`rpcd-mod-ucode`、`uhttpd`、`uhttpd-mod-ubus`、`uhttpd-mod-ucode` 以及 Argon 运行依赖（`wget-ssl`、`ca-bundle`、`jsonfilter`、`ucode-mod-math`、`flock`、`coreutils`、`coreutils-timeout`）在 `.config` 中均为 `=y`，且 `luci-nginx` 未被启用；
    - `luci-app-passwall`、`sing-box`、`xray-core`、`dnsmasq-full`、`ubi-utils`、`kmod-tun`、`kmod-inet-diag`、`kmod-netlink-diag`、`kmod-nft-socket`、`kmod-nft-tproxy`、`nftables-json`（提供 `nftables`）、`ipt2socks` 均为 `=y`，PassWall 的 Xray/sing-box/nftables 选项已启用，`CONFIG_XRAY_CORE_NAIVE` 与可选的 `INCLUDE_Geoview` 未启用。
11. 校验 5 个 feed 的 checkout 提交与固定值一致，从 `kernel-6.12` 推导 `LINUX_VERSION`，并实测 `https://dl.openwrt.ai/releases/25.12/targets/mediatek/filogic/${LINUX_VERSION}/Packages.gz` 返回 HTTP 200。
12. `make -j` 编译（开启 `set -o pipefail`，编译失败会正确中止并上传失败日志，不再被 `tee` 掩盖成成功）。
13. 校验最终固件 `.manifest`：`kernel` 版本以 `${LINUX_VERSION}` 开头（应为 `6.12.121`），包含上述 LuCI/uhttpd/LuCI 插件、`luci-theme-argon` 及其依赖，并包含 PassWall/sing-box/xray-core/dnsmasq-full/ubi-utils 及所需 kmod；同时检查 `sysupgrade.bin` 不超过旧 64 MiB UBI 的安全升级阈值（56 MiB）。缺失则失败且不上传产物。
14. 上传 `*subao*` 固件和 `sha256sums`。

## 已配置的硬件映射

- SoC：MT7981
- RAM：256MB
- LAN：MT7531，`lan1` ~ `lan4`，CPU 口接 `gmac0` 2500base-x fixed-link
- WAN：`gmac1` 2500base-x → EN8811H（MDIO 地址 15，PHY ID `03a2.a411`）
- EN8811H 驱动包：`kmod-phy-airoha-en8811h`（自动依赖 `airoha-en8811h-firmware`）
- Flash：SPI-NAND + NMBM
- 分区基于原厂 DTS（`ubi` 已扩大到 98 MiB，并吸收原 `config2`）：
  - `bl2` 0x00000 +0x100000
  - `u-boot-env` 0x100000 +0x80000
  - `factory` 0x180000 +0x200000
  - `fip` 0x380000 +0x200000
  - `ubi` 0x580000 +0x6200000（98 MiB，结束于 0x6780000，原 `config2` 已并入）
  - `config2`：已从 DTS 中移除（原 `0x6680000 +0x100000` 并入 `ubi`）
- LED：
  - `led_wan_internet` GPIO5 低有效
  - `led_sys` GPIO7 低有效
  - `led_lan3` GPIO12 低有效
- Key：
  - `reset` GPIO1 低有效 `KEY_RESTART`
  - `wps` GPIO0 低有效 `KEY_WPS_BUTTON`

## 需要重点验证 / 可能还要改的地方

1. **EN8811H reset GPIO**：当前按参考设计使用 `GPIO14` 低有效，复位时序为 200ms / 1s：
   ```dts
   reset-gpios = <&pio 14 GPIO_ACTIVE_LOW>;
   reset-assert-us = <200000>;
   reset-deassert-us = <1000000>;
   ```
   如果 SUBAO 实际不是 GPIO14，修改 `phy15` 即可，改完 push 会自动重新云编译。
2. **2.5G 协商异常时**：原 SDK DTS 里的 `airoha,polarity` / `airoha,surge` 是 MTK SDK 私有属性，主线驱动不识别。如果链路不通，可根据硬件尝试在 `phy15` 中加入：
   ```dts
   airoha,pnswap-rx;
   ```
   或调整 RX/TX polarity。
3. **MAC 偏移**：`factory` 中暂按常见 `0x24` / `0x2a` 配置，请以真实 `Factory` 分区 dump 为准。
4. **分区布局（已最大化 `ubi`，并移除 `config2`）**：`ubi` 原为 `0x580000 +0x4000000`（64 MiB，结束于 `0x4580000`），与 `config2`（`0x6680000`）之间原有 33 MiB 空档（原厂 `firmware_backup` / `zrsave` 等区域）。现已改为 `0x580000 +0x6200000`（98 MiB，结束于 `0x6780000`），把 33 MiB 空档和原 `config2` 的 1 MiB 一并纳入 `ubi`，DTS 中不再声明 `config2` 分区；原 `config2` 内容会被擦除/覆盖。**刷机前务必完整备份原厂全部分区（含原 `config2`）并确认串口/U-Boot 救砖手段**；DTS 分区表建议与原厂 `cat /proc/mtd` 核对后再刷。
5. **刷机安全**：首次刷机建议先备份原厂全部分区（尤其 `factory` 校准数据），并确认有串口/救砖手段，再从原厂固件或 U-Boot 刷入 OpenWrt/Kwrt。不要直接照搬其他机型的 factory 镜像。从旧 64 MiB 布局（Build #14 及之前）通过 sysupgrade 升级到 98 MiB 布局时，新镜像必须能写入旧 UBI，首次启动再由 `79_expand_rootfs_data` 自动迁移扩展 overlay；升级后请检查 `ubinfo -a` 与 `df -h`。
6. **WIFI EEPROM**：当前 DTS 按 OpenWrt 25.12 的 nvmem 写法，从 `factory` 分区偏移 `0x0`（长度 `0x1000`）读取 `eeprom@0`；如果原厂校准数据偏移不同，需要调整 `eeprom_factory_0` 的 `reg`。
7. 本项目已经关闭 `ALL_NONSHARED` / `ALL_KMODS` 和多 profile，只编当前 profile 以及 `.config` 中明确选中的包。如果以后需要其它额外插件/kmod，在 `.config` 里追加对应 `CONFIG_PACKAGE_xxx=y`，或改 `DEVICE_PACKAGES`。
8. **Web 界面 / Argon 主题 / `opkg update` 自检**：设备启动后访问 `http://10.0.0.1/`（Kwrt 默认把 LAN 改为 `10.0.0.1`；若原配置保留则是原 LAN IP），页面应直接显示 Argon 主题。也可以串口/SSH 执行：
   ```sh
   ps | grep -E 'uhttpd|rpcd'
   uci show uhttpd.main.ucode_prefix
   ls -l /www/cgi-bin/luci /usr/lib/uhttpd_ucode.so /www/luci-static/argon
   uci show luci.main.mediaurlbase
   uci show luci.themes
   opkg list-installed | grep -E '^(luci|uhttpd|luci-theme-argon)'
   opkg list-installed | grep -E 'passwall|sing-box|xray|ubi-utils'
   opkg update
   opkg install luci-app-ttyd      # 示例：任选一个插件验证可自由安装
   ubinfo -a
   df -h
   fw4 check
   logread | grep -iE 'uhttpd|opkg|expand_rootfs_data|passwall|fw4' | tail -n 80
   ```
   正常情况下应看到 `uhttpd` 运行、`/www/cgi-bin/luci` 和 `/usr/lib/uhttpd_ucode.so` 存在、`uci show uhttpd.main.ucode_prefix` 输出 `uhttpd.main.ucode_prefix='/cgi-bin/luci=/usr/share/ucode/luci/uhttpd.uc'`（`99_luci_ucode_prefix` 首次启动成功后会被自动删除，这是正常的），`uci show luci.main.mediaurlbase` 输出 `/luci-static/argon`，且 `opkg list-installed` 包含 `luci`、`luci-light`、`luci-base`、`uhttpd`、`uhttpd-mod-ubus`、`uhttpd-mod-ucode`、`luci-theme-argon` 及常用 `luci-app-*` 插件。`opkg update` 应全部返回 `200` 且没有 `404`，`opkg install` 可正常完成。

## 说明

- 该工作流不会修改或依赖 `kiddin9/Kwrt` 的官方 workflow，而是在自己的仓库里独立执行同样的定制流程，因此不需要 `TOKEN_KIDDIN9` 等 Secrets。
- `build-subao.yml` 固定到 Kwrt 25.12 官方构建同期的提交后调用 `devices/common/diy.sh`；如果 Kwrt 上游改动了 `diy.sh` 的调用方式，升级固定提交时需要跟着调整工作流（当前已适配：`feeds.conf.default` 固定版本、`kiddin9` feed 由工作流写入、`telephony` 源保留由固定 `feeds.conf.default` 控制）。
- 升级固定提交时请同时更新 `OPENWRT_COMMIT`、`KWRT_COMMIT`、5 个 `FEED_*_COMMIT` 以及 `CACHE_MIXKEY`（例如改成 `subao_mt7981-k<新内核patch>-official-feeds`），避免复用旧内核/旧 feed 的工具链缓存。

## 后续修改加速说明（快速迭代指南）

云编译目前一次完整构建约需 **53~54 分钟**（Build #25 为 53 分 1 秒，Build #27 为 53 分 59 秒），慢在每次都要重新拉取固定源码、恢复工具链缓存并重新编译整个固件。要缩短下一次修改的迭代时间，按下面顺序做：

### 1. 先判断改动会不会触发构建

- 只有修改 `devices/**` 或 `.github/workflows/build-subao.yml` 才会触发云构建。
- 只改 `README.md`、说明文档不会触发构建，可以放心直接提交到 `main`。
- 只改运行脚本或默认配置时，尽量用 `base-files` / `uci-defaults` / preinit 脚本实现，不要动内核、feed 固定提交或大包集合；这些大项一变会触发大量重编译。

### 2. 用临时分支批量修改，合并后只触发 1 次构建（最推荐）

网页上逐文件提交到 `main` 会每提交一次就触发一次构建（之前 Build #23/#24、#26 都是这样产生的中间运行，需要手动取消）。以后建议：

1. 在 GitHub 点 `main` 分支下拉框，新建临时分支（例如 `tweak-rootfs`）。
2. 在临时分支上依次修改所有文件，每个文件可以单独提交（**推到临时分支不会触发构建**：工作流只监听 `main` / `master`）。
3. 全部改完并自查后，在 GitHub 创建/合并一次 Pull Request 到 `main`。
4. 合并只会触发 **1 次** 针对最终完整代码的构建。

如果只能直接改 `main`：

- 尽量把要改的文件一次性提交完，脚本/配置类文件放最后提交。
- 提交后立刻看 Actions 页面；旧的中间运行如果已经排队或开始，立即点 `Cancel workflow` 取消，避免占用并发名额和时间（当前 `concurrency` 为 `cancel-in-progress: false`，新提交不会自动取消旧构建）。
- 文档类修改放到构建提交之后，不会触发额外构建。

### 3. 提交前先做“1 分钟静态自检”

工作流第 6 步 `Apply Kwrt customizations and SUBAO patch` 在真正编译前会做校验，这一步失败通常 1~3 分钟内就会结束，不会浪费 50 分钟。修改时把这些检查同步好，能最快定位问题：

```sh
# preinit / shell 脚本语法
sh -n devices/mediatek_filogic/diy/target/linux/mediatek/filogic/base-files/lib/preinit/79_expand_rootfs_data

# UBI 分区、config2 移除、IMAGE_SIZE
grep -n 'reg = <0x580000 0x6200000>;' devices/mediatek_filogic/diy/target/linux/mediatek/dts/mt7981b-subao-mt7981.dts
! grep -q 'label = "config2"' devices/mediatek_filogic/diy/target/linux/mediatek/dts/mt7981b-subao-mt7981.dts
grep -n 'IMAGE_SIZE := 100352k' .github/workflows/build-subao.yml

# rootfs 修复逻辑关键字符串（工作流会检查）
grep -q 'cannot mount rootfs_data; recreating empty full-size volume' devices/mediatek_filogic/diy/target/linux/mediatek/filogic/base-files/lib/preinit/79_expand_rootfs_data
grep -q 'expand_ubi_format_volume' devices/mediatek_filogic/diy/target/linux/mediatek/filogic/base-files/lib/preinit/79_expand_rootfs_data
```

本地没有 Linux shell 时，至少检查：

- 改动的 shell 脚本括号、`fi` / `done` / `esac` 是否配对，路径和命令是否存在（设备上 UBI 工具在 `/usr/sbin/ubimkvol`、`/usr/sbin/ubirmvol`）。
- DTS 中 `ubi` 仍为 `0x580000 +0x6200000`，没有改回旧的 `0x4000000` 或留下 `config2`。
- 增删包时同时改 `devices/mediatek_filogic/.config` 和工作流里的 `.config` / `.manifest` 断言，否则第 7 步或第 13 步会失败。

### 4. 常见改动对应位置

| 想改什么 | 主要改哪里 | 还要同步检查 |
| --- | --- | --- |
| Argon 登录页样式 | 工作流中 `ARGON_CSS` / `ARGON_LESS` 的 `sed` 段 | 后面 `grep` 校验会检查修改后的行 |
| 首次启动默认 UCI 配置 | `.../base-files/etc/uci-defaults/` | 文件名排序、脚本可执行/语法 |
| rootfs 扩容/修复逻辑 | `.../base-files/lib/preinit/79_expand_rootfs_data` | `sh -n`、工作流第 6 步断言 |
| 网口/LAN/WAN 绑定 | `devices/.../patches/zz-subao-mt7981.patch`、`board.d/02_network` | 第 6 步 grep `subao,mt7981` |
| DTS 分区/PHY/LED/按键 | `.../dts/mt7981b-subao-mt7981.dts` | 工作流 UBI 分区断言、`IMAGE_SIZE` |
| 新插件/包 | `devices/mediatek_filogic/.config` | 工作流 `.config` 和 `.manifest` 两处断言、feed 中包是否存在 |
| 说明文档 | `README.md` | 不触发构建 |

### 5. 编译过程中怎么盯

- 前 5 分钟看第 6 步（静态校验）、第 7 步（defconfig）、第 8 步（固定提交/feed 可达性）；这些失败会很快报错。
- 真正耗时在第 11 步 `Compile firmware`。失败时第 12~13 步会生成 `build-failure-log-<run_number>` artifact，看最后 3000 行和最近 8 个单包日志即可，不必从头翻全部日志。
- 成功后第 14 步日志会打印 `sysupgrade image size` 和 manifest 校验结果，第 15 步上传 `kwrt-25.12-subao_mt7981-<run_number>` artifact。

### 6. 设备端先诊断，再决定是否重新编译

- 升级后先接串口保存：`dmesg`、`logread`、`ubinfo -a`、`df -h`、`mount`、`ip link`、`cat /proc/mtd`。
- 只有确认是固件逻辑/配置问题时才重编译；如果只是 `rootfs_data` 损坏、overlay 挂载失败，可按上文恢复命令现场重建 UBI 卷并重启，不必等一次 54 分钟的构建。
- 每次云构建成功后，记得记录 run 链接、artifact、sysupgrade 大小和 manifest 关键版本到 README，方便出问题时对比。

### 7. 关于缓存的可选加速

当前工作流使用 `cachewrtbuild` 只缓存工具链（`ccache: "false"`），所以每次仍会重新编译各软件包并耗时约 53~54 分钟：

- 不要轻易改 `CACHE_MIXKEY`，也不要在普通修改时勾选 `clean_cache: true`，否则会丢失工具链缓存、明显更慢。
- 只有正式升级 `OPENWRT_COMMIT` / `KWRT_COMMIT` / feed 提交或内核版本时，才同步更换 `CACHE_MIXKEY`。
- 如果后续确实要进一步提高重复构建速度，可在单独分支测试启用 ccache（工作流 `ccache: "true"` 并在 `.config` 中启用 `CONFIG_CCACHE`，缓存 `.ccache`）或改用本地保留 `openwrt/` 目录做增量编译；这类改动会增加缓存体积，需先验证一次完整构建和缓存命中情况后再合入 `main`。
