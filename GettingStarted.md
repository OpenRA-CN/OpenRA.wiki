If you just want to run a pre-built version of the code, see [[Installation]].

<h3>Setting up a Development Environment </h3>

You will need a system that satisfies the [[MinimumSystemRequirements]] for running OpenRA.


<h2> Git Commands </h2>

Setting up:

	git config --global user.name $YOU
	git config --global user.email you@example.com

Fork the repo on Github, and then clone it locally, and set up your pushurl:

	git clone git://github.com/$YOU/OpenRA.git
	git config remote.origin.pushurl git@github.com:$YOU/OpenRA.git

Now add upstream so you can track it:

	git remote add upstream -f git://github.com/OpenRA/OpenRA.git

Do the same for any other repos you want to track.

Now to sync up to upstream:

	git fetch --all
	git merge upstream/bleed

To work on something:

	git checkout -b myfeature
	... hack, add, commit ...

Before publishing your changes, it's a good idea to rebase them up to the latest upstream version:

	git fetch --all
	git rebase upstream/bleed

Now test that it still works, and then publish your changes:

	git push myfeature

## Test your changes / Start Debugging

Install OpenRA from http://open-ra.org/download/ or using your system package manager.

## Visual Studio 2010 (Express) / Windows Vista, Windows 7

Create symlinks for necessary libraries (you may need to start a command prompt as an administrator and change directory to your local git OpenRA repository)

	mklink SDL.dll "%ProgramFiles(x86)%\OpenRA\SDL.dll"
	mklink freetype6.dll "%ProgramFiles(x86)%\OpenRA\freetype6.dll"
	mklink zlib1.dll "%ProgramFiles(x86)%\OpenRA\zlib1.dll"
	mklink OpenAL32.dll "%ProgramFiles(x86)%\OpenRA\OpenAL32.dll"

Open OpenRA.sln with Visual Studio. Then Build → Build Solution and create symlink for the last library:

	mklink Mono.Nat.dll thirdparty\Mono.Nat.dll

Right click on OpenRA project in Solution Explorer → Properties of Visual Studio. Change Single startup project into "OpenRA.Game". And finally you can Debug → Start Without Debugging /  Start Debugging.

### Monodevelop / Linux

Compile and install everything in your local git repository path:

	make all

Choose in Monodevelop Run → Start Without Debugging /  Start Debugging.

You can also (optionally) setup correct game version before start:

	make version

But you should revert versions back before publish anything:

	git checkout -- mods/{ra,cnc,d2k}/mod.yaml
