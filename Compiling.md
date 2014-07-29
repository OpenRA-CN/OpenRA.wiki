If you just want to run a pre-built version of the code, see [[Installation]].

<h3>Setting up a Development Environment </h3>

You will need a system that satisfies the hardware [[requirements]] for running OpenRA.


##  Git Commands

Setting up:
```bash
	git config --global user.name $YOU
	git config --global user.email you@example.com
```

Fork the repo on GitHub then clone it locally and set up your pushurl.
```bash
	git clone git://github.com/$YOU/OpenRA.git
	cd OpenRA
	git config remote.origin.pushurl git@github.com:$YOU/OpenRA.git
```

Now add upstream so you can track it:
```bash
	git remote add upstream -f git://github.com/OpenRA/OpenRA.git
```

Do the same for any other repos you want to track.

Now sync with upstream:
```bash
	git fetch --all
	git checkout upstream/bleed
```

To work on something:
```bash
	git checkout -b myfeature
	... hack, add, commit ...
```

Before publishing your changes it's a good idea to `rebase` them up to the latest upstream version:
```bash
	git fetch --all
	git rebase upstream/bleed
```

Now test that it still works. If so publish your changes:
```bash
	git push origin myfeature
```

## Test your changes

*Tip:* It is suggested to run in windowed mode, because the debugging experience is much nicer.

### Windows

Copy all native DLLs from [thirdparty\windows](https://github.com/OpenRA/OpenRA/tree/bleed/thirdparty/windows) and common language interface DLLs from [thirdparty](https://github.com/OpenRA/OpenRA/tree/bleed/thirdparty) into the root folder or type `make dependencies` in the command line (`cmd.exe` via Start → Run).

* Open **OpenRA.sln** with Visual Studio 2012 (Express). Then Build → Build Solution. (F7) Alternatively, run `make all` on the command line using the PowerShell script.
* Right click on OpenRA project in Solution Explorer → Properties. Change Single startup project into "OpenRA.Game".
* And finally you can Debug → Start Without Debugging /  Start Debugging. (F5)

### Linux/Mac
In order to build and package OpenRA you will need to install the following dependencies. Most Linux distributions will include packages for these - Mac users should install these manually.
* [Mono framework](http://www.go-mono.com/mono-downloads/download.html)
* [SDL 2](http://www.libsdl.org/download-2.0.php)
* [Lua 5.1](http://www.lua.org/)

The preferred method of compiling the code is using make. MonoDevelop / Xamarin Studio are useful IDEs, but the `xbuild` configuration leaves much to be desired.

From a terminal in the OpenRA source directory:
* `./configure` to configure the paths to the system lua library.
* Copy the thirdparty DLLs to the working directory:
`make dependencies`
* Build the source:
`make all`
* Run the game with:
`mono --debug OpenRA.Game.exe`

*Note:* You can also change [settings](Settings) via command-line parameters like `Game.Mod=ra`.