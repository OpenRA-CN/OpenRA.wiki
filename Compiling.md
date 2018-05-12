If you just want to run a pre-built version of the code, see [[Installation]].

In case you just want to run the developer version (but not do code changes), jump ahead to [this section](#test-your-changes).

<h3>Setting up a Development Environment </h3>

You will need a system that satisfies the hardware [[requirements]] for running OpenRA.


##  Git Commands

Setting up:
```shell
	git config --global user.name $YOU
	git config --global user.email you@example.com
```

Fork the repo on GitHub then clone it locally and set up your pushurl.
```shell
	git clone git://github.com/$YOU/OpenRA.git
	cd OpenRA
	git config remote.origin.pushurl git@github.com:$YOU/OpenRA.git
```

Now add upstream so you can track it:
```shell
	git remote add upstream -f git://github.com/OpenRA/OpenRA.git
```

Do the same for any other repos you want to track.

Now sync with upstream:
```shell
	git fetch --all
	git checkout upstream/bleed
```

To work on something:
```shell
	git checkout -b myfeature
	... hack, add, commit ...
```

Before publishing your changes it's a good idea to `rebase` them up to the latest upstream version:
```shell
	git fetch --all
	git rebase upstream/bleed
```

Now test that it still works. If so publish your changes:
```shell
	git push origin myfeature
```

## Test your changes

*Tip:* It is suggested to run in windowed mode, because the debugging experience is much nicer.

### Windows

Before compiling, run **make.cmd** in the main OpenRA directory, and then type `dependencies` at the prompt.  This will copy the windows-specific dlls from the thirdparty directory into the game root.  Do note that our make script requires a PowerShell version greater than 2.0.  Users on Windows 7 might be required to install the Windows Management Framework 4.0 to update PowerShell.

Using Visual Studio:

* Open **OpenRA.sln** with Visual Studio 2013/2012 (Community/Express). Then Build → Build Solution (F6).
* Right click on the OpenRA project (Solution 'OpenRA') in Solution Explorer → Properties. Change Single startup project into "OpenRA.Game".
* Start the game by going to Debug → Start Without Debugging / Start Debugging. (F5)
* To start a specific default mod in the Windows version, you have to right click on the OpenRA project (Solution 'OpenRA') in Solution Explorer → Properties again, open the configuration manager by clicking the button in the top right, select the dropdown ("Release") in the top left and click <New...>. Add a name for your configuration, select to copy the settings from debug and make sure to check create a new configuration. After that, open in the main menu bar Debugging → "Properties of OpenRA.Game", select the configuration you created and set Game.Mod=ra to the default mod you want to start, for example Game.Mod=td or Game.Mod=ts. Save the file, close it and start the mod by going to Debug.

Using the PowerShell script (**make.cmd**):
* Run **make.cmd** and choose the `all` option.
* Run `launch-game.cmd`

If you want to actually play with this self-compiled version, run **make.cmd** with the `version` option.  If you have downloaded the source tarball/.zip instead of using git, add the appropriate version string like this: `make.cmd version release-yyyymmdd`.

### Linux/Mac
OpenRA uses several external libraries to provide low-level functionality.  Most systems will already include these, but if OpenRA fails to compile or run then you should make sure that these are available:

* [Mono framework](http://www.mono-project.com/download/) (macOS: **Do not** install `mono` via `brew`. This installs libraries to the wrong location for OpenRA)
* [SDL 2](http://www.libsdl.org/download-2.0.php) (Linux only: OpenRA includes a custom macOS dylib)
* [Lua 5.1](http://www.lua.org/) (Linux only: OpenRA includes a custom macOS dylib)
* FreeType
* OpenAL
* curl
* unzip
* xdg-utils (Linux only)

Check INSTALL.md for the exact package names on a variety of distros.

From a terminal in the OpenRA source directory:
* `make dependencies` will download and copy necessary thirdparty DLLs to the working directory and configure the paths to the system Lua library.
* Build the source:
`make all`
* Run the game with:
`launch-game.sh` or `mono --debug OpenRA.Game.exe`

* If you want to actually play with this self-compiled version, run `make version`. If you have downloaded the source tarball/.zip instead of using git, add the appropriate version string like this: `make version VERSION=release-yyyymmdd`.

*Note:* You can also change [settings](Settings) via command-line parameters like `Game.Mod=ra`.

#### troubleshooting

* __No package for NuGet__: The "NuGet" program is a relatively recent addition to the Linux world, so some older distributions may lack a package for it. In particular, the 14.04 LTS release of Ubuntu does not include it (as of February 2016). To compile OpenRA on those "older" releases, you have to use the mono packages from Xamarin's mono repository instead of the ones provided by your distro. Use the steps below as a guide. Note that if you follow them to the letter, all mono-related packages will be removed from your system without further confirmation. You have been warned!

```shell
dpkg -l mono* libmono* | awk '/^ii/{ print $2 }' | sudo xargs apt-get purge -y cli-common libgdiplus
sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 3FA7E0328081BFF6A14DA29AA6A19B38D3D831EF
echo "deb http://download.mono-project.com/repo/debian wheezy main" | sudo tee /etc/apt/sources.list.d/mono-xamarin.list
sudo apt-get update
sudo apt-get install mono-complete nuget
mozroots --import --sync
```