# DS5 Haptics

[简体中文](README.md)

Feel game audio in the left and right grips of your DualSense. Keep your headphones on and try a footstep moving across the screen, a light metallic tap, or a heavy landing. If a game already supports DualSense but its feedback feels faint, try letting its sound drive the haptics. You can also use it with older games, films, and music.

**[Download v7.0.2 for Windows x64](downloads/DS5-Haptics-v7.0.2-Windows-x64.zip?raw=1)** · [SHA-256 checksums](downloads/SHA256SUMS.txt)

Free for personal, noncommercial use. You need a Windows x64 PC and a DualSense controller. Connect the controller directly with a USB data cable, or connect it wirelessly through a Raspberry Pi Pico 2 W running [DS5Dongle](https://github.com/awalol/DS5Dongle).

![Silver DualSense illustration with sound waves on the left and right](images/controller-pulse.png)

## Get started

1. **Connect the controller.** Use a USB data cable to connect the DualSense directly to your PC. For DS5Dongle, plug the Pico 2 W into your PC via USB and pair the DualSense with the Pico 2 W over Bluetooth. Extract the downloaded ZIP and open `DS5 Haptics.exe`. If an older version is running, exit it from the system tray first.
2. **Choose two devices.** Under **Audio source**, select the headphones or speakers you normally use. Under **Controller output**, select the four-channel audio device for your DualSense or DS5Dongle. Windows must support 48 kHz shared-mode stereo capture and four-channel controller output.
3. **Test, then start.** Select **Test pulse**. You should hear the test sound on your usual listening device and feel the controller respond. Select **Start**, then launch your game or play a film.

![DS5 Haptics in English showing standby, the audio devices, and haptic controls](images/ui-en.png)

## Adjust the feel

- **Too strong or too subtle?** Adjust **Haptic intensity**, initially 65%. If only engine rumble or bass feels too strong, adjust **Sensitivity**, which controls the low-frequency response and starts at 1.00×.
- **Feeling too much dialogue?** **Speech suppression** is on by default to reduce haptics from speech.
- **Playing an older game?** Use Steam Input for button mapping and DS5 Haptics for feedback from the game’s sound. Keep listening through your usual speakers or headphones.
- **Want to try adaptive triggers?** They are off by default. Start the app, enable trigger feedback, and choose the left, right, or both triggers. Release the selected trigger before pressing and holding it. The effect stops when you let go. This feature requires a standard USB DualSense that the app can identify individually.

## License

DS5 Haptics is distributed under [PolyForm Noncommercial 1.0.0](LICENSE). Keep the copyright and license notices with any noncommercial redistribution. The full terms are available in the app under **Licenses** and in the [licenses and third-party notices](THIRD-PARTY-NOTICES.txt).

Required Notice: Copyright (c) 2026 KamiYin (https://github.com/KamiYin)
