# ZWRT 自动编译仓库 — STAR SG350H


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
| 源码分支 | `ratulation11233/ZWRT@next`（上游 `fxfall/ZWRT` 退役 `next` 后的快照，提交 `8c7d5d7`） |
| 内核 | Linux 7.3.8（ImmortalWrt 25.12 / apk） |
| 默认 LAN IP | `192.168.0.1/24`（DHCP 网段 `192.168.0.0/24`） |

## 默认管理地址

首次启动 / 恢复出厂设置后，路由器管理地址为 `http://192.168.0.1`（`root`，空密码）。
由 `configs/my.config` 中的 `CONFIG_TARGET_DEFAULT_LAN_IP_FROM_PREINIT=y` 与 `CONFIG_TARGET_PREINIT_IP="192.168.0.1"` 实现，failsafe 地址也同步改为 `192.168.0.1`。
TTL/TFTP 刷机阶段 U-Boot 仍使用 `192.168.1.1` / `192.168.1.100`，与系统默认 LAN IP 无关。

## 已开启的插件 / 主题

- ZWRT 内置：`luci-app-zte-pon`、`luci-app-zte-sqm`、`luci-app-zte-iptv`、`luci-app-zte-audit`、`luci-app-lumen`、`luci-app-fwupdate`
- MaoFan 主题：`maofan-data`、`maofan-stun`、`luci-app-maofan`、`luci-theme-maofan`，以及推荐的 `nlbwmon`
- 开启 `ccache` 与 `initramfs.itb`（SG350H 首次 TTL 刷机需要）


