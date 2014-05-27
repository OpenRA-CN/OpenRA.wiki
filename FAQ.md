**Frequently Asked Questions**

# My game just crashed!
We're sorry to hear that. Please have a look at the crash logs to collect the basic information we need to help you. Depending on your operating system, this will be in a different location:

* Windows: `%USERPROFILE%\Documents\OpenRA\Logs\` or `OpenRA\Support\Logs\` (portable installation)
* Mac OSX: `~/Library/Application Support/OpenRA/Logs/`
* Linux: `~/.openra/Logs/`

If you did a *portable installation* into a location *without write access* like `%ProgramFiles\OpenRA` on modern Windows systems, you will get empty logs and be unable to install the game content. In that case remove the `.\Support\` sub-folder and restart the game. *It is not suggested to run OpenRA with administrator rights.*

Before you post this information on the forum or IRC, please **read the first line of the `exception.log`** and **check the common issues below**. If you have a problem that is not mentioned here, please let us know on http://bugs.open-ra.org.

If the exception mentions a **out of sync**, please also post `syncreport.log`, which you will find in the same directory, and get everyone else who was playing the game to post it, too. The sync log is only useful if we have multiple players submit their log. You can use http://www.diffchecker.com/ to find and post the trait that caused the desync exception.

## "No Valid Techniques" or "Unsupported GPU"
This error occurs if the game cannot start OpenGL.
This could occur for a number of reasons, depending on your operating system and graphics card

* Update your graphics card driver to a recent version. In particular, the Intel drivers that are bundled with Windows ("Vendor: Microsoft Corporation") do not include *any* OpenGL support. See your graphics card manufacturer website to download the latest drivers.
* You have an old graphics card that doesn't support OpenRA. Although OpenRA may look like an old game, we make use of modern hardware capabilities. We require Shader Model 2.0, which means that nothing before about 2004, and some more recent cards will not work.
* Install the  [Cg Toolkit](https://developer.nvidia.com/cg-toolkit) (DLL needs to be in the OpenRA folder). Start OpenRA.Game.exe with the command line parameter `Graphics.Renderer=Cg` or change your [[Settings]] to use which might lower the required OpenGL API version a bit.

If you are sure that none of the above issues apply, create a forum thread or see us on IRC.

## Unable to find an entry point named 'glGenBuffers' in DLL 'opengl32.dll'.
This error occurs can occur if you have outdated graphics drivers under Windows. See the point above on updating them.

## Unable to load DLL - System.DllNotFoundException
Download the [external dependencies](Requirements) and extract them into the main OpenRA folder.

# Nobody can join my online game!
For others to join your game, you must forward a port in your router for them to connect to. By default, OpenRA uses TCP port 1234. You can test this on sites like http://canyouseeme.org/ yourself.

This can be be configured in the _Create Server_ dialog. If you have a router that supports Universal Plug and Play, go to _Settings_ - _Advanced_ and tick the **Enable Network Discovery (UPnP)**  checkbox. Restart the game and tick the **Automatic port forwarding** checkbox in the _Create Server_ dialog.

Please keep in mind that you also need to allow connections in your software firewall.

# I can't see any available servers!
The OpenRA Master Server might be down. Check the [http://master.open-ra.org uptime monitoring](http://stats.pingdom.com/zaegmvlagqpe/788265).

# Can the server and clients be running different versions?
No. While there are currently no checks in place for this exception comparing version strings, it is advised that you only run identical versions of the game when playing multi-player games. While the network protocol may not change, differences in unit behavior between versions can cause desynchronization between clients.

# Old replays crash the game!
That is intentional. The replay is a raw order stream to debug the engine. Every change makes it incompatible so you can't watch replays from older versions.

# My FPS is way too low!
OpenRA is a work in progress, and we are doing our best to improve performance.

Some hints on what you can do:
* On Linux spawn a separate XServer to launch OpenRA in.
* If you are running KDE press **SHIFT+ALT+F12** to temporarily turn composition effects.
* Upgrade to [Mono 3.0](http://www.mono-project.com/Release_Notes_Mono_3.0) on Linux/Mac and start with `mono-sgen OpenRA.Game.exe` or `mono --gc=sgen OpenRA.Game.exe` to use the new and improved garbage collector.

Still not getting better? To help us fix this, we will need some information from you.

* Enable the performance graph (from the Main Menu → Settings → Debug → Show Performance Information) and note your average Tick and Render times in a game.
* Your `perf.log` from the logs directory above.
* Your computer specs (CPU and Graphics card are most important).

Please make a forum post or a bug report with the above information.

# Where do bugs go?
Please report yours to http://bugs.open-ra.org with the following crucial details:

* What you were doing when something broke
* What you expected to happen
* What actually happened
* If it's a crash, the contents of `exception.log`.

# When will you release the next version?
See [[Branches and Releases]] for more information about the release process. Also check the bug tracker for [milestones](https://github.com/OpenRA/OpenRA/issues/milestones) that block the next release.

# How can I help?
Get involved. There are a few ways you can do this.

* [Fork](https://github.com/OpenRA/OpenRA/fork_select) the repository and start hacking. Fix that issue that's been annoying you. Have a look at [Compiling](https://github.com/OpenRA/OpenRA/wiki/Compiling) to get started.
* Add feature requests to our bug-tracker and place [bounties](https://www.bountysource.com/trackers/36085-openra) on them if you want someone else to work on it.
* Join the community: The [forums](http://www.sleipnirstuff.com/forum/viewforum.php?f=80) as well as [IRC chat](irc://chat.freenode.net/openra) are a great place for future mod discussions and game-play ideas.

# Do I need the original RA/C&C game installed?
No. OpenRA is completely standalone. When you run the game for the first time it will download a minimal copy of the game files that it needs to run or extract the game-files from the CD.

## Is that legal?
OpenRA is a clean-room implementation of the original Westwood engine based on [reverse engineering](Reverse Engineering) the game-files without any disassembling, DLL injections or binary patches of the original executables. This is a completely Free/Libre and Open Source real-time strategy engine whose default mods depend on the original game files.

Since Electronic Arts have released both C&C and RA as Freeware we mirror stripped down version separately therefore saving EA bandwidth by hosting only the ~15MB of files that we need to run the game, instead of making everyone download the 700MB game ISO CD image. Those game assets are not covered by OpenRA's GNU General Public License. We assume the files are available for individual use and may not be put for commercial gain.

# This is not true to the original!
You are right. This is in fact intended. OpenRA is not a clone. We introduced many features found in today's RTS games. The changes include:

* Careful rebalance of the factions and units
* Powerful and [https://github.com/OpenRA/OpenRA/wiki/Traits](modular MiniYAML game logic parser) instead of simple INI rules
* New units: such as sniper or flak truck
* Right-click orders to avoid miss-clicks
* Fog of War hides enemy units
* Spectator mode and replays for e-Sport events
* Support for mods and mini-games
* Tabbed build palette which allows queuing
* Bounties for kills and unit ranks
* New effects: e.g. tank husks and aircraft trails
* Lua scripting instead of hard-coded mission triggers
* A non-cheating AI that is still challenging
* Integration of a modern [content delivery platform for custom maps](http://resource.openra.net/).

If you want the true legacy experience, visit our friends at [Play Red Alert 1 Online](http://redalert1.com/) and [Command & Conquer Gold: Project 1.06](http://nyerguds.arsaneus-design.com/cnc95upd/cc95p106/). They use the Open Source [CnCNet - Command & Conquer Online Service](http://cncnet.org/) for matches and chatting via the internet.

There is also [D2k+](http://d2kplus.com/), a website dedicated to Dune 2000 modding and reverse engineering. Without their help the d2k mod in OpenRA would not be possible. They also offer patches and tutorials on how to play the original on modern computers.