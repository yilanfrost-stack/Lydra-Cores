# Lydra Sky · Android ARM64

在 Lydra Sky 中打开「设置 → 关于 Lydra → 内核更新」，分别检查并选择要下载的内核。2.0.5 使用独立的 .lcore 文件，可在两项都下载好后断开连接并重启一次 Lydra。每项都能单独撤销或恢复内置版本。无需在系统中安装内核。

| 客户端 | Xray 适配版 | Tsubasa 适配版 |
| --- | --- | --- |
| 2.0.5（native-v1） | [26.12.22](native-v1/xray/latest.txt) | [314.72](native-v1/tsubasa/latest.txt) |
| 2.0.4（100119） | [26.12.22](100119/xray/latest.txt) | [313.71](100119/tsubasa/latest.txt) |
| 2.0.3（100118） | [26.12.22](100118/xray/latest.txt) | [313.71](100118/tsubasa/latest.txt) |

native-v1 的签名清单绑定接口版本、组件名、版本号、文件长度、压缩包和原生库各自的 SHA-256。客户端使用 Sky 证书验证签名，只有用户选择更新时才下载。2.0.3 和 2.0.4 继续使用对应版本代码目录下的旧式 Android 分包。

## 来源与许可

- [AndroidLibXrayLite v26.12.22](https://github.com/2dust/AndroidLibXrayLite/tree/v26.12.22) 使用 LGPL 许可。ARM64 库取自[原始发布文件](https://github.com/2dust/AndroidLibXrayLite/releases/tag/v26.12.22)，二进制内容未改动。[Xray-core 对应源码](https://github.com/XTLS/Xray-core/tree/cb0b20ee851d) 使用 MPL 2.0。
- [Tsubasa 314.72](https://github.com/AFK-in-RL/tsubasa/tree/v1.314.72)、[Tsubasa 313.91](https://github.com/AFK-in-RL/tsubasa/tree/v1.313.91) 和 [Tsubasa 313.71](https://github.com/AFK-in-RL/tsubasa/tree/v1.313.71) 的安卓适配组件仅限非商业用途，受 [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0) 约束。Required Notice: Copyright 2026 AFK-in-RL (https://github.com/AFK-in-RL)
- 具体许可、上游链接及通知随各组件保存在 `assets/licenses/` 中。
