# app-Termux-performance

App Inspector: Package Name
https://play.google.com/store/apps/details?id=com.jgba.appinspector&pcampaignid=web_share

Shizuku
https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api&pcampaignid=web_share

Termux
https://f-droid.org/packages/com.termux/

Requirements:

- Android device
- Termux
- Shizuku (properly activated and authorized)

Instructions:

1. Open Termux and run the Game Booster Tool.
2. Make sure Shizuku is running and connected.
3. Select Apply Game Optimization.
4. Enter your game's package name when requested.
5. Select the optimization commands you want to apply (1–5).
6. Wait until the process finishes and check the results.

Restore Settings:

- Select Restore Settings to revert the supported changes.
- The tool uses previously saved settings whenever available.

Note: Some commands may not be supported on every Android version or device. Performance improvements are not guaranteed.

```termux-setup-storage```

```sh /sdcard/Ko/rish -c "cat /sdcard/Ko/rish" > ~/rish```

```sh /sdcard/Ko/rish -c "cat /sdcard/Ko/rish_shizuku.dex" > ~/rish_shizuku.dex```

```chmod +x ~/rish ~/rish_shizuku.dex```

```sh /sdcard/Ko/rish -c "cat /sdcard/Ko/perf.sh" > ~/perf.sh```

```chmod +x ~/perf.sh```

```cp /sdcard/Ko/perf.sh ~/```

```bash perf.sh```
