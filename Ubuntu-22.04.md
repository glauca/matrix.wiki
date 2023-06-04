# Ubuntu 22.04

## Wifi驱动

+ [Linux Driver for USB WiFi Adapters that are based on the RTL8811CU, RTL8821CU, RTL8821CUH and RTL8731AU Chipsets](https://github.com/morrownr/8821cu-20210916)

## 编辑器

+ [Sublime Text](https://www.sublimetext.com/)
+ [Sublime Merge](https://www.sublimemerge.com/)
+ [VS Code](https://code.visualstudio.com/docs/setup/linux/)

## Postman

+ [Postman](Postman)

```bash
curl -o- "https://dl-cli.pstmn.io/install/linux64.sh" | sh
```

## v2raya

+ [fhs-install-v2ray](https://github.com/v2fly/fhs-install-v2ray)
+ [v2rayA](https://github.com/v2rayA/v2rayA)
+ [v2raya](https://v2raya.org/)

## Libimobiledevice

+ [Libimobiledevice](https://github.com/libimobiledevice/libimobiledevice/)
+ [用这个开源工具在 Linux 上访问你的 iPhone](https://linux.cn/article-13737-1.html)

```bash
$ sudo apt install usbmuxd libimobiledevice6 libimobiledevice-utils

$ ifuse --help

$ mkdir ~/iPhone
$ ifuse ~/iPhone
```

## 办公套件

+ [ToDesk](https://www.todesk.com/)
+ [百度输入法](https://srf.baidu.com/site/guanwang_linux/index.html)
+ [微信](https://www.ubuntukylin.com/applications/106-cn.html)
+ [LibreOffice](https://zh-cn.libreoffice.org/)
+ [WPS](https://www.wps.cn/)
+ [网易云音乐](https://d1.music.126.net/dmusic/netease-cloud-music_1.2.1_amd64_ubuntu_20190428.deb)

```bash
$ vim /opt/netease/netease-cloud-music/netease-cloud-music.bash

#!/bin/sh
HERE="$(dirname "$(readlink -f "${0}")")"
export LD_LIBRARY_PATH=/opt/netease/netease-cloud-music/libs
export QT_PLUGIN_PATH="${HERE}"/plugins
export QT_QPA_PLATFORM_PLUGIN_PATH="${HERE}"/plugins/platforms
cd /lib/x86_64-linux-gnu/
exec "${HERE}"/netease-cloud-music $@
```