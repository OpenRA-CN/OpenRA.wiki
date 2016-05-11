![OpenRABerry](http://i.imgur.com/NqncNp3.png)
### Playing OpenRA on a RaspberryPi
According to a Irc-converstation with Paul Chote in 2015 (RaspberryPi2)

1. add xamarin's mono repository
2. install sdl dependency plus all the mono crap
3. clone and compile openra
4. cry when you see it only runs at 1.5fps  

(he was using whatever gl support shipped with jessie with the vram turned to max)

### How to Set up a Dedicated Server
1. Make sure you have **[Raspbian Jessie](https://www.raspberrypi.org/downloads/raspbian/)** installed on your Pi
2. You need a established connection via network-cable to get the server working at the end

The following list provides package dependencies required for running OpenRA as dedicated server.
This is a community initiative, be prepared to get your hands dirty.

#### Running on Raspbian
    sudo apt-get install mono-runtime libmono2.0-cil libsdl2-2.0 \ 
                         libmono-system-core4.0-cil libmono-system-drawing4.0-cil libmono-system-data4.0-cil \ 
                         libmono-system-numerics4.0-cil libmono-system-runtime-serialization4.0-cil \
                         libmono-system-xml-linq4.0-cil libgl1-mesa-dri liblua5.1-0
       
    wget https://github.com/OpenRA/OpenRA/releases/download/release-20151224/openra_release.20151224_all.deb
    sudo dpkg -i openra_release.20151224_all.deb 

    sudo cp /usr/lib/openra/launch-dedicated.sh /usr/lib/openra/my-dedicated.sh

Now edit `/usr/lib/openra/my-dedicated.sh` server settings as explained at [installation steps](https://github.com/OpenRA/OpenRA/wiki/Dedicated).

#### Port Forwarding
Make sure you have forwarded the necessary ports for your OpenRA server in your router.

You can look up the address of your Raspberry PI with this command (substitute `eth0` as necessary):

`ifconfig eth0 | grep 'inet addr:' | cut -d: -f2 | awk '{ print $1}'`

#### Run OpenRA dedicated on system startup
    sudo su
    useradd -d /home/openra -m -s /sbin/nologin openra
    

    cat << EOF > /lib/systemd/system/openra.service
    [Unit]
    Description=OpenRA dedicated server
    After=ssh.service

    [Service]
    ExecStart=/usr/lib/openra/my-dedicated.sh
    ExecReload=/bin/kill -HUP $MAINPID
    KillMode=process
    Restart=on-failure
    WorkingDirectory=/usr/lib/openra
    User=openra

    [Install]
    Alias=openra.service
    EOF


    systemctl daemon-reload
    service openra start
    service openra status
