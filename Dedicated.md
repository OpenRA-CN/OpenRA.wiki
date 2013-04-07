***
Original developer [keks-n](https://github.com/kekekeks)<br />
Ported into OpenRA by [ihptru](https://github.com/ihptru)

***
State: **working**; search for dedicated related [bug reports](https://github.com/OpenRA/OpenRA/issues/search?q=dedicated)

***
Requirements:<br />
Linux - _**works**_<br />
Windows - _**help testing**_<br />
Mac OSX - _**help testing**_<br />
<br />
Mods supporting dedicated:<br />
RA - _**yes**_<br />
CNC - _**yes**_<br />
D2k - _**yes**_<br />
***

To run:<br />
* Fetch required version of OpenRA<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; _If you compile from sources you will have to edit mods/\<mod name\>/mod.yaml to specify correct version!_ <br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;a) Compile ( **make all** )<br />
* It's better if you run OpenRA Dedicated server from bash script with "while loop" because it can crash and you won't even know about it.<br />
&nbsp;&nbsp;&nbsp;&nbsp;a) Create a file "start.sh" inside of OpenRA root directory<br />
&nbsp;&nbsp;&nbsp;&nbsp;b) Put next contents into it: <br />
```
#!/bin/bash
Name="My_Dedicated_Server"
Mod="ra"
Dedicated="True"
DedicatedLoop="True"
ListenPort=1234
ExternalPort=1234
AdvertiseOnline="True"
Map="ba403f6bcb4cae934335b78be42f714992b3a71a"

while true; do
     mono OpenRA.Game.exe Game.Mods=$Mod Server.Dedicated=$Dedicated Server.DedicatedLoop=$DedicatedLoop \
     Server.Name=$Name Server.ListenPort=$ListenPort Server.ExternalPort=$ExternalPort \
     Server.AdvertiseOnline=$AdvertiseOnline Server.Map=$Map
done
```

* Change file permissions ( **chmod +x start.sh** ) and run it ( **./start.sh** )<br />

***
Special notes:<br />
* Using Null Renderer, Null SoundEngine<br />
* Ignores DEV versions to join<br />
* A first client is admin; if admin leaves, last connected client becomes a new admin<br />
* A new instance is spawned once previous game is finished (counting that you are using Server.DedicatedLoop=True). If game is started with 1 client, a new instance is spawned immediately (we can destroy OpenRA process - it will not affect client's game)<br />
* If you know some coding, you can easily forbid cheats/kick/bots/force-start/spot-clothing on server side.<br />

***
Special abilities:<br />
* You can configure TimeOut after which started game have to be self-eliminated. Settings option:<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `Server.TimeOut=value`<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; _where \<value\> is a digit in miliseconds (1000 miliseconds = 1 second)_<br />
* You can create a Black-IP-List containing a list of IP addresses which are forbidden to join server. Settings option:<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `Server.Ban: IP1,IP2,IP3,...,IPn`<br />

***
You can add a MOTD on your server by creating file `motd_<modname>.txt` (where _\<modname\>_ is ra, cnc or d2k) in OpenRA Support Directory, which is `/home/<user>/.openra/` in Linux.

***
Example Scripts:<br />

Here is an example init.d script that uses daemon to run an OpenRA Server (from a shell script within the OpenRA directory) as the user openra.

```
#!/bin/sh
### BEGIN INIT INFO
# Provides:          openra_ded
# Required-Start:    $remote_fs
# Required-Stop:     $remote_fs
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: Initscript for an OpenRA server
# Description:       Starts a dedicated OpenRA server and allows
# it to be started/stopped/restarted with init.d
### END INIT INFO

# Author: Dan9550

# Do NOT "set -e"

# PATH should only include /usr/* if it runs after the mountnfs.sh script
PATH=/sbin:/usr/sbin:/bin:/usr/bin
DESC="OpenRA dedicated server"
NAME="openra_ded"

# The executable to use:
DAEMON=/usr/share/openra/start.sh

SCRIPTNAME=/etc/init.d/$NAME

#The game will be executed as this user. NEVER execute as root
USERNAME=openra

#USERNAME must have write access to the HOMEDIR
HOMEDIR=/home/$USERNAME

[ -r /etc/default/$NAME ] && . /etc/default/$NAME

. /lib/init/vars.sh

. /lib/lsb/init-functions

do_start()
{
        daemon --name="$NAME" --user=$USERNAME --running && return 1
        daemon --name="$NAME" --respawn --user=$USERNAME --output=/home/openra/openra_ded.out --env=HOME=$HOMEDIR  $DAEMON > /dev/null
}

do_stop()
{
        daemon --name=$NAME --user=$USERNAME --running ] || return 1
        daemon --name=$NAME --user=$USERNAME --stop

}

do_reload() {
        return 0
}

case "$1" in
  start)
        [ "$VERBOSE" != no ] && log_daemon_msg "Starting $DESC" "$NAME"
        do_start
        case "$?" in
                0|1) [ "$VERBOSE" != no ] && log_end_msg 0 ;;
                2) [ "$VERBOSE" != no ] && log_end_msg 1 ;;
        esac
        ;;
  stop)
        [ "$VERBOSE" != no ] && log_daemon_msg "Stopping $DESC" "$NAME"
        do_stop
        case "$?" in
                0|1) [ "$VERBOSE" != no ] && log_end_msg 0 ;;
                2) [ "$VERBOSE" != no ] && log_end_msg 1 ;;
        esac
        ;;
  restart|force-reload)
        log_daemon_msg "Restarting $DESC" "$NAME"
        do_stop
        case "$?" in
          0|1)
                do_start
                case "$?" in
                        0) log_end_msg 0 ;;
                        1) log_end_msg 1 ;; # Old process is still running
                        *) log_end_msg 1 ;; # Failed to start
                esac
                ;;
          *)
                log_end_msg 1
                ;;
        esac
        ;;
  *)
        echo "Usage: $SCRIPTNAME {start|stop|restart|force-reload}" >&2
        exit 3
        ;;
esac
```

Below is an example script for automation of OpenRA updates, it is designed to be run daily and could be much more sophisticated. If your server is not running on a Debian based system it should be modified accordingly.

```
#! /bin/bash
# Magical OpenRA Server (bleed) update script
#
# By Dan9550

# At this point i should stop the current server
/etc/init.d/openra stop

# Gets date, formatted for the download link of course
TODAY=$(date +"%Y%m%d")

# Attempts to download new build
wget http://openra.res0l.net/download/linux/deb/playtest/$TODAY -O /tmp/oraupdate.deb

# Installs new build
dpkg -i /tmp/oraupdate.deb

# Removes the package
rm /tmp/oraupdate.deb

# Server restart
/etc/init.d/openra start
```