Welcome to the mlbrowser wiki!

In order to use mlbrowser on a RaspberryPi 4 with multiple screens in 1080p@30:

/boot/config.txt
```
hdmi_mode:0=74
hdmi_group:0=1

hdmi_mode:1=74
hdmi_group:1=1
```

I do not yet know how to tame eglfs going to two screens with dtoverlay=vc4-fkms-v3d so for now, this is disabled.

To run the application on individual screens:
```
QT_QPA_PLATFORM=linuxfb:fb=/dev/fb0 ./mlbrowser http://stefan.konink.de/
QT_QPA_PLATFORM=linuxfb:fb=/dev/fb1 ./mlbrowser https://cmbaas.com/
```