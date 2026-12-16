# WS63E LiteOS SoftAP 无线接入点（WiFi AP 模式）

《物联网操作系统原理（LiteOS）》期末答辩项目。项目使用 HiHope_NearLink_DK_WS63E_V03 核心板和 fbb_ws63 LiteOS SDK，基于 SDK 自带的 wifiap 示例，完成 SoftAP 热点与 DHCP 服务器配置。

- **班级**：25 级物联网一班
- **提交人**：庹胜兵（20250302032）
- **指导教师**：夏先玉
- **项目仓库**：<https://github.com/tuoshengbing6/ws63-liteos-wifiap>
- **平台**：HiHope_NearLink_DK_WS63E_V03
- **系统**：LiteOS（fbb_ws63 SDK）
- **热点参数**：SSID `dy` / 密码 `12345678` / 信道 6 / WPA/WPA2 混合
- **网络参数**：AP `192.168.63.1/24` / 网关 `192.168.63.2` / DHCP 分配 `192.168.63.x`

## 项目简介

本项目在 WS63E 核心板上启动 SoftAP 热点，配套启动 DHCP 服务器。手机或笔记本作为 STA 扫描热点并连接后，会自动获得 192.168.63.x 地址。串口实时打印 SoftAP 启动结果、SSID、密码和 IP 地址。

项目完成了示例代码集成、Kconfig/CMake 配置、目标配置生成、固件编译、串口验证和手机接入验证。完整 `fbb_ws63` SDK 约 2 GB，不放入仓库；按 `docs/烧录与截图说明.md` 和 `sdk_patch/` 中的补丁即可复现。

## 系统组成

![系统组成](assets/softap_architecture.png)

## 目录结构

```text
.
├─ README.md
├─ LICENSE
├─ src/
│  ├─ softap_sample.c
│  └─ CMakeLists.txt
├─ sdk_patch/
│  ├─ integration.patch
│  ├─ peripheral_Kconfig_snippet.txt
│  └─ ws63_liteos_app_WIFIAP.config
├─ firmware/
│  ├─ ws63-liteos-app_all_dy.fwpkg
│  └─ ws63-liteos-app_load_only.fwpkg
├─ docs/
│  ├─ 基于WS63E的SoftAP无线接入点-项目说明文档.docx
│  ├─ 烧录与截图说明.md
│  └─ 串口预期输出.txt
└─ assets/
   ├─ softap_architecture.png
   └─ softap_startup_flow.png
```

## 集成与编译

1. 将 `src/softap_sample.c`、`src/CMakeLists.txt` 放入 `fbb_ws63/src/application/samples/peripheral/wifiap/`；
2. 按 `sdk_patch/integration.patch` 或 `sdk_patch/peripheral_Kconfig_snippet.txt` 修改 SDK 的 CMake、Kconfig 和目标配置；
3. 使用 `sdk_patch/ws63_liteos_app_WIFIAP.config` 覆盖 `src/build/config/target_config/ws63/menuconfig/acore/ws63_liteos_app.config`；
4. 编译：

```powershell
cd D:\ws63_NEW\fbb_ws63\src
$env:PATH = 'D:\vs\tools\cfbb\thirdparty\ccache;D:\vs\tools\python;D:\vs\tools\python\Scripts;D:\vs\tools\Windows\ninja;D:\vs\tools\Windows\cc_riscv32_win_env;' + $env:PATH
python fbb.py build ws63-liteos-app
```

## 烧录与验证

- 用 Type-C 数据线连接核心板，确认设备管理器出现 CH340（COMx）；
- 使用 `firmware/ws63-liteos-app_all_dy.fwpkg` 烧录，串口参数 115200、8-N-1、UTF-8；
- 复位后串口应出现 `SoftAp start success.`、`SSID: dy`、`SoftAP IP: 192.168.63.1`；
- 手机搜索 `dy`，输入密码 `12345678` 并连接；手机显示“无互联网连接”属于正常现象。

详细步骤见 [docs/烧录与截图说明.md](docs/烧录与截图说明.md)。原实训要求的两张截图文件名为：

- `20250302032_串口信息.png`
- `20250302032_手机连接热点.png`

## 项目文档

- [项目说明文档（Word）](docs/基于WS63E的SoftAP无线接入点-项目说明文档.docx)
- [烧录与截图说明](docs/烧录与截图说明.md)
- [串口预期输出](docs/串口预期输出.txt)

## 说明

本项目基于 fbb_ws63 SDK 的 wifiap 示例二次配置与集成，源码保留原 SDK 的 Apache 2.0 许可声明。GitHub 仓库不包含完整 SDK 与 `.git` 历史；完整 SDK 与构建产物请在课程提供的 fbb_ws63 工程中复现。
