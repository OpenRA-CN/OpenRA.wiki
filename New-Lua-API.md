# Lua API

This is an automatically generated preview of the up-coming new Lua API. Do not edit it by manually.

## Global Tables

<table><tr><th colspan="2" width="900">Actor</th></tr>
<tr><th width="500">Command</th><th>Description</th></tr>
<tr><td align="center" width="500">Actor Create(string type, bool addToWorld, LuaTable initTable)</td><td></td></tr>
<tr><td align="center" width="500">LuaTable ActorsWithTrait(string traitName)</td><td></td></tr>
</table>
<table><tr><th colspan="2" width="900">CPos</th></tr>
<tr><th width="500">Command</th><th>Description</th></tr>
<tr><td align="center" width="500">CPos New(int x, int y)</td><td></td></tr>
<tr><td align="center" width="500">CPos Zero { get; }</td><td></td></tr>
</table>
<table><tr><th colspan="2" width="900">CVec</th></tr>
<tr><th width="500">Command</th><th>Description</th></tr>
<tr><td align="center" width="500">CVec New(int x, int y)</td><td></td></tr>
<tr><td align="center" width="500">CVec Zero { get; }</td><td></td></tr>
</table>
<table><tr><th colspan="2" width="900">Player</th></tr>
<tr><th width="500">Command</th><th>Description</th></tr>
<tr><td align="center" width="500">Player GetPlayer(string name)</td><td></td></tr>
<tr><td align="center" width="500">LuaTable GetPlayers(LuaFunction filter)</td><td></td></tr>
</table>
<table><tr><th colspan="2" width="900">WPos</th></tr>
<tr><th width="500">Command</th><th>Description</th></tr>
<tr><td align="center" width="500">WPos New(int x, int y, int z)</td><td></td></tr>
<tr><td align="center" width="500">WPos Zero { get; }</td><td></td></tr>
</table>
<table><tr><th colspan="2" width="900">WVec</th></tr>
<tr><th width="500">Command</th><th>Description</th></tr>
<tr><td align="center" width="500">WVec New(int x, int y, int z)</td><td></td></tr>
<tr><td align="center" width="500">WVec Zero { get; }</td><td></td></tr>
</table>
<table><tr><th colspan="2" width="900">Map</th></tr>
<tr><th width="500">Command</th><th>Description</th></tr>
<tr><td align="center" width="500">LuaTable ActorsInCircle(WPos location, WRange radius, LuaFunction filter)</td><td></td></tr>
<tr><td align="center" width="500">LuaTable ExpandFootprint(LuaTable cells, bool allowDiagonal)</td><td></td></tr>
<tr><td align="center" width="500">CPos RandomCell()</td><td></td></tr>
<tr><td align="center" width="500">CPos RandomEdgeCell()</td><td></td></tr>
<tr><td align="center" width="500">bool IsSinglePlayer(string name)</td><td></td></tr>
<tr><td align="center" width="500">Actor NamedActor(string actorName)</td><td></td></tr>
<tr><td align="center" width="500">bool IsNamedActor(Actor actor)</td><td></td></tr>
<tr><td align="center" width="500">void RunAfterDelay(int delay, LuaFunction function)</td><td></td></tr>
<tr><td align="center" width="500">string GetDifficulty()</td><td></td></tr>
<tr><td align="center" width="500">void SetWinState(Player player, string winState)</td><td></td></tr>
<tr><td align="center" width="500">int RandomInteger(int low, int high)</td><td></td></tr>
<tr><td align="center" width="500">LuaTable NamedActors { get; }</td><td></td></tr>
<tr><td align="center" width="500">WPos ViewportPosition { get; set; }</td><td></td></tr>
</table>
<table><tr><th colspan="2" width="900">SupportPower</th></tr>
<tr><th width="500">Command</th><th>Description</th></tr>
<tr><td align="center" width="500">void Chronoshift(LuaTable unitLocationPairs, Actor chronosphere, int duration, bool killCargo)</td><td></td></tr>
</table>
<table><tr><th colspan="2" width="900">Utils</th></tr>
<tr><th width="500">Command</th><th>Description</th></tr>
<tr><td align="center" width="500">void Do(LuaTable table, LuaFunction func)</td><td></td></tr>
<tr><td align="center" width="500">bool Any(LuaTable table, LuaFunction func)</td><td></td></tr>
<tr><td align="center" width="500">bool All(LuaTable table, LuaFunction func)</td><td></td></tr>
</table>
## Actor Commands

<table><tr><th colspan="2" width="600">bool BuildImmediately(string actorType)</th></tr>
<tr><td align="right" width="110"><b>Requires:</b></td><td>ProductionInfo</td></tr>
<tr><td align="right" width="110"><b>Description:</b></td><td>Build a unit immediately, ignoring the production queue. Returns false if the production was blocked</td></tr>
</table>
<table><tr><th colspan="2" width="600">void CallFunc(LuaFunction func)</th></tr>
<tr><td align="right" width="110"><b>Description:</b></td><td>Run an arbitrary lua function</td></tr>
</table>
<table><tr><th colspan="2" width="600">bool CanGiveOre(int amount)</th></tr>
<tr><td align="right" width="110"><b>Requires:</b></td><td>PlayerResourcesInfo</td></tr>
</table>
<table><tr><th colspan="2" width="600">int Cash { get; }</th></tr>
<tr><td align="right" width="110"><b>Requires:</b></td><td>PlayerResourcesInfo</td></tr>
</table>
<table><tr><th colspan="2" width="600">WPos CenterPosition { get; }</th></tr>
</table>
<table><tr><th colspan="2" width="600">int Facing { get; }</th></tr>
</table>
<table><tr><th colspan="2" width="600">void GiveCash(int num)</th></tr>
<tr><td align="right" width="110"><b>Requires:</b></td><td>PlayerResourcesInfo</td></tr>
</table>
<table><tr><th colspan="2" width="600">void GiveOre(int num)</th></tr>
<tr><td align="right" width="110"><b>Requires:</b></td><td>PlayerResourcesInfo</td></tr>
</table>
<table><tr><th colspan="2" width="600">int Health { get; set; }</th></tr>
<tr><td align="right" width="110"><b>Requires:</b></td><td>HealthInfo</td></tr>
<tr><td align="right" width="110"><b>Description:</b></td><td>Current health</td></tr>
</table>
<table><tr><th colspan="2" width="600">void Hunt()</th></tr>
<tr><td align="right" width="110"><b>Requires:</b></td><td>AttackBaseInfo, IMoveInfo</td></tr>
<tr><td align="right" width="110"><b>Description:</b></td><td>Seek out and attack nearby targets</td></tr>
</table>
<table><tr><th colspan="2" width="600">bool IsDead { get; }</th></tr>
<tr><td align="right" width="110"><b>Requires:</b></td><td>HealthInfo</td></tr>
<tr><td align="right" width="110"><b>Description:</b></td><td>Maximum health</td></tr>
</table>
<table><tr><th colspan="2" width="600">bool IsIdle { get; }</th></tr>
</table>
<table><tr><th colspan="2" width="600">bool IsInWorld { get; }</th></tr>
</table>
<table><tr><th colspan="2" width="600">void LoadPassenger(Actor self, Actor a)</th></tr>
<tr><td align="right" width="110"><b>Requires:</b></td><td>CargoInfo</td></tr>
</table>
<table><tr><th colspan="2" width="600">CPos Location { get; }</th></tr>
</table>
<table><tr><th colspan="2" width="600">int MaxHealth { get; }</th></tr>
<tr><td align="right" width="110"><b>Requires:</b></td><td>HealthInfo</td></tr>
<tr><td align="right" width="110"><b>Description:</b></td><td>Maximum health</td></tr>
</table>
<table><tr><th colspan="2" width="600">void Move(CPos cell)</th></tr>
<tr><td align="right" width="110"><b>Requires:</b></td><td>MobileInfo</td></tr>
<tr><td align="right" width="110"><b>Description:</b></td><td>Moves within the cell grid</td></tr>
</table>
<table><tr><th colspan="2" width="600">int Ore { get; }</th></tr>
<tr><td align="right" width="110"><b>Requires:</b></td><td>PlayerResourcesInfo</td></tr>
</table>
<table><tr><th colspan="2" width="600">Player Owner { get; }</th></tr>
</table>
<table><tr><th colspan="2" width="600">void ScriptedMove(CPos cell)</th></tr>
<tr><td align="right" width="110"><b>Requires:</b></td><td>MobileInfo</td></tr>
<tr><td align="right" width="110"><b>Description:</b></td><td>Moves within the cell grid, ignoring lane biases</td></tr>
</table>
<table><tr><th colspan="2" width="600">void Stop()</th></tr>
<tr><td align="right" width="110"><b>Description:</b></td><td>Attempt to cancel any active activities</td></tr>
</table>
<table><tr><th colspan="2" width="600">bool TakeCash(int num)</th></tr>
<tr><td align="right" width="110"><b>Requires:</b></td><td>PlayerResourcesInfo</td></tr>
</table>
<table><tr><th colspan="2" width="600">bool TakeOre(int num)</th></tr>
<tr><td align="right" width="110"><b>Requires:</b></td><td>PlayerResourcesInfo</td></tr>
</table>
<table><tr><th colspan="2" width="600">void Teleport(CPos cell)</th></tr>
<tr><td align="right" width="110"><b>Description:</b></td><td>Instantly moves the actor to the specified cell</td></tr>
</table>