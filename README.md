# DS5 Haptics

[English](README.en.md)

**让 DS5 能触觉一切！**

让游戏的声音在 DualSense 左右握把上产生触觉。戴着耳机也能感受脚步的方向、金属轻碰和落地的冲击。如果游戏原生支持 DualSense，但手柄反馈偏轻，也可以试试这套由声音驱动的手感。老游戏、电影和音乐同样可以体验。

**[下载 v7.0.2 · Windows x64](downloads/DS5-Haptics-v7.0.2-Windows-x64.zip?raw=1)** · [SHA-256 校验值](downloads/SHA256SUMS.txt)

个人非商业使用免费。需要 Windows x64 和 DualSense 手柄。可用 USB 数据线直连，也可用刷有 [DS5Dongle](https://github.com/awalol/DS5Dongle) 固件的树莓派 Pico 2 W 无线连接手柄。

![银白色 DualSense 手柄与左右声波](images/controller-pulse.png)

## 第一次使用

1. **连接手柄。** USB 直连时，用数据线将 DualSense 接到电脑；使用 DS5Dongle 时，将 Pico 2 W 用 USB 接到电脑，再让 DualSense 与 Pico 2 W 蓝牙配对。解压下载的 ZIP，双击 `DS5 Haptics.exe`。如果旧版还在运行，先从系统托盘退出旧版。
2. **选择两个设备。** 「音频源」选平时听游戏的耳机或音箱，「手柄输出」选 DualSense 或 DS5Dongle 对应的四声道音频设备。Windows 需支持 48 kHz 共享模式的双声道音源和四声道手柄输出。
3. **先试听，再启动。** 点击「测试脉冲」，在耳机或音箱听测试音，同时感受手柄的响应。确认后点击「启动」，再打开游戏或播放影片。

![DS5 Haptics 中文界面，显示待机状态、音源、手柄输出及触觉调节项](images/ui-zh.png)

## 调出合适的手感

- **整体太强或太弱？** 调「触觉强度」，初始值为 65%。如果只是引擎低鸣或音乐低音偏重，调「灵敏度」控制低频部分，初始值为 1.00×。
- **对白场景也在震？** 「人声抑制」默认开启，用于减少对白带来的触觉。
- **老游戏需要映射按键？** 可以用 Steam 输入配置按键，由 DS5 Haptics 根据游戏声音补充触觉。听音仍走原来的耳机或音箱。
- **想试扳机震动？** 默认关闭。启动软件后开启扳机震动，选择左侧、右侧或双侧；先松开，再按住所选扳机，就会以固定节奏震动，松开即停。可用 USB 直连，也可用以标准 DualSense 模式连接的 DS5Dongle。

## 许可

DS5 Haptics 使用 [PolyForm Noncommercial 1.0.0](LICENSE)。非商业转发请保留版权和许可声明。程序中的「许可」及随附的[完整许可与第三方声明](THIRD-PARTY-NOTICES.txt)均可查阅原文。

Required Notice: Copyright (c) 2026 KamiYin (https://github.com/KamiYin)
