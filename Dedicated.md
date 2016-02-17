OpenRA has a fake dedicated server mode which
* uses a null (empty) graphics renderer and a null (silent) sound engine.
* ignores development versions to join.
* sets the first client that joins as admin; if the admin leaves, admin rights are assigned to a client who joined the server earlier then any other client.
* spawns a new instance  once previous game is finished (counting that you are using `Server.DedicatedLoop=True`).

### Setup
On Unix (Linux and Mac) take the [launch-dedicated.sh](https://github.com/OpenRA/OpenRA/blob/bleed/launch-dedicated.sh) shell script and on Windows take the [launch-dedicated.cmd](https://github.com/OpenRA/OpenRA/blob/bleed/launch-dedicated.cmd) batch script as an example and adapt it to your needs. It enables the dedicated server mode by changing settings via command-line parameters. On Linux you can click run [launch-game.sh](https://github.com/OpenRA/OpenRA/blob/bleed/launch-game.sh) to quickly set it back to behave like a normal client with sound and graphical output. Please note that launch-dedicated.sh must be run from the same directory as OpenRA.Game.exe.

You can also run OpenRA as a [docker container](http://www.docker.com/) using the [OpenRA docker files](https://github.com/rmoriz/openra-dockerfile) provided by the community.

You can also run OpenRA on a [RaspberryPi](https://github.com/OpenRA/OpenRA/wiki/OpenRA-on-RaspberryPi).

If you want to setup multiple auto-updating release, playtest or bleed game servers which run in separate screen sessions, have a look at [ihptru's script](https://github.com/ihptru/OpenRA-Servers-AutoUpdating).

### Options

You can
* configure a timeout after which started game have to be self-eliminated. by stating `Server.TimeOut=value`
where `value` is a digit in milliseconds (1000 milliseconds = 1 second)
* create a blacklist containing IP addresses which are forbidden to join server by using `Server.Ban=IP1,IP2,IP3,...,IPn`
* use `Server.LockBots=True` to forbid bots on your server.
* specify a password for your server with `Server.Password=PASSWORD`

### Message of the Day
You can add a MotD on your server.
Create the file `motd.txt` in the OpenRA Support Directory:
* Windows: `My Documents\OpenRA\motd.txt`
* Mac OSX: `~/Library/Application Support/OpenRA/motd.txt`
* Linux: `~/.openra/motd.txt`

### Synchronizing maps
To synchronize maps from [http://resource.openra.net](http://resource.openra.net) use [this guide](https://github.com/OpenRA/OpenRA-Resources/wiki/Sync-maps-over-RSYNC-(for-dedicated-servers)).

### Problems
Search for dedicated server related [bug reports](https://github.com/OpenRA/OpenRA/labels/Dedicated)