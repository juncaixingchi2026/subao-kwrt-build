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
        │   └── target/linux/mediatek/dts/mt7981b-subao-mt7981.dts
        └── patches/
            └── zz-subao-mt7981.patch
```

- `build-subao.yml`：自动拉取 OpenWrt `openwrt-25.12` 和 Kwrt `25.12` 的 `devices/common`、`devices/mediatek_filogic`，用本项目文件覆盖后编译，只编 `subao_mt7981` 一个设备。
- `mt7981b-subao-mt7981.dts`：SUBAO 的 DTS（网口 / LED / Key 按原 DTS 映射，其余使用 25.12 标准写法）。
- `zz-subao-mt7981.patch`：在 `02_network` 中把 `subao,mt7981` 绑定为 LAN=`lan1~lan4`、WAN=`eth1`。
- `build-subao.yml` 在应用补丁后，会直接向 `target/linux/mediatek/image/filogic.mk` 末尾追加 `Device/subao_mt7981` 定义（不再依赖容易因上游更新而失效的 hunk 上下文）。
- `.config`：启用 `subao_mt7981`，关闭 `TARGET_MULTI_PROFILE` / `TARGET_ALL_PROFILES` / `ALL_NONSHARED` / `ALL_KMODS`，避免云主机上编译全部设备导致超时。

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
kwrt-mediatek-filogic-subao_mt7981-squashfs-sysupgrade.bin   # 正式刷机固件（约 16MB）
kwrt-mediatek-filogic-subao_mt7981-initramfs-kernel.bin      # initramfs 临时引导固件（约 15MB）
kwrt-mediatek-filogic-subao_mt7981.manifest
sha256sums
```

### 已验证的云端构建

2026-12-18 第 10 次运行（commit `601094c`）已成功编译，耗时约 1 小时 31 分钟：

- 运行页面：https://github.com/juncaixingchi2026/subao-kwrt-build/actions/runs/50246732591
- Artifact：`kwrt-25.12-subao_mt7981-10`

失败时也会上传 `build-failure-log-<run_number>`，里面有最后 3000 行编译日志，方便定位；也可以直接看 Actions 日志。

## 工作流做了什么

1. 拉取 OpenWrt `openwrt-25.12`。
2. 稀疏拉取 Kwrt `25.12` 的 `devices/common` 和 `devices/mediatek_filogic`（保持与 25.12 同步）。
3. 用本仓库的 `devices/` 覆盖 Kwrt 对应文件。
4. 执行 Kwrt 的 `devices/common/diy.sh`（添加 kiddin9 feed、应用 Kwrt 定制）。
5. 写入 `.config`（Kwrt 公共配置 + SUBAO 目标配置）。
6. 执行 Kwrt 的 `devices/mediatek_filogic/diy.sh`，复制 `diy/` 文件（包含 SUBAO DTS）。
7. 应用 Kwrt `devices/mediatek_filogic/patches/` 下的补丁 + 本项目 `zz-subao-mt7981.patch`。
8. 向 `filogic.mk` 末尾追加 `Device/subao_mt7981` 定义。
9. `make defconfig`，并校验只启用了 `subao_mt7981` 一个设备。
9. `make -j` 编译。
10. 上传 `*subao*` 固件和 `sha256sums`。

## 已配置的硬件映射

- SoC：MT7981
- RAM：256MB
- LAN：MT7531，`lan1` ~ `lan4`，CPU 口接 `gmac0` 2500base-x fixed-link
- WAN：`gmac1` 2500base-x → EN8811H（MDIO 地址 15，PHY ID `03a2.a411`）
- EN8811H 驱动包：`kmod-phy-airoha-en8811h`（自动依赖 `airoha-en8811h-firmware`）
- Flash：SPI-NAND + NMBM
- 分区沿用原厂 DTS：
  - `bl2` 0x00000 +0x100000
  - `u-boot-env` 0x100000 +0x80000
  - `factory` 0x180000 +0x200000
  - `fip` 0x380000 +0x200000
  - `ubi` 0x580000 +0x4000000
  - `config2` 0x6680000 +0x100000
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
4. **分区布局**：`ubi` 结束于 `0x4580000`，而 `config2` 从 `0x6680000` 开始，中间有空档，建议用原厂系统 `cat /proc/mtd` 核对。
5. **刷机安全**：首次刷机建议先备份原厂全部分区（尤其 `factory` 校准数据），并确认有串口/救砖手段，再从原厂固件或 U-Boot 刷入 OpenWrt/Kwrt。不要直接照搬其他机型的 factory 镜像。
6. **WIFI EEPROM**：当前 DTS 按 OpenWrt 25.12 的 nvmem 写法，从 `factory` 分区偏移 `0x0`（长度 `0x1000`）读取 `eeprom@0`；如果原厂校准数据偏移不同，需要调整 `eeprom_factory_0` 的 `reg`。
7. 本项目已经关闭 `ALL_NONSHARED` / `ALL_KMODS` 和多 profile，只编当前 profile 以及 `.config` 中明确选中的包。如果以后需要其它额外插件/kmod，在 `.config` 里追加对应 `CONFIG_PACKAGE_xxx=y`，或改 `DEVICE_PACKAGES`。

## 说明

- 该工作流不会修改或依赖 `kiddin9/Kwrt` 的官方 workflow，而是在自己的仓库里独立执行同样的定制流程，因此不需要 `TOKEN_KIDDIN9` 等 Secrets。
- `build-subao.yml` 与 Kwrt `25.12` 的 `devices/common/diy.sh` 保持同步调用；如果 Kwrt 上游改动了 `diy.sh` 的调用方式，可能需要跟着调整工作流。
