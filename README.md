# ZWRT 自动编译仓库 — STAR SG350H

基于 [fxfall/ZWRT 教程 #269](https://github.com/fxfall/ZWRT/issues/269) 的轻量构建仓库：只保存配置和 GitHub Actions 工作流，不 Fork 源码库。每次编译自动拉取 `fxfall/ZWRT@next` 最新代码，产物发布到本仓库 Releases。

## 目录结构

```
.
├── configs/my.config                 # 机型、插件、主题配置
└── .github/workflows/build-zwrt.yml  # 自动编译 + ccache 缓存 + Release 发布
```

## 目标设备

| 项目 | 值 |
| --- | --- |
| 机型 | STAR SG350H（兼容 SG351 / SG350 v1.1） |
| 设备 ID | `star_sg350h` |
| Target | `zte / zx279133` |
| 源码分支 | `fxfall/ZWRT@next` |
| 内核 | Linux 7.3.8（ImmortalWrt 25.12 / apk） |

## 已开启的插件 / 主题

- ZWRT 内置：`luci-app-zte-pon`、`luci-app-zte-sqm`、`luci-app-zte-iptv`、`luci-app-zte-audit`、`luci-app-prism`、`luci-app-lumen`、`luci-app-fwupdate`
- 第三方：`tailscale` + `luci-app-tailscale-community`（上游 feed）
- MaoFan 主题：`maofan-data`、`maofan-stun`、`luci-app-maofan`、`luci-theme-maofan`，以及推荐的 `nlbwmon`
- 开启 `ccache` 与 `initramfs.itb`（SG350H 首次 TTL 刷机需要）

## 使用方法

1. 仓库 Settings → Actions → General → Workflow permissions，勾选 **Read and write permissions**。
2. 进入 **Actions** → 左侧 **Build ZWRT Firmware (SG350H)** → **Run workflow**。
   - 首次编译约 45–90 分钟；后续命中缓存通常 15–25 分钟。
   - 可在运行日志 `Build firmware` 步骤末尾查看 ccache 命中率。
3. 编译完成后在右侧 **Releases** 下载：
   - `*-initramfs.itb`（首次 TTL/TFTP 引导）
   - `*-squashfs-sysupgrade.bin`（正式系统）
   - `sha256sums`、`*.manifest`
4. **在线升级**：刷机后在 LuCI 的固件升级插件中把目标仓库改为 `<你的用户名>/zwrt-build-sg350h`，即可检测并升级新 Release。

## 常用调整

- **增减内置插件**：编辑 `configs/my.config`，添加 `CONFIG_PACKAGE_<包名>=y`；不需要的写成 `# CONFIG_PACKAGE_<包名> is not set`。
- **加第三方 feed**：在 `build-zwrt.yml` 的 `Add custom feeds / plugins` 步骤中追加 `echo "src-git <名称> <仓库地址>" >> feeds.conf.default`，并在 `my.config` 中开启对应包名。
- **每周自动编译**：取消工作流里 `schedule` 两行的注释（当前为周日 20:00 UTC / 北京时间周一 04:00）。
- **自建 kmod 源**：运行时勾选 `all_kmods`，Release 会附带 `zwrt-kmods-packages.tar.zst`。
- **缓存清理**：若 Actions 缓存接近 10 GB 上限，在 Actions → Caches 页面删除旧条目。

## 刷机提示（SG350H）

- TTL 串口 115200 8N1，仅接 TX/RX/GND，严禁接 VCC。
- 首次刷机先用 `initramfs.itb` 经 TFTP 引导进内存系统，再刷入 `sysupgrade.bin`（不保留配置）。
- 重启时串口出现 `search kernel0 image failed` 属正常现象，原厂 zxboot 会引导 `kernel1`。
- 详见[官方 SG350H TTL 刷机教程](https://github.com/fxfall/ZWRT/blob/next/docs/ttl-flash-sg350h.md)。
