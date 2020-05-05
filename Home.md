Welcome to the mlbrowser wiki!

In order to use mlbrowser on a RaspberryPi 4 with multiple screens in 1080p@25:

```
/boot/config.txt

disable_overscan=1

hdmi_mode:0=33
hdmi_group:0=1

hdmi_mode:1=33
hdmi_group:1=1
```

Some silencing:
```
/boot/cmdline.txt
quiet loglevel=2 logo.nologo vt.global_cursor_default=0 vt.cur_default=1 consoleblank=0
```

I do not yet know how to tame eglfs going to two screens with dtoverlay=vc4-fkms-v3d so for now, this is disabled.

To run the application on individual screens:
```
QT_QPA_PLATFORM=linuxfb:fb=/dev/fb0 ./mlbrowser http://stefan.konink.de/
QT_QPA_PLATFORM=linuxfb:fb=/dev/fb1 ./mlbrowser https://cmbaas.com/
```


In addition a systemd service can be defined. Accompanied by an easily editable file in windows at /boot/urls.txt.

```
mlbrowser@.service 

[Unit]
Description=MLBrowser
After=syslog.target network.target

[Service]
Restart=always
RestartSec=30
User=skinkie
EnvironmentFile=/boot/urls.txt
Environment=QT_QPA_PLATFORM=linuxfb:fb=/dev/%I 
ExecStart=/usr/local/bin/mlbrowser ${%I_URL}

[Install]
WantedBy=multi-user.target
```

```
/boot/urls.txt

fb0_URL=http://stefan.konink.de/
fb1_URL=httsp://cmbaas.com/
```