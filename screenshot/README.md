# Screenshot

Tested on: 
- Google Play Games on PC Developer Emulator (GPGPCDE): [26.11.281.0](https://github.com/sekedus/omaha/blob/d399448/data.json#L1028) (Stable)
- Magisk: [31.1](https://github.com/topjohnwu/Magisk/releases/tag/v31.1)

ㅤ
<details>
<summary>List of applications installed by the user (third party applications) along with their version names using ADB.</summary>
ㅤ

Run:
```sh
adb shell "for pkg in \$(pm list packages -3 | cut -f 2 -d ':'); do echo -n \"\$pkg \"; dumpsys package \$pkg | grep versionName | head -n 1 | sed 's/ *versionName=//'; done"
```

```sh
com.aurora.store 4.8.5
com.dergoogler.mmrl v34296-release
org.fossify.gallery 1.2.1
com.topjohnwu.magisk 31.1
ru.zdevs.zarchiver 1.0.10
com.termux 0.118.3
com.dogusumit.softkeys2 2.0
ru.andr7e.deviceinfohw 5.25.0
com.bq.c.tmnrsup 384.2
mark.via.gp 7.5.0
rk.android.app.shortcutmaker 5.0.7
com.machiav3lli.backup 8.4.0-1
com.appcluster.longsnap_auto_scroll_screenshot 1.1
com.socialnmobile.dictapps.notepad.color.note 4.9.4
dev.ukanth.ufirewall 3.6.1
com.pilmog.skyforce 1.4
org.adaway 6.1.4
com.amaze.filemanager 3.11.5
com.tafayor.killall 1.58.0
app.lawnchair 14.Beta 3
com.anu.developers3k.rootchecker 3.1.0
```
</details>

ㅤ

![GPGPCDE-homescreen](./GPGPCDE-homescreen.png)

![GPGPCDE-app-drawer](./GPGPCDE-app-drawer.png)

![GPGPCDE-device-info](./GPGPCDE-device-info.png)

![GPGPCDE-magisk](./GPGPCDE-magisk.png)

![GPGPCDE-root-check](./GPGPCDE-root-check.png)

![GPGPCDE-install-unknown](./GPGPCDE-install-unknown.png)

![GPGPCDE-test-game-1](./GPGPCDE-game-test-1.png)

![GPGPCDE-test-game-2](./GPGPCDE-game-test-2.png)

![GPGPCDE-test-game-2](./GPGPCDE-game-test-3.png)

![GPGPCDE-soft-keys-2-settings](./GPGPCDE-soft-keys-2-settings.png)
