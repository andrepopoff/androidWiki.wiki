1. Install an ARM translation zip file. For example, [here](https://github.com/m9rco/Genymotion_ARM_Translation)
2. Push your zip file to /sdcard/download
```
adb push Genymotion_ARM_Translation_v1.1.zip /sdcard/download
```
3. Flash zip file
```
adb shell flash-archive.sh /sdcard/download/Genymotion-ARM-Translation_v1.1.zip
```
4. Reboot
```
adb reboot
```