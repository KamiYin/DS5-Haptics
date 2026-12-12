# DS5 Haptics

[简体中文](README.md)

Feel game audio in the left and right grips of your DualSense. Keep your headphones on and try a footstep moving across the screen, a light metallic tap, or a heavy landing. If a game already supports DualSense but its feedback feels faint, try letting its sound drive the haptics. You can also use it with older games, films, and music.

**[Download v7.0.2 for Windows x64](downloads/DS5-Haptics-v7.0.2-Windows-x64.zip?raw=1)** · [SHA-256 checksums](downloads/SHA256SUMS.txt)

Alternative download: search for `DS5-Haptics` on 「AC之间」.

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
- **Want to try trigger vibration?** It is off by default. Start the app, enable trigger vibration, and choose left, right, or both. Release the selected trigger, then press and hold it to feel a steady pulse. The vibration stops when you let go. Use a direct USB connection or a DS5Dongle set to standard DualSense mode.

## Audio setup and troubleshooting (v7.0.2)

**Required formats: 48 kHz stereo for the audio source; 48 kHz four-channel for controller output.** Set these separately on the corresponding Windows playback devices. Don't set the controller to stereo.

1. **Headphones or speakers missing from Audio source.** In Windows, go to **Settings → System → Sound → Output** and confirm the device is listed and plays sound. A USB speaker may appear as **USB Audio Device**; play a test sound to identify it. Connect the device first, then fully quit DS5 Haptics from the system tray and reopen it. If Windows lists the device but the app still doesn't, press `Win + R`, enter `mmsys.cpl`, and go to **Playback → device Properties → Advanced → Default Format**. Select a supported **48,000 Hz, 2-channel** format and reopen the app. If Windows doesn't list the device at all, check its connection before changing formats.
2. **The audio source is listed, but there are no in-game haptics.** Choose the headphones or speakers actually playing the game, not a microphone or the controller. The list shows playback devices, not game names. With the game running, verify its output in **Settings → System → Sound → Volume mixer**. If the routing is correct but there is still no response, check that the device is set to **48 kHz stereo**. If you normally use Dolby Atmos, test with a separate pair of stereo headphones instead of permanently disabling Atmos.
3. **Controller output is missing.** Use a USB data cable to connect the DualSense directly instead of pairing it to the PC over regular Bluetooth. If you use DS5Dongle, select its **48 kHz four-channel** audio device. In the **Playback** tab of `mmsys.cpl`, look for `Wireless Controller` or the dongle's audio device and make sure it isn't disabled. With a direct USB connection, try another data cable or USB port if Windows doesn't list the device.
4. **Select both devices, then run Test pulse.** If you hear the test sound but feel nothing, check controller output first. If the pulse works but the game doesn't, make sure you've selected **Start**, then check the game's actual playback device. If you're still stuck, open an issue with screenshots of both app dropdowns and the Windows **Playback** list, and say whether you're using direct USB or DS5Dongle.

## License

DS5 Haptics is distributed under [PolyForm Noncommercial 1.0.0](LICENSE). Keep the copyright and license notices with any noncommercial redistribution. The full terms are available in the app under **Licenses** and in the [licenses and third-party notices](THIRD-PARTY-NOTICES.txt).

Required Notice: Copyright (c) 2026 KamiYin (https://github.com/KamiYin)
