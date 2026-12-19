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
| 源码分支 | `fxfall/ZWRT@next` |
| 内核 | Linux 7.3.8（ImmortalWrt 25.12 / apk） |

## 已开启的插件 / 主题

- ZWRT 内置：`luci-app-zte-pon`、`luci-app-zte-sqm`、`luci-app-zte-iptv`、`luci-app-zte-audit`、`luci-app-prism`、`luci-app-lumen`、`luci-app-fwupdate`
- 第三方：`tailscale` + `luci-app-tailscale-community`（上游 feed）
- MaoFan 主题：`maofan-data`、`maofan-stun`、`luci-app-maofan`、`luci-theme-maofan`，以及推荐的 `nlbwmon`
- 开启 `ccache` 与 `initramfs.itb`（SG350H 首次 TTL 刷机需要）


