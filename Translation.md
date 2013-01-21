After the discussion at http://www.sleipnirstuff.com/forum/viewtopic.php?f=82&t=15948 work has started on OpenRA i18n.

Translation is currently being worked on at https://github.com/Mailaender/OpenRA/tree/localisation Some coding needs to be done:
* Add a language selector to settings GUI
* Allow separation of widgets layout (in folder `chrome`) from text string. Otherwise this is hard to maintain as outdated translations will crash the game.
* Voice/Icon gamefile downloader GUI

Some strings are hard-coded and not exposed to YAML editing (yet):
* "Primary" (check if this is still an SHP)
* Tabs mouseover ("Buildings", "Defense", "Infrantry", ...)
* Text in *LoadScreen, *InstallLogic, ...
* Singleplayer objectives

Completed:
* [textless icons](http://www.sleipnirstuff.com/forum/viewtopic.php?f=83&t=15353) nearly finished
* be able to print RA style fonts with [FreeType](http://www.freetype.org/)
* easy translation of tooltips (in folder `rules`)
* "HOLD", "READY" are translatable via YAML
* "Requires:" and CustomPrerequisites are translatable via YAML
* Added a variable `Game.Language` which defaults to `en` (modify via command line or `settings.yaml`)
* Load particular `language.yaml` from `l10n` folder if `mod.yaml` has `Languages:` trait

# Red Alert

## Voices
Some Voice are currently extracted from [Arda 0.1](http://www.stuffhost.de/files/redalert/manual/ArdaManual.html). See [The Red Alert: Single Player Mission Creation Guide](http://web.textfiles.com/games/racg110.txt) for the list of speech fragments.
* English: 100% (OpenRA)
* German: 100% (Arda)
* French: 100% (Arda)
* Spanish: ?% should be complete for multiplayer, based on spanish TS, provided by [FunkyFr3sh](http://forums.cncnz.com/topic/17225-red-alert-1-spanish-translation-espanol-language-pack/)
* Russian: ?% fandub? by "Boris" via http://redalert95.tk/

## Tooltips
* English: 100% (OpenRA)
* French: 100% based on [OpenRA release 2012-03-15 translation by Psychoyuri](http://www.timeofwar.com/downloads.php?id=1156), completed by [rhk](https://github.com/romainhk)
* German: 100%
* Russian: 100% based on [translation by Riderr3, OpenRA version 20110906](http://riderr3.ucoz.ru/index/perevod/0-20), completed by [ihptru](https://github.com/ihptru)

## Menus
* English: 100% (OpenRA)
* French: 100% based on [OpenRA release 2012-03-15 translation by Psychoyuri](http://www.timeofwar.com/downloads.php?id=1156), completed by [rhk](https://github.com/romainhk)
* German: 100%
* Russian: 100% based on [translation by Riderr3, OpenRA version 20110906](http://riderr3.ucoz.ru/index/perevod/0-20), completed by [ihptru](https://github.com/ihptru)
* Polish: 90% (by Nerus)

# Command & Conquer
Nyerguds provides many language addons for his [Command & Conquer Gold: Project 1.06](http://nyerguds.arsaneus-design.com/cnc95upd/cc95p106/) that are contributed by various fans.
## Voices
* British English: ?% (Nyerguds)
* English: 100% (OpenRA)
* French: 100% (Nyerguds)
* German: 100% (Nyerguds)
* Japanese: 100% (Nyerguds)
* Spanish: 100% (Nyerguds)
* Brazilian/Portugese: ?% (Nyerguds)

## Tooltips
* English: 100% (OpenRA)
* Russian: 90% based on [translation by Riderr3, OpenRA version 20110906](http://riderr3.ucoz.ru/index/perevod/0-20)
* French: 100% by [rhk](https://github.com/romainhk)

## Menus
* English: 100% (OpenRA)
* Russian: outdated, broken, based on [translation by Riderr3, OpenRA version 20110906](http://riderr3.ucoz.ru/index/perevod/0-20)
* French: 100% by [rhk](https://github.com/romainhk)