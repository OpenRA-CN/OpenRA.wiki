We'll assume the upstream openra repository is aliased to `upstream`.

**Branching off a new stabilization branch while tagging a new playtest**

* `git fetch upstream`
* `git checkout -b prep-YYMM upstream/bleed`
* `git tag playtest-20yymmdd`
* `git push upstream playtest-20yymmdd HEAD`

**Tagging a new playtest during stabilization**

* `git fetch upstream`
* `git checkout -B prep-YYMM upstream/prep-YYMM`
* `git tag playtest-20yymmdd`
* `git push upstream playtest-20yymmdd`

**Tagging a release**

* `git fetch upstream`
* `git checkout -B prep-YYMM upstream/prep-YYMM`
* `git tag release-20yymmdd`
* `git push upstream release-20yymmdd`
* `git push upstream +HEAD:master`

**Warning:** The current `make version` does not use the latest, but the first tag so we need an extra commit to separate last playtest and new release. Don't forget to update the branches. [Travis](https://travis-ci.org/OpenRA/OpenRA/) will automatically start building and deploying the packages at [GitHub releases](https://github.com/OpenRA/OpenRA/releases).

* Update the Linux repositories at https://build.opensuse.org/project/show/games:openra

### Announce
* [Update the website with the news](https://github.com/OpenRA/OpenRAWeb/pulls) including the current playtest/release tags and the in-game notifier.
* Link it on [Facebook](https://www.facebook.com/openra) which gets automatically aggregated at [Twitter](http://twitter.com/openra)
* Copy the announcement on [moddb](http://www.moddb.com/games/openra/) which also updates IndieDB, but not Desura.
* Post it on [reddit](http://www.reddit.com/r/openra/)
* Post it on [Google+](https://plus.google.com/b/100332364931123881367/+OpenRAnet/posts)

### Optional
* Send false positive reports of .exe files at https://www.microsoft.com/en-us/wdsi/filesubmission?persona=SoftwareDeveloper