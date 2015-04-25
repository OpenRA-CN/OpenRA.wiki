### HOWTO publish Playtest & Release (Windows) versions on Desura

Inspired by: [https://github.com/lindenlab/desura-app/wiki/Notes-For-Publishing-On-Desura](https://github.com/lindenlab/desura-app/wiki/Notes-For-Publishing-On-Desura)

Read it first!

***

**NOTES ABOUT DESURA**

* **Where are games installed?**

Games that you'll install with Desura will be located in your _~\Desura\Common\_ folder.
If you didn't change the default Desura installation folder, it should still be in _C:\Program Files (x86)\Desura\Common\_. 

If you own a SSD drive, it might be a good idea to install Desura elsewhere, otherwise it will store downloaded (and installed) games in the path mentionned above. Games can take a lot of space and with the Desura's automatic update system, game files might be updated several times: bad for your SSD's lifetime.

* **Now how to customize your Desura cache folder?**

It could be interesting to modify the location of your Desura cache folder if you own a SSD drive (same reason as described above) especially if you plan to upload new versions of your game(s) on Desura.
For some strange reason, when you create MCF file, Desura stores it in _C:\ProgramData\Desura\DesuraApp\cache\mcf\games_ (even if you installed Desura elsewhere). It seems it's still not currently possible to customize this path during the Desura installation.

Check this doc: [http://www.desura.com/groups/desura/apphelp](http://www.desura.com/groups/desura/apphelp)

or

Check this forum: [http://www.desura.com/forum/thread/you-can-move-your-desura-cache-folder](http://www.desura.com/forum/thread/you-can-move-your-desura-cache-folder) for a workaround.

***

**STEPS TO CREATE AND PUBLISH A MCF FILE**

* **A.** Install the latest Playtest somewhere in a new folder
* **B.** Launch your Desura client and browse to the OpenRA page
* **C.** Click on PUBLISH (it should be this page: [http://www.desura.com/games/publish/openra/execute](http://www.desura.com/games/publish/openra/execute) ). 

To do so, click on the link named "Upload", under RELEASES (top left) and then, you should see this page: 

![screenshot007](https://cloud.githubusercontent.com/assets/1732773/3526402/97319f5c-077b-11e4-8ccb-cceff57db657.png)

* **D.** Now to generate a valid MCF file, at the bottom right, click on _create_.

![screenshot003](https://cloud.githubusercontent.com/assets/1732773/3526648/c97a53b2-077d-11e4-85be-1e5cfae041c1.png)

* **E.** When it is finished, click on the CANCEL button (DON'T CLICK ON UPLOAD!!). For an update, it is normal that the file is about 2 MB, Desura only uploads differences.

![screenshot002](https://cloud.githubusercontent.com/assets/1732773/3526558/ef903ba8-077c-11e4-9a8c-4974bbdb1ef8.png) 

* **F.** Now back to the main page, click on **upload** to submit the MCF file.
Note that Desura will show the default path of the cache folder:

![screenshot023](https://cloud.githubusercontent.com/assets/1732773/3526730/7393f862-077e-11e4-8fa0-ea332debe440.png)

![screenshot004](https://cloud.githubusercontent.com/assets/1732773/3526591/56d56694-077d-11e4-8e50-c2a87b7ca549.png)

* **G.** Refresh the page and click "Submit for approval"

* **H.** On the new page, select **Playtest Windows** or **Release Windows Installer** (depending on what you want to upload, of course). 

![screenshot010](https://cloud.githubusercontent.com/assets/1732773/3526893/ded2b66c-077f-11e4-80a9-d4213cc6a58c.png)

* **I.** Dont' forget to type the version and paste the changelog:

![screenshot011](https://cloud.githubusercontent.com/assets/1732773/3526894/ded4db18-077f-11e4-8608-c654c70a4100.png)



