A guide for how to contribute to OpenRA if you aren't familiar with Git, GitHub, source control, or open source projects.

## **What you need**
- A GitHub account (this website!)
- Git
 - Windows: [GitHub for Windows](https://windows.github.com/) or [Git Extensions](https://code.google.com/p/gitextensions/) or [msysgit](http://msysgit.github.io/), SourceTree, etc.
 - Mac: ?
 - Linux: ?
- C# IDE
 - Windows: Visual Studio 2012/2013
 - Mac: ?
 - Linux: ?

## **GitHub account setup**
**TIP: If you are interested in purely compiling the code, and not contributing, feel free to skip to the Cloning step, replacing `$YOU` with `OpenRA`, then skip to the Compiling section**.

### **Forking**
The first step for new contributors is to *fork* the OpenRA repository. Forking creates a copy of the repository that belongs to your GitHub account. As an example, [this](https://github.com/pchote/OpenRA) is one of the developer's forks; they are free to make any changes to their repository, having no effect on the OpenRA repository. At a later point they may ask to create a pull request to merge their changes to the OpenRA repository. This does not put any code on your machine, so the next step is to start using git.

To fork, open the [OpenRA repo page](https://github.com/OpenRA/OpenRA) and press the *fork* button on the top right of the screen. 
TODO: Fork button picture

## **Git setup**
Git is a source control tool used by many projects (including OpenRA), while GitHub is a web interface for a Git repository. Git will allow you to manage your copy of the OpenRA source code. This guide uses the Git command-line, for beginners it can be difficult, but these commands are consistent among all Git clients. In the guide whenever you see `$YOU`, this means your GitHub username.

### **Configuration**
For GitHub to know who you are when using Git, type these two commands:
```bash
git config --global user.name $YOU
git config --global user.email you@example.com
```

### **Cloning**
To get the source code on your machine and change to that directory, type these two commands: 

```bash
git clone http://github.com/$YOU/OpenRA.git
cd OpenRA
```

> TIP: On Windows, this code lives in `C:\Users\$YOU\OpenRA\`

### **Remotes** 
Add a remote for the main OpenRA repository, named `upstream`. Type this command:
```bash
git remote add upstream http://github.com/OpenRA/OpenRA.git
```
Another remote named `origin` was added when you performed the clone, which points to your own repository.

> TIP: Git can interact with other GitHub repositories by providing either a path to the repository, or the remote name. The `upstream` remote that was just set up points to the `http://github.com/OpenRA/OpenRA.git` path. Both could be used interchangeably. You can also add remotes for other developers' repositories as well if desired. To see a list of configured remotes type `git remote -v`.

### **Fetching** 
Ensure your copy of Git is up to date with all the various commits / branches / tags that exist in the OpenRA repository on GitHub by entering this command:
```
git fetch --all
```

> TIP: At this point in time your code is probably up to date regardless. For future fetches, you should only need to use `git fetch upstream`.

### **Status check**
To make sure everything is good, type this command:
```
git status
```
You should see `On branch master` and `Your branch is up-to-date with origin/master`. 
> TIP: Your `master` branch will be identical to the OpenRA repository's `bleed` branch.

## **OpenRA Code Repository**
The OpenRA repository has three branches:
- Master (contains code and tags for releases).
- Next (contains code and tags for playtests).
- Bleed (contains code at the latest state).

When contributing to OpenRA, you should work against `bleed` as it's the most recent copy of code.

## **Compiling**
Please see the [Compiling -> Test your changes](https://github.com/OpenRA/OpenRA/wiki/Compiling#test-your-changes) wiki page for how to build.

## **Creating a patch**
Assuming the copy of `bleed` to work on is up to date...

## **Pushing to GitHub**
TODO

## **Creating a Pull Request**
TODO