# TeaCup · 互动占卜茶杯

[English guide](README.en.md) · [Download English installer](https://github.com/violaawwh/TeaCup/raw/main/TeaCup-EN.zip)

长按圆屏注入虚拟茶水，轻摇、倒扣、翻回，等星星聚成签文图案。水面由开发板独立绘制，离线也能玩。

**[下载完整安装包](https://github.com/violaawwh/TeaCup/raw/main/TeaCup.zip)** · 包含安装脚本、PlatformIO 源码和两个 STL。已拿到含 install.py 的文件夹就不用重复下载。

## 先准备这几样

- [微雪 ESP32-S3-Touch-AMOLED-1.75](https://www.waveshare.com/wiki/ESP32-S3-Touch-AMOLED-1.75)，466 × 466 圆屏、16 MB Flash、8 MB PSRAM。请核对完整型号，其他版本未测试。
- 一根能传数据的 USB Type-C 线和一台电脑。首次安装需要联网，先别连茶杯热点。
- 可选配单节 3.7 V 锂电池，MX1.25 2P。按厂商说明核对极性和尺寸，先用 USB 调通。电池模式曾出现黑屏，尚未确认原因，遇到异常请断开电池，勿绕过保护电路。
- 仅作干燥环境下的电子道具，请勿装水或饮用。

## 下载安装

1. 解压 TeaCup.zip。安装 [Python 3.11](https://www.python.org/downloads/)，Windows 保留 Python Launcher。无需安装 Arduino 或手动编译。
2. 只接这一块板，关闭串口监视器。刷写会覆盖原程序和分区表，有需要请先备份。
3. Windows 双击 `install.bat`。macOS 双击 `install.command`，或在解压目录打开终端执行 `python3 install.py`。Linux 使用同一命令，需可用的 venv 和串口权限。
4. 脚本在本地虚拟环境安装 PlatformIO 并识别端口。确认板型后输入 `YES` 回车。首次自动下载工具链并编译需要几分钟，请保持联网。写入期间保持连接，完成后若未启动，按 RESET。
5. 找不到端口时先换数据线。仍不行就按住 BOOT，按下并松开 RESET，再松开 BOOT，重新运行脚本。

## 第一次玩

杯口朝上，长按圆屏加水到约三分之一以上再松手。轻摇后让圆屏朝下保持约 1 秒，再翻回来看图案。以上为默认设置，实际触发条件可在控制台修改。

## 手机与控制台

连接 Wi-Fi **TeaCup**，密码 `teacup466`，提示没有互联网时保持连接。用浏览器输入完整地址。

| 地址 | 用途 |
| --- | --- |
| [设备首页](http://192.168.4.1/) | 查看手机连接说明 |
| [控制台](http://192.168.4.1/admin) | 设置水位、倒扣时间和签文权重。权重为 0 暂停使用，至少留一签启用 |
| [手机占卜](https://192.168.4.1/) | 允许动作访问，稳住手机再倾斜模拟倒茶，杯子倒扣后点「揭晓答案」 |
| [水面测试](https://192.168.4.1/water/) | 手机预览、加水测试、侧视和校准。已取消投屏 |

控制台免登录，同热点的人都能改设置。请在可信环境中使用。

手机 HTTPS 为可选功能。每块板自行生成证书。只信任自己控制的设备，勿安装来源不明的根证书。可通过 USB 串口以 115200 波特率发送大写 P，将返回的完整 XML 保存为 TeaCup.mobileconfig，传给自己的 iPhone。检查描述文件仅包含本机的 TeaCup Local 根证书，再在「设置 → 通用 → VPN 与设备管理」安装，在「通用 → 关于本机 → 证书信任设置」开启信任。用完可在设备管理中移除。只玩圆屏无需安装证书。

## 3D 打印与装配

解压后在切片软件中按毫米导入，保持 100% 比例。白瓷平底版有两个零件。

| 文件 | 数量 | 外接尺寸（毫米） |
| --- | --- | --- |
| models/cup.stl 平底杯身 | 1 | 84.71 × 64.20 × 47.19 |
| models/retaining-ring.stl 遮边压圈 | 1 | 53.40 × 53.40 × 3.92 |

建议杯底朝下，预览杯柄下方是否需要支撑。先试打压圈核对屏幕边缘。断电试装，屏幕朝杯口，留出按键和线材空间，确认压圈不挤压玻璃、电池或排线后再固定。尚未验证不同打印机的装配公差。

## 开发者

源码在 firmware 目录。安装 PlatformIO Core 后，在解压根目录运行 `pio run -d firmware` 编译，或 `pio run -d firmware -t upload` 直接刷入源码构建版本。字体及 Three.js 等第三方许可随源码保留。
