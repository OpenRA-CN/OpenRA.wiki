***
Original developer [keks-n](https://github.com/kekekeks)<br />
Current developer [ihptru](https://github.com/ihptru)

<pre>State: in-developing, raw</pre>
***
Requirements: Linux
***
INFO: A new version of dedicated server follows each release version of OpenRA. Patching/testing takes several days after a new release. [note: a new repository is created for a new version]<br />
***
To run:<br />
1. Fetch latest sources; ex: https://github.com/ihptru/OpenRA-Dedicated-20120504<br />
2. Compile (make all)<br />
3. Edit port/name/etc in start script (`start` in project root)<br />
4. Run. (./start)<br />

***
Special notes:<br />
1. Using Null Renderer, Null SoundEngine<br />
2. Ignores DEV versions to join<br />
3. A first client is admin; if admin leaves, last connected client becomes a new admin<br />
4. Cheats/kick/bots/force-start/spot-clothing is not allowed. (Admin can only change a map)<br />
5. A new instance is spawned once previous game is finished. If game is started with 1 client, a new instance is spawned immediately (we can destroy OpenRA process - it will not affect client's game)<br />
6. Ban: a new `Server` setting (for settings.yaml). If IP matches, connection for client will be refused. Ex: Ban: IP1,IP2,IP3,...,IPn<br />
7. If started game is running for too long, the process will be destroyed on timeout (Timeout is not configurable yet and is equal to 5 hours)<br />