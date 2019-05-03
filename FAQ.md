# Frequently Asked Questions

## My game just crashed!
We're sorry to hear that. Please have a look at the crash logs to collect the basic information we need to help you. Depending on your operating system, this will be in a different location:

* Windows: `%USERPROFILE%\Documents\OpenRA\Logs\` or `OpenRA\Support\Logs\` (portable installation)
* Mac OSX: `~/Library/Application Support/OpenRA/Logs/`
* Linux: `~/.openra/Logs/`


Before you post this information on the forum or IRC, please **read the first line of the `exception.log`** and **check the common issues below**. If you have a problem that is not mentioned here, please let us know at [bugs.openra.net](http://bugs.openra.net).

If the exception mentions an **out of sync** error, please also post `syncreport.log`, which you will find in the same directory and get everyone else who was playing the game to post it, too. The sync log is only useful if we have multiple players submit their log. You can use, for example, [diffchecker.com](http://www.diffchecker.com/) to find and post the trait that caused the desync exception.

## How can I connect OpenRA to my forum account?

You can find an in-depth tutorial [on our forum](https://forum.openra.net/viewtopic.php?f=82&t=20637). If you still need help, feel free to contact us on IRC or open a thread on the forum.

## "Failed to query server list."

Three known possibilities:

Mono versions older than 3.12 on Linux do not support the https protocol.  You can add the [official upstream Mono package repository](http://www.mono-project.com/download/stable/#download-lin) to upgrade to a modern version of Mono.  

If you are running Fedora or a self-compiled version of Mono then you will need to manually configure the certificates used for https.  See [this link](http://www.mono-project.com/docs/about-mono/releases/3.12.0/#cert-sync) for more information.

Otherwise, the OpenRA Master Server might be down. Check the [master.openra.net uptime monitoring](http://stats.pingdom.com/syygqlg6525r/1950600). You can report problems at [its bug tracker](https://github.com/OpenRA/OpenRAMasterServer/issues).

## Pinwheel of death when starting on OS X for the first time

This is caused by mono insisting on reindexing all the fonts on your system. Let it run for as long as it needs **(it usually takes between 1 and 5 minutes)**, and OpenRA will then start. Just give it a bit of time.

## No suitable renderers were found.
## No Valid Techniques.
## Unsupported GPU.
## Unable to find an entry point named 'glGenBuffers' in DLL 'opengl32.dll'.
These errors occur if the game cannot start OpenGL.
This could occur for a number of reasons, depending on your operating system and graphics card

* Update your graphics card driver to a recent version. In particular, the Intel drivers that are bundled with Windows ("Vendor: Microsoft Corporation") do not include *any* OpenGL support. See your graphics card manufacturer website to download the latest drivers.
* You have an old graphics card that doesn't support OpenGL 2.0 via its drivers and chipset. Although OpenRA may look like an old game, we make use of modern hardware capabilities. Have a look at the [minimum hardware requirements](https://github.com/OpenRA/OpenRA/wiki/Requirements#hardware) page.

If you are sure that none of the above issues apply, create a forum thread or see us on the IRC.

## Unable to load DLL - System.DllNotFoundException
Download the [external dependencies](Requirements) and extract them into the main OpenRA folder.

## DllNotFoundException: Unable to load DLL 'freetype6.dll'
You need to have the [Visual C++ 2010 redistributable](http://www.microsoft.com/en-us/download/details.aspx?id=5555) installed.

## Unable to find a version of the runtime to run this application.
## Fatal error: OpenRA.exe is not a valid Win32 application.

You will need to install the .NET Framework on Windows. See our [Windows XP guide](https://github.com/OpenRA/OpenRA/wiki/Windows-XP) if you are still running it.

## Nobody can join my online game!
For others to join your game, you must forward a port in your router for them to connect to. By default, OpenRA uses TCP port 1234. You can test this on sites like [canyouseeme.org](http://canyouseeme.org/) yourself.

This can be be configured in the _Create Server_ dialog. If you have a router that supports Universal Plug and Play, go to _Settings_ - _Advanced_ and tick the **Enable Network Discovery (UPnP)**  checkbox. Restart the game and tick the **Automatic port forwarding** checkbox in the _Create Server_ dialog.

Please keep in mind that you also need to allow connections in your software firewall.

## Can the server and clients be running different versions?
No. While there are currently no checks in place for this except comparing version strings, it is advised that you only run identical versions of the game when playing multi-player games. While the network protocol may not change, differences in unit behavior between versions can cause desynchronization between clients.

## Where do bugs go?
Please report yours to [issue tracker](https://github.com/OpenRA/OpenRA/issues) with the following crucial details:

* What you were doing when something broke?
* What you expected to happen?
* What actually happened?
* If it's a crash, the contents of `exception.log`.

## My Logs files and Replays are suddenly missing!
Recently, updates to cleaning tools, such as "CCleaner", have additions 
which can cleanup your OpenRA Support folders. **They may delete your replays and log files!** 
If you have one of these tools, look for "OpenRA*" in your cleaning tool's settings and uncheck it!

In CCleaner you can find it under:
- Cleaner -> Applications -> Games -> OpenRA*

## When will you release the next version?
See [[Branches and Releases]] for more information about the release process. Also, check the bug tracker for [milestones](https://github.com/OpenRA/OpenRA/milestones) that block the next release.

## How can I help?
Get involved! There are a few ways you can do this.

* [Fork](https://github.com/OpenRA/OpenRA/fork_select) the repository and start hacking. Fix that issue that's been annoying you. Have a look at [Compiling](https://github.com/OpenRA/OpenRA/wiki/Compiling) to get started.
* Add feature requests to our bug-tracker and place [bounties](https://www.bountysource.com/trackers/36085-openra) on them if you want someone else to work on it.
* Join the community: The [forums](https://forum.openra.net) as well as [IRC chat](irc://chat.freenode.net/openra) are a great place for future mod discussions and game-play ideas.

## Do I need the original RA/C&C game installed?
No. OpenRA is completely standalone. When you run the game for the first time, it will download a copy of the game's files that it needs to run, or it will extract the game's files from the CD.

## Is that legal?
OpenRA is a clean-room implementation of the original Westwood engine based on [reverse engineering](https://en.wikipedia.org/wiki/Reverse_engineering) the game-files without any disassembling, DLL injections or binary patches of the original executables. This is a completely Free/Libre and Open Source real-time strategy engine whose default mods depend on the original game files.

Since Electronic Arts have released both C&C and RA as freeware, we mirror stripped-down versions of the game's assets separately. This saves EA bandwidth by mitigating hosting to our sponsor's servers and further reduces the bandwidth required by packaging only the ~15MB of files that we need to run the game, instead of making everyone download the 700MB game ISO CD image. These game assets are not covered by OpenRA's GNU General Public License. We assume the files are available for individual use and may not be put for commercial gain.

## This is not true to the original!
You are right. This is, in fact, intended. OpenRA is not a clone. We have introduced many features found in modern RTS games. These changes include:

* Careful rebalance of the factions and units
* [Modular MiniYAML game logic parser](https://github.com/OpenRA/OpenRA/wiki/Traits) instead of simple INI rules
* Modern right-click mouse controls, with classic mouse as an option
* Fog of War hides enemy units
* Spectator mode and replays for e-Sport events
* Support for mods and mini-games
* Tabbed build palette which allows queuing
* New effects: e.g. tank husks and aircraft trails
* [Lua scripting](https://github.com/OpenRA/OpenRA/wiki/Lua-API) instead of hard-coded mission triggers
* A non-cheating AI that is still challenging
* Integration of a [content delivery platform for custom maps](http://resource.openra.net/).

If you want the true legacy experience, visit our friends at [Play Red Alert 1 Online](http://redalert1.com/) and [Command & Conquer Gold: Project 1.06](http://nyerguds.arsaneus-design.com/cnc95upd/cc95p106/). They use the Open Source [CnCNet - Command & Conquer Online Service](http://cncnet.org/) for matches and chatting via the internet.

There is also [D2k+](http://d2kplus.com/), a website dedicated to Dune 2000 modding and reverse engineering. Without their help the d2k mod in OpenRA would not be possible. They also offer patches and tutorials on how to play the original on modern computers.

## Some hotkeys do not work under Linux!

OpenRA uses among others the <kbd>ALT</kbd> key for some hotkeys. This can conflict with system-defined key bindings for several window managers. You can either change the hotkey configuration in the game settings, or change your system settings:

- Gnome: You can use the GnomeTweakTool to modify the default window action key. Open the tool and go to "Windows -> Window Action Key" and set it to "Super" or disable it.
- Cinnamon: Go to "Windows -> Behavior -> Special key to move and resize windows". After setting that to "Disabled" the <kbd>ALT</kbd> key should work properly in OpenRA.
- KDE: Go to "System settings > Window behaviour > Window behaviour (again) > Window actions tab". Set the modifier key to meta to disable window dragging when holding down <kbd>ALT</kbd> while left-clicking.
- OpenBox: Users reported that this StackOverflow [answer](https://stackoverflow.com/a/29200453) has helped them.