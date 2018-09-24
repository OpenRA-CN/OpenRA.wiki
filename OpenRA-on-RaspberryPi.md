![OpenRABerry](http://i.imgur.com/NqncNp3.png)
### Playing OpenRA on a RaspberryPi

OpenRA is at this point "unplayable" on a RaspberryPi-3 (tested with gpu-mem = 512) but you can actually run it.
The [heat-indicator](https://s9.postimg.org/phynua5tn/over_temperature_85.png) will get triggered on the top-right, warning you that your RaspberryPi is getting hot (80-85+'C)


* [Suggestion: OpenRA on Raspberry Pi 3](https://github.com/OpenRA/OpenRA/issues/12231)
* [RaspberryPi Forum Discussion](https://www.raspberrypi.org/forums/viewtopic.php?f=78&t=62527)

### How to Set up a Dedicated Server
1. Make sure you have **[Raspbian Stretch](https://www.raspberrypi.org/downloads/raspbian/)** installed on your Pi
2. You need a established connection via network-cable or WiFi to get the server working at the end

The following list provides package dependencies required for running OpenRA as dedicated server.
This is a community initiative, be prepared to get your hands dirty.

#### Running on Raspbian
```bash
sudo apt-get install mono-runtime libmono2.0-cil libsdl2-2.0 \ 
	libmono-system-core4.0-cil libmono-system-drawing4.0-cil libmono-system-data4.0-cil \ 
	libmono-system-numerics4.0-cil libmono-system-runtime-serialization4.0-cil \
	libmono-system-xml-linq4.0-cil libgl1-mesa-dri liblua5.1-0

wget https://github.com/OpenRA/OpenRA/releases/download/release-20180307/openra_release.20180307_all.deb

sudo dpkg -i openra_release.20180307_all.deb

sudo cp /usr/lib/openra/launch-dedicated.sh /usr/lib/openra/my-dedicated.sh
```
Note: replace the release-verion with the current openRA version if a later one exists.

Now edit `/usr/lib/openra/my-dedicated.sh` server settings as explained at [installation steps](https://github.com/OpenRA/OpenRA/wiki/Dedicated).

Start the server with `./my-dedicated.sh` , you can tell that it's working when you see the message `Master server communication established`

![Established](http://i.imgur.com/Ee1GWAj.jpg)

#### Port Forwarding
Make sure you have forwarded the necessary ports for your OpenRA server in your router.

You can look up the address of your Raspberry PI with this command (substitute `eth0` as necessary):

```bash
ifconfig eth0 | grep 'inet addr:' | cut -d: -f2 | awk '{ print $1}'
```

#### Run OpenRA dedicated on system startup
```bash
sudo su
useradd --system --home=/usr/lib/openra --create-home --shell=/sbin/nologin openra


cat << EOF > /lib/systemd/system/openra.service
[Unit]
Description=OpenRA Dedicated Server

[Service]
ExecStart=/usr/lib/openra/my-dedicated.sh
ExecReload=/bin/kill -HUP $MAINPID
KillMode=mixed
Restart=on-failure
WorkingDirectory=~
User=openra

[Install]
WantedBy=multi-user.target
EOF


systemctl daemon-reload  # Optional unless the service already existed.
systemctl enable --now openra.service
systemctl status openra.service
```