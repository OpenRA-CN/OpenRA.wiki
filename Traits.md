This documentation is aimed at modders. It displays all traits with default values and developer commentary. Please do not edit it directly, but add new `[Desc("String")]` tags to the source code. This file has been automatically generated for version {DEV_VERSION} of OpenRA.
### DeadBuildingState
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">LingerTime</td><td width="128">20</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### TiberiumRefinery
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">DockOffset</td><td width="128">1,2</td><td width="128">2D Integer</td><td width="512"></td></tr>
<tr><td width="256">ShowTicks</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">TickLifetime</td><td width="128">30</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">TickVelocity</td><td width="128">2</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">TickRate</td><td width="128">10</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">DockAngle</td><td width="128">64</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### WithFire
### PoisonedByTiberium
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Weapon</td><td width="128">Tiberium</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Resources</td><td width="128">Tiberium,BlueTiberium</td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### IonCannonPower
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">CameraActor</td><td width="128"></td><td width="128">String</td><td width="512">Actor to spawn when the attack starts</td></tr>
<tr><td width="256">CameraRemoveDelay</td><td width="128">25</td><td width="128">Integer</td><td width="512">Amount of time to keep the camera alive</td></tr>
<tr><td width="256">ChargeTime</td><td width="128">0</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Icon</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Description</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">LongDesc</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">AllowMultiple</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">OneShot</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">BeginChargeSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">EndChargeSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">SelectTargetSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">InsufficientPowerSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">LaunchSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">IncomingSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">DisplayTimer</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">DisplayBeacon</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">BeaconDuration</td><td width="128">250</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">BeaconPalettePrefix</td><td width="128">player</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">BeaconPoster</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">BeaconPosterPalette</td><td width="128">chrome</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">DisplayRadarPing</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">OrderName</td><td width="128">IonCannonPowerInfoOrder</td><td width="128">String</td><td width="512"></td></tr>
</table>
### WithCargo
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">LocalOffset</td><td width="128"></td><td width="128">WRange[]</td><td width="512">Cargo position relative to turret or body. (forward, right, up) triples</td></tr>
<tr><td width="256">DisplayTypes</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### SpawnViceroid
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">ViceroidActor</td><td width="128">vice</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Probability</td><td width="128">10</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Owner</td><td width="128">Creeps</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">InfDeath</td><td width="128">6</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### ProductionAirdrop
Deliver the unit in production via skylift.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">ReadyAudio</td><td width="128">Reinforce</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">ActorType</td><td width="128">c17</td><td width="128">String</td><td width="512">Cargo aircraft used.</td></tr>
<tr><td width="256">Produces</td><td width="128"></td><td width="128">String[]</td><td width="512">e.g. Infantry, Vehicles, Aircraft, Buildings</td></tr>
</table>
### WithRoof
### DamagedWithoutFoundation
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Weapon</td><td width="128">weathering</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">SafeTerrain</td><td width="128">Concrete</td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">DamageThreshold</td><td width="128">50</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### ProductionQueueFromSelection
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">ProductionTabsWidget</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
</table>
### ThrowsShrapnel
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Weapons</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">Pieces</td><td width="128">3,10</td><td width="128">Int32[]</td><td width="512"></td></tr>
<tr><td width="256">Range</td><td width="128">2048,5120</td><td width="128">WRange[]</td><td width="512"></td></tr>
</table>
### Harvester
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">DeliveryBuildings</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">Capacity</td><td width="128">28</td><td width="128">Integer</td><td width="512">How much resources it can carry.</td></tr>
<tr><td width="256">LoadTicksPerBale</td><td width="128">4</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">UnloadTicksPerBale</td><td width="128">4</td><td width="128">Integer</td><td width="512">How fast it can dump it's carryage.</td></tr>
<tr><td width="256">PipCount</td><td width="128">7</td><td width="128">Integer</td><td width="512">How many squares to show the fill level.</td></tr>
<tr><td width="256">HarvestFacings</td><td width="128">0</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Resources</td><td width="128"></td><td width="128">String[]</td><td width="512">Which resources it can harvest.</td></tr>
<tr><td width="256">FullyLoadedSpeed</td><td width="128">0,85</td><td width="128">Real Number</td><td width="512">How much it is slowed down when returning to the refinery.</td></tr>
<tr><td width="256">SearchFromProcRadius</td><td width="128">24</td><td width="128">Integer</td><td width="512">Initial search radius (in cells) from the refinery that created us.</td></tr>
<tr><td width="256">SearchFromOrderRadius</td><td width="128">12</td><td width="128">Integer</td><td width="512">Search radius (in cells) from the last harvest order location to find more resources.</td></tr>
</table>
### FreeActor
Player recives a unit for free once the building is placed. This also works for structures.
If you want more than one unit to appear copy this section and assign IDs like FreeActor@2, ...
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Actor</td><td width="128"></td><td width="128">String</td><td width="512">Name of actor (use HARV if this trait is for refineries)</td></tr>
<tr><td width="256">InitialActivity</td><td width="128"></td><td width="128">String</td><td width="512">What the unit should start doing. Warning: If this is not a harvesterit will break if you use FindResources.</td></tr>
<tr><td width="256">SpawnOffset</td><td width="128">0,0</td><td width="128">2D Integer</td><td width="512">Offset relative to structure-center in 2D (e.g. 1, 2)</td></tr>
<tr><td width="256">Facing</td><td width="128">0</td><td width="128">Integer</td><td width="512">Which direction the unit should face.</td></tr>
</table>
### CrushableInfantry
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">CrushSound</td><td width="128">squish2.aud</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">CorpseSequence</td><td width="128">die-crushed</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">CrushClasses</td><td width="128">infantry</td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">WarnProbability</td><td width="128">75</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### SupplyTruck
Donate money to building if it has the AcceptSupplies: trait.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Payload</td><td width="128">500</td><td width="128">Integer</td><td width="512">The amount of cash the owner of the building recieves.</td></tr>
</table>
### TargetableSubmarine
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">CloakedTargetTypes</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">TargetTypes</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">RequiresForceFire</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### Contrail
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Offset</td><td width="128">0,0,0</td><td width="128">3D World Vector</td><td width="512">Position relative to body</td></tr>
<tr><td width="256">TrailLength</td><td width="128">25</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Color</td><td width="128">255,255,255,255</td><td width="128">Color</td><td width="512"></td></tr>
<tr><td width="256">UsePlayerColor</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### DisabledOverlay
Use together with CanPowerDown/RequiresPower on buildings or Husk for vehicles.
### FrozenUnderFog
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">StartsRevealed</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### HiddenUnderFog
### Passenger
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">CargoType</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">PipType</td><td width="128">Green</td><td width="128">PipType</td><td width="512"></td></tr>
<tr><td width="256">Weight</td><td width="128">1</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### ExternalCapturable
This actor can be captured by a unit with ExternalCaptures: trait.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Type</td><td width="128">building</td><td width="128">String</td><td width="512">Type of actor (the ExternalCaptures: trait defines what Types it can capture).</td></tr>
<tr><td width="256">AllowAllies</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">AllowNeutral</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">AllowEnemies</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">CaptureCompleteTime</td><td width="128">15</td><td width="128">Integer</td><td width="512">Seconds it takes to change the owner.You might want to add a ExternalCapturableBar: trait, too.</td></tr>
</table>
### Burns
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Anim</td><td width="128">1</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Damage</td><td width="128">1</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Interval</td><td width="128">8</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### Explodes
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Weapon</td><td width="128">UnitExplode</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">EmptyWeapon</td><td width="128">UnitExplode</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Chance</td><td width="128">100</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">InfDeath</td><td width="128"></td><td width="128">Int32[]</td><td width="512"></td></tr>
</table>
### MenuPaletteEffect
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">FadeLength</td><td width="128">10</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### CashTrickler
Lets the actor generate cash in a set periodic time.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Period</td><td width="128">50</td><td width="128">Integer</td><td width="512">Number of ticks to wait between giving money.</td></tr>
<tr><td width="256">Amount</td><td width="128">15</td><td width="128">Integer</td><td width="512">Amount of money to give each time.</td></tr>
<tr><td width="256">ShowTicks</td><td width="128">True</td><td width="128">Boolean</td><td width="512">Whether to show the cash tick indicators (+$15 rising from actor).</td></tr>
<tr><td width="256">CaptureAmount</td><td width="128">0</td><td width="128">Integer</td><td width="512">Amount of money awarded for capturing the actor.</td></tr>
</table>
### PortableChrono
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">ChargeTime</td><td width="128">20</td><td width="128">Integer</td><td width="512">Cooldown in seconds until the unit can teleport.</td></tr>
<tr><td width="256">HasDistanceLimit</td><td width="128">True</td><td width="128">Boolean</td><td width="512">Can the unit teleport only a certain distance?</td></tr>
<tr><td width="256">MaxDistance</td><td width="128">12</td><td width="128">Integer</td><td width="512">The maximum distance in cells this unit can teleport (only used if HasDistanceLimit = true).</td></tr>
<tr><td width="256">ChronoshiftSound</td><td width="128">chrotnk1.aud</td><td width="128">String</td><td width="512">Sound to play when teleporting.</td></tr>
</table>
### GainsExperience
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">CostThreshold</td><td width="128">2,4,8,16</td><td width="128">Single[]</td><td width="512">XP requirements for each level, as multiples of our own cost.</td></tr>
<tr><td width="256">FirepowerModifier</td><td width="128">1,1,1,15,1,2,1,5</td><td width="128">Single[]</td><td width="512"></td></tr>
<tr><td width="256">ArmorModifier</td><td width="128">1,1,1,2,1,3,1,5</td><td width="128">Single[]</td><td width="512"></td></tr>
<tr><td width="256">SpeedModifier</td><td width="128">1,1,1,15,1,2,1,5</td><td width="128">Decimal[]</td><td width="512"></td></tr>
</table>
### OreRefinery
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">DockOffset</td><td width="128">1,2</td><td width="128">2D Integer</td><td width="512"></td></tr>
<tr><td width="256">ShowTicks</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">TickLifetime</td><td width="128">30</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">TickVelocity</td><td width="128">2</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">TickRate</td><td width="128">10</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">DockAngle</td><td width="128">64</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### GainsUnitUpgrades
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">FirepowerMaxLevel</td><td width="128">15</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">FirepowerModifier</td><td width="128">0.2</td><td width="128">Real Number</td><td width="512"></td></tr>
<tr><td width="256">ArmorMaxLevel</td><td width="128">15</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">ArmorModifier</td><td width="128">0.2</td><td width="128">Real Number</td><td width="512"></td></tr>
<tr><td width="256">SpeedMaxLevel</td><td width="128">15</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">SpeedModifier</td><td width="128">0,2</td><td width="128">Real Number</td><td width="512"></td></tr>
</table>
### C4Demolition
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">C4Delay</td><td width="128">45</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### Sellable
Building can be sold
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">RefundPercent</td><td width="128">50</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### TakeCover
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">ProneTime</td><td width="128">100</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">ProneDamage</td><td width="128">0.5</td><td width="128">Real Number</td><td width="512"></td></tr>
<tr><td width="256">ProneSpeed</td><td width="128">0,5</td><td width="128">Real Number</td><td width="512"></td></tr>
<tr><td width="256">ProneOffset</td><td width="128">85,0,-171</td><td width="128">3D World Vector</td><td width="512"></td></tr>
<tr><td width="256">Turret</td><td width="128">primary</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">ROT</td><td width="128">255</td><td width="128">Integer</td><td width="512">Rate of Turning</td></tr>
<tr><td width="256">InitialFacing</td><td width="128">128</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">AlignWhenIdle</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">Offset</td><td width="128">0,0,0</td><td width="128">3D World Vector</td><td width="512">Muzzle position relative to turret or body. (forward, right, up) triples</td></tr>
</table>
### RenderInfantryProne
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">MinIdleWaitTicks</td><td width="128">30</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">MaxIdleWaitTicks</td><td width="128">110</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">IdleAnimations</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">StandAnimations</td><td width="128">stand</td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">Image</td><td width="128"></td><td width="128">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="256">Palette</td><td width="128"></td><td width="128">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="256">PlayerPalette</td><td width="128">player</td><td width="128">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="256">Scale</td><td width="128">1</td><td width="128">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### ProvidesRadar
### JamsRadar
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Range</td><td width="128">0</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### Cloak
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">InitialDelay</td><td width="128">10</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">CloakDelay</td><td width="128">30</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">UncloakOnMove</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">UncloakOnUnload</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">RequiresCrate</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">CloakSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">UncloakSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Palette</td><td width="128">cloak</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">CloakTypes</td><td width="128">Cloak</td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### Bridge
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Long</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">RepairPropagationDelay</td><td width="128">20</td><td width="128">Integer</td><td width="512">Delay (in ticks) between repairing adjacent spans in long bridges</td></tr>
<tr><td width="256">Template</td><td width="128">0</td><td width="128">UInt16</td><td width="512"></td></tr>
<tr><td width="256">DamagedTemplate</td><td width="128">0</td><td width="128">UInt16</td><td width="512"></td></tr>
<tr><td width="256">DestroyedTemplate</td><td width="128">0</td><td width="128">UInt16</td><td width="512"></td></tr>
<tr><td width="256">DestroyedPlusNorthTemplate</td><td width="128">0</td><td width="128">UInt16</td><td width="512"></td></tr>
<tr><td width="256">DestroyedPlusSouthTemplate</td><td width="128">0</td><td width="128">UInt16</td><td width="512"></td></tr>
<tr><td width="256">DestroyedPlusBothTemplate</td><td width="128">0</td><td width="128">UInt16</td><td width="512"></td></tr>
<tr><td width="256">ShorePieces</td><td width="128">br1,br2</td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">NorthOffset</td><td width="128"></td><td width="128">Int32[]</td><td width="512"></td></tr>
<tr><td width="256">SouthOffset</td><td width="128"></td><td width="128">Int32[]</td><td width="512"></td></tr>
</table>
### ScaredyCat
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">PanicLength</td><td width="128">250</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">PanicSpeedModifier</td><td width="128">2</td><td width="128">Real Number</td><td width="512"></td></tr>
<tr><td width="256">AttackPanicChance</td><td width="128">20</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### ChronoshiftPaletteEffect
### ContainsCrate
### BuildableTerrainLayer
### DomainIndex
### ResourceClaimLayer
### SmudgeLayer
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Type</td><td width="128">Scorch</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Sequence</td><td width="128">scorch</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">SmokePercentage</td><td width="128">25</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">SmokeType</td><td width="128">smoke_m</td><td width="128">String</td><td width="512"></td></tr>
</table>
### RadarPings
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">FromRadius</td><td width="128">200</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">ToRadius</td><td width="128">15</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">ShrinkSpeed</td><td width="128">4</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">RotationSpeed</td><td width="128">0.12</td><td width="128">Real Number</td><td width="512"></td></tr>
</table>
### PathfinderDebugOverlay
### PlayMusicOnMapLoad
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Music</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Loop</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### ChooseBuildTabOnSelect
### Invulnerable
### ProductionBar
Visualizes the remaining build time of actor produced here.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">ProductionType</td><td width="128"></td><td width="128">String</td><td width="512">Production queue type, for actors with multiple queues.</td></tr>
</table>
### PaletteFromCurrentTileset
Loads the palette specified in the tileset definition
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Name</td><td width="128"></td><td width="128">String</td><td width="512">internal palette name</td></tr>
<tr><td width="256">ShadowIndex</td><td width="128"></td><td width="128">Int32[]</td><td width="512">Map listed indices to shadow. Ignores previous color.</td></tr>
<tr><td width="256">AllowModifiers</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### Fake
### StoresOre
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">PipCount</td><td width="128">0</td><td width="128">Integer</td><td width="512">Number of little squares used to display how filled unit is.</td></tr>
<tr><td width="256">PipColor</td><td width="128">Yellow</td><td width="128">PipType</td><td width="512"></td></tr>
<tr><td width="256">Capacity</td><td width="128">0</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### Guard
### Guardable
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Range</td><td width="128">2</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### NukePaletteEffect
### RadarColorFromTerrain
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Terrain</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
</table>
### Mine
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">CrushClasses</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">AvoidFriendly</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">DetonateClasses</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### MineImmune
### CaptureNotification
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Notification</td><td width="128">BuildingCaptured</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">NewOwnerVoice</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### TransformOnCapture
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">IntoActor</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">ForceHealthPercentage</td><td width="128">0</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">SkipMakeAnims</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### AttackBomber
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Bombs</td><td width="128">primary</td><td width="128">String</td><td width="512">Armament name</td></tr>
<tr><td width="256">Guns</td><td width="128">secondary</td><td width="128">String</td><td width="512">Armament name</td></tr>
<tr><td width="256">FacingTolerance</td><td width="128">2</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Armaments</td><td width="128">primary,secondary</td><td width="128">String[]</td><td width="512">Armament names</td></tr>
<tr><td width="256">Cursor</td><td width="128">attack</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">OutsideRangeCursor</td><td width="128">attackoutsiderange</td><td width="128">String</td><td width="512"></td></tr>
</table>
### StartGameNotification
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Notification</td><td width="128">StartGame</td><td width="128">String</td><td width="512"></td></tr>
</table>
### RemoveImmediately
### ActorLostNotification
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Notification</td><td width="128">UnitLost</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">NotifyAll</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### BaseBuilding
Tag trait for construction yard and MCVs. Used by the cycle bases hotkey to identify actors.
### ExternalCapturableBar
Visualize the remaining CaptureCompleteTime from ExternalCapturable: trait.
### HarvesterHuskModifier
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">FullHuskActor</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">FullnessThreshold</td><td width="128">50</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### ThrowsParticle
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Anim</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Offset</td><td width="128">0,0,0</td><td width="128">3D World Vector</td><td width="512">Initial position relative to body</td></tr>
<tr><td width="256">MinThrowRange</td><td width="128">256</td><td width="128">3D World Range</td><td width="512">Minimum distance to throw the particle</td></tr>
<tr><td width="256">MaxThrowRange</td><td width="128">768</td><td width="128">3D World Range</td><td width="512">Maximum distance to throw the particle</td></tr>
<tr><td width="256">MinThrowAngle</td><td width="128">85</td><td width="128">3D World Angle</td><td width="512">Minimum angle to throw the particle</td></tr>
<tr><td width="256">MaxThrowAngle</td><td width="128">170</td><td width="128">3D World Angle</td><td width="512">Maximum angle to throw the particle</td></tr>
<tr><td width="256">Velocity</td><td width="128">75</td><td width="128">Integer</td><td width="512">Speed to throw the particle (horizontal WPos/tick)</td></tr>
<tr><td width="256">ROT</td><td width="128">15</td><td width="128">Real Number</td><td width="512">Maximum rotation rate</td></tr>
</table>
### ParachuteAttachment
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">ParachuteSprite</td><td width="128">parach</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Offset</td><td width="128">0,0,0</td><td width="128">3D World Vector</td><td width="512"></td></tr>
</table>
### Production
This unit has access to build queues.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Produces</td><td width="128"></td><td width="128">String[]</td><td width="512">e.g. Infantry, Vehicles, Aircraft, Buildings</td></tr>
</table>
### Exit
Where the unit should leave the building. Multiples are allowed if IDs are added: Exit@2, ...
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">SpawnOffset</td><td width="128">0,0,0</td><td width="128">3D World Vector</td><td width="512">Offset at which that the exiting actor is spawned</td></tr>
<tr><td width="256">ExitCell</td><td width="128">0,0</td><td width="128">2D Cell Vector</td><td width="512">Cell offset where the exiting actor enters the ActorMap</td></tr>
<tr><td width="256">Facing</td><td width="128">-1</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">MoveIntoWorld</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### SupportPowerChargeBar
### ChronoshiftPower
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Range</td><td width="128">1</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Duration</td><td width="128">30</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">KillCargo</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">ChargeTime</td><td width="128">0</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Icon</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Description</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">LongDesc</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">AllowMultiple</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">OneShot</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">BeginChargeSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">EndChargeSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">SelectTargetSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">InsufficientPowerSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">LaunchSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">IncomingSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">DisplayTimer</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">DisplayBeacon</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">BeaconDuration</td><td width="128">250</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">BeaconPalettePrefix</td><td width="128">player</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">BeaconPoster</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">BeaconPosterPalette</td><td width="128">chrome</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">DisplayRadarPing</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">OrderName</td><td width="128">ChronoshiftPowerInfoOrder</td><td width="128">String</td><td width="512"></td></tr>
</table>
### ParatroopersPower
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">DropItems</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">UnitType</td><td width="128">badr</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">FlareType</td><td width="128">flare</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">FlareTime</td><td width="128">3000</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">ChargeTime</td><td width="128">0</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Icon</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Description</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">LongDesc</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">AllowMultiple</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">OneShot</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">BeginChargeSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">EndChargeSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">SelectTargetSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">InsufficientPowerSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">LaunchSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">IncomingSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">DisplayTimer</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">DisplayBeacon</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">BeaconDuration</td><td width="128">250</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">BeaconPalettePrefix</td><td width="128">player</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">BeaconPoster</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">BeaconPosterPalette</td><td width="128">chrome</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">DisplayRadarPing</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">OrderName</td><td width="128">ParatroopersPowerInfoOrder</td><td width="128">String</td><td width="512"></td></tr>
</table>
### IronCurtainPower
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Duration</td><td width="128">10</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Range</td><td width="128">1</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">ChargeTime</td><td width="128">0</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Icon</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Description</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">LongDesc</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">AllowMultiple</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">OneShot</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">BeginChargeSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">EndChargeSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">SelectTargetSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">InsufficientPowerSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">LaunchSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">IncomingSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">DisplayTimer</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">DisplayBeacon</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">BeaconDuration</td><td width="128">250</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">BeaconPalettePrefix</td><td width="128">player</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">BeaconPoster</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">BeaconPosterPalette</td><td width="128">chrome</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">DisplayRadarPing</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">OrderName</td><td width="128">IronCurtainPowerInfoOrder</td><td width="128">String</td><td width="512"></td></tr>
</table>
### SpyPlanePower
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">RevealTime</td><td width="128">6</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">ChargeTime</td><td width="128">0</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Icon</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Description</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">LongDesc</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">AllowMultiple</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">OneShot</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">BeginChargeSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">EndChargeSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">SelectTargetSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">InsufficientPowerSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">LaunchSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">IncomingSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">DisplayTimer</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">DisplayBeacon</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">BeaconDuration</td><td width="128">250</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">BeaconPalettePrefix</td><td width="128">player</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">BeaconPoster</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">BeaconPosterPalette</td><td width="128">chrome</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">DisplayRadarPing</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">OrderName</td><td width="128">SpyPlanePowerInfoOrder</td><td width="128">String</td><td width="512"></td></tr>
</table>
### GpsWatcher
### GpsPower
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">RevealDelay</td><td width="128">0</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">ChargeTime</td><td width="128">0</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Icon</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Description</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">LongDesc</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">AllowMultiple</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">OneShot</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">BeginChargeSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">EndChargeSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">SelectTargetSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">InsufficientPowerSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">LaunchSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">IncomingSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">DisplayTimer</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">DisplayBeacon</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">BeaconDuration</td><td width="128">250</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">BeaconPalettePrefix</td><td width="128">player</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">BeaconPoster</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">BeaconPosterPalette</td><td width="128">chrome</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">DisplayRadarPing</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">OrderName</td><td width="128">GpsPowerInfoOrder</td><td width="128">String</td><td width="512"></td></tr>
</table>
### SonarPulsePower
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">ChargeTime</td><td width="128">0</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Icon</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Description</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">LongDesc</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">AllowMultiple</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">OneShot</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">BeginChargeSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">EndChargeSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">SelectTargetSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">InsufficientPowerSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">LaunchSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">IncomingSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">DisplayTimer</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">DisplayBeacon</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">BeaconDuration</td><td width="128">250</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">BeaconPalettePrefix</td><td width="128">player</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">BeaconPoster</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">BeaconPosterPalette</td><td width="128">chrome</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">DisplayRadarPing</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">OrderName</td><td width="128">SonarPulsePowerInfoOrder</td><td width="128">String</td><td width="512"></td></tr>
</table>
### SupportPowerManager
### NukePower
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">MissileWeapon</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">SpawnOffset</td><td width="128">0,0,0</td><td width="128">3D World Vector</td><td width="512"></td></tr>
<tr><td width="256">FlightDelay</td><td width="128">400</td><td width="128">Integer</td><td width="512">Travel time - split equally between ascent and descent</td></tr>
<tr><td width="256">FlightVelocity</td><td width="128">512</td><td width="128">3D World Range</td><td width="512">Visual ascent velocity in WRange / tick</td></tr>
<tr><td width="256">SkipAscent</td><td width="128">False</td><td width="128">Boolean</td><td width="512">Descend immediately on the target, with half the FlightDelay</td></tr>
<tr><td width="256">BeaconRemoveAdvance</td><td width="128">25</td><td width="128">Integer</td><td width="512">Amount of time before detonation to remove the beacon</td></tr>
<tr><td width="256">CameraActor</td><td width="128"></td><td width="128">String</td><td width="512">Actor to spawn before detonation</td></tr>
<tr><td width="256">CameraSpawnAdvance</td><td width="128">25</td><td width="128">Integer</td><td width="512">Amount of time before detonation to spawn the camera</td></tr>
<tr><td width="256">CameraRemoveDelay</td><td width="128">25</td><td width="128">Integer</td><td width="512">Amount of time after detonation to remove the camera</td></tr>
<tr><td width="256">ChargeTime</td><td width="128">0</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Icon</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Description</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">LongDesc</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">AllowMultiple</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">OneShot</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">BeginChargeSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">EndChargeSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">SelectTargetSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">InsufficientPowerSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">LaunchSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">IncomingSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">DisplayTimer</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">DisplayBeacon</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">BeaconDuration</td><td width="128">250</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">BeaconPalettePrefix</td><td width="128">player</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">BeaconPoster</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">BeaconPosterPalette</td><td width="128">chrome</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">DisplayRadarPing</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">OrderName</td><td width="128">NukePowerInfoOrder</td><td width="128">String</td><td width="512"></td></tr>
</table>
### AirstrikePower
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">UnitType</td><td width="128">badr.bomber</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">SquadSize</td><td width="128">1</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">SquadOffset</td><td width="128">-1536,1536,0</td><td width="128">3D World Vector</td><td width="512"></td></tr>
<tr><td width="256">QuantizedFacings</td><td width="128">32</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Cordon</td><td width="128">5120</td><td width="128">3D World Range</td><td width="512"></td></tr>
<tr><td width="256">FlareActor</td><td width="128"></td><td width="128">String</td><td width="512">Actor to spawn when the aircraft first enter the map</td></tr>
<tr><td width="256">FlareRemoveDelay</td><td width="128">25</td><td width="128">Integer</td><td width="512">Amount of time to keep the flare alive after the aircraft have finished attacking</td></tr>
<tr><td width="256">CameraActor</td><td width="128"></td><td width="128">String</td><td width="512">Actor to spawn when the aircraft start attacking</td></tr>
<tr><td width="256">CameraRemoveDelay</td><td width="128">25</td><td width="128">Integer</td><td width="512">Amount of time to keep the camera alive after the aircraft have finished attacking</td></tr>
<tr><td width="256">ChargeTime</td><td width="128">0</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Icon</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Description</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">LongDesc</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">AllowMultiple</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">OneShot</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">BeginChargeSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">EndChargeSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">SelectTargetSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">InsufficientPowerSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">LaunchSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">IncomingSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">DisplayTimer</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">DisplayBeacon</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">BeaconDuration</td><td width="128">250</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">BeaconPalettePrefix</td><td width="128">player</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">BeaconPoster</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">BeaconPosterPalette</td><td width="128">chrome</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">DisplayRadarPing</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">OrderName</td><td width="128">AirstrikePowerInfoOrder</td><td width="128">String</td><td width="512"></td></tr>
</table>
### GiveCashCrateAction
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Amount</td><td width="128">2000</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">UseCashTick</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">SelectionShares</td><td width="128">10</td><td width="128">Integer</td><td width="512">Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td width="256">Effect</td><td width="128"></td><td width="128">String</td><td width="512">An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td width="256">Notification</td><td width="128"></td><td width="128">String</td><td width="512">Audio clip to play when the crate is collected.</td></tr>
<tr><td width="256">ExcludedActorTypes</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### HideMapCrateAction
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">SelectionShares</td><td width="128">10</td><td width="128">Integer</td><td width="512">Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td width="256">Effect</td><td width="128"></td><td width="128">String</td><td width="512">An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td width="256">Notification</td><td width="128"></td><td width="128">String</td><td width="512">Audio clip to play when the crate is collected.</td></tr>
<tr><td width="256">ExcludedActorTypes</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### RevealMapCrateAction
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">IncludeAllies</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">SelectionShares</td><td width="128">10</td><td width="128">Integer</td><td width="512">Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td width="256">Effect</td><td width="128"></td><td width="128">String</td><td width="512">An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td width="256">Notification</td><td width="128"></td><td width="128">String</td><td width="512">Audio clip to play when the crate is collected.</td></tr>
<tr><td width="256">ExcludedActorTypes</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### LevelUpCrateAction
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Levels</td><td width="128">1</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">SelectionShares</td><td width="128">10</td><td width="128">Integer</td><td width="512">Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td width="256">Effect</td><td width="128"></td><td width="128">String</td><td width="512">An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td width="256">Notification</td><td width="128"></td><td width="128">String</td><td width="512">Audio clip to play when the crate is collected.</td></tr>
<tr><td width="256">ExcludedActorTypes</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### ExplodeCrateAction
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Weapon</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">SelectionShares</td><td width="128">10</td><td width="128">Integer</td><td width="512">Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td width="256">Effect</td><td width="128"></td><td width="128">String</td><td width="512">An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td width="256">Notification</td><td width="128"></td><td width="128">String</td><td width="512">Audio clip to play when the crate is collected.</td></tr>
<tr><td width="256">ExcludedActorTypes</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### RepairsBridges
### RenderRangeCircle
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">RangeCircleType</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">FallbackRange</td><td width="128">0</td><td width="128">3D World Range</td><td width="512">Range to draw if no armaments are available</td></tr>
</table>
### SpawnMapActors
### ConquestVictoryConditions
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">NotificationDelay</td><td width="128">1500</td><td width="128">Integer</td><td width="512">Milliseconds</td></tr>
</table>
### MustBeDestroyed
Tag trait for things that must be destroyed for a short game to end.
### ConquestObjectivesPanel
Provides game mode information for players/observers.
Goes on WorldActor - observers don't have a player it can live on.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">ObjectivesPanel</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
</table>
### TransformOnPassenger
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">PassengerTypes</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">OnEnter</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">OnExit</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">SkipMakeAnims</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">BecomeNeutral</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### SelfHealing
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Step</td><td width="128">5</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Ticks</td><td width="128">5</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">HealIfBelow</td><td width="128">0.5</td><td width="128">Real Number</td><td width="512"></td></tr>
<tr><td width="256">DamageCooldown</td><td width="128">0</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">RequiresTech</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
</table>
### SelfHealingTech
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Type</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
</table>
### AcceptsSupplies
Tag trait for SupplyTruck: actors.
### PaletteFromRGBA
Creates a single color palette without any base palette file.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Name</td><td width="128"></td><td width="128">String</td><td width="512">internal palette name</td></tr>
<tr><td width="256">Tileset</td><td width="128"></td><td width="128">String</td><td width="512">If defined, load the palette only for this tileset.</td></tr>
<tr><td width="256">R</td><td width="128">0</td><td width="128">Integer</td><td width="512">red color component</td></tr>
<tr><td width="256">G</td><td width="128">0</td><td width="128">Integer</td><td width="512">green color component</td></tr>
<tr><td width="256">B</td><td width="128">0</td><td width="128">Integer</td><td width="512">blue color component</td></tr>
<tr><td width="256">A</td><td width="128">255</td><td width="128">Integer</td><td width="512">alpha channel (transparency)</td></tr>
<tr><td width="256">AllowModifiers</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### LoadWidgetAtGameStart
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Widget</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">ClearRoot</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### AutoHeal
Used together with AttackMedic: to make the healer do it's job automatically to nearby units.
### AnnounceOnBuild
### ParaDrop
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">LZRange</td><td width="128">4</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">ChuteSound</td><td width="128">chute1.aud</td><td width="128">String</td><td width="512"></td></tr>
</table>
### SeedsResource
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Interval</td><td width="128">75</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">ResourceType</td><td width="128">Ore</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">MaxRange</td><td width="128">100</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">AnimationInterval</td><td width="128">750</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### Reloads
Unit will reload its limited ammo itself.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Count</td><td width="128">0</td><td width="128">Integer</td><td width="512">How much ammo is reloaded after a certain period.</td></tr>
<tr><td width="256">Period</td><td width="128">50</td><td width="128">Integer</td><td width="512">How long it takes to do so.</td></tr>
</table>
### ShroudPalette
Adds the hard-coded shroud palette to the game
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Name</td><td width="128">shroud</td><td width="128">String</td><td width="512">Internal palette name</td></tr>
<tr><td width="256">Fog</td><td width="128">False</td><td width="128">Boolean</td><td width="512">Palette type</td></tr>
</table>
### TargetableBuilding
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">TargetTypes</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">RequiresForceFire</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### DemoTruck
### Tooltip
Shown in the build palette widget.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Description</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Name</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Icon</td><td width="128">icon</td><td width="128">String</td><td width="512">Sequence of the actor that contains the cameo.</td></tr>
</table>
### AttackFrontal
Unit got to face the target
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">FacingTolerance</td><td width="128">1</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Armaments</td><td width="128">primary,secondary</td><td width="128">String[]</td><td width="512">Armament names</td></tr>
<tr><td width="256">Cursor</td><td width="128">attack</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">OutsideRangeCursor</td><td width="128">attackoutsiderange</td><td width="128">String</td><td width="512"></td></tr>
</table>
### AttackGarrisoned
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">PortOffsets</td><td width="128"></td><td width="128">WRange[]</td><td width="512">Fire port offsets in local coordinates</td></tr>
<tr><td width="256">PortYaws</td><td width="128"></td><td width="128">WAngle[]</td><td width="512">Fire port yaw angles</td></tr>
<tr><td width="256">PortCones</td><td width="128"></td><td width="128">WAngle[]</td><td width="512">Fire port yaw cone angle</td></tr>
<tr><td width="256">Armaments</td><td width="128">primary,secondary</td><td width="128">String[]</td><td width="512">Armament names</td></tr>
<tr><td width="256">Cursor</td><td width="128">attack</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">OutsideRangeCursor</td><td width="128">attackoutsiderange</td><td width="128">String</td><td width="512"></td></tr>
</table>
### AttackLeap
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Speed</td><td width="128">426</td><td width="128">3D World Range</td><td width="512">Leap speed (in units/tick).</td></tr>
<tr><td width="256">Angle</td><td width="128">56</td><td width="128">3D World Angle</td><td width="512"></td></tr>
<tr><td width="256">FacingTolerance</td><td width="128">1</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Armaments</td><td width="128">primary,secondary</td><td width="128">String[]</td><td width="512">Armament names</td></tr>
<tr><td width="256">Cursor</td><td width="128">attack</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">OutsideRangeCursor</td><td width="128">attackoutsiderange</td><td width="128">String</td><td width="512"></td></tr>
</table>
### AttackMedic
Give the unit a "heal-weapon" that attacks friendly targets if they are damaged.
It conflicts with any other weapon or Attack*: trait because it will hurt friendlies during the
heal process then. It also won't work with buildings (use RepairsUnits: for them)
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">FacingTolerance</td><td width="128">1</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Armaments</td><td width="128">primary,secondary</td><td width="128">String[]</td><td width="512">Armament names</td></tr>
<tr><td width="256">Cursor</td><td width="128">attack</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">OutsideRangeCursor</td><td width="128">attackoutsiderange</td><td width="128">String</td><td width="512"></td></tr>
</table>
### AttackFollow
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Armaments</td><td width="128">primary,secondary</td><td width="128">String[]</td><td width="512">Armament names</td></tr>
<tr><td width="256">Cursor</td><td width="128">attack</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">OutsideRangeCursor</td><td width="128">attackoutsiderange</td><td width="128">String</td><td width="512"></td></tr>
</table>
### AttackPopupTurreted
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">CloseDelay</td><td width="128">125</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">DefaultFacing</td><td width="128">0</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">ClosedDamageMultiplier</td><td width="128">0.5</td><td width="128">Real Number</td><td width="512"></td></tr>
<tr><td width="256">Armaments</td><td width="128">primary,secondary</td><td width="128">String[]</td><td width="512">Armament names</td></tr>
<tr><td width="256">Cursor</td><td width="128">attack</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">OutsideRangeCursor</td><td width="128">attackoutsiderange</td><td width="128">String</td><td width="512"></td></tr>
</table>
### AttackTurreted
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Armaments</td><td width="128">primary,secondary</td><td width="128">String[]</td><td width="512">Armament names</td></tr>
<tr><td width="256">Cursor</td><td width="128">attack</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">OutsideRangeCursor</td><td width="128">attackoutsiderange</td><td width="128">String</td><td width="512"></td></tr>
</table>
### AttackCharge
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">MaxCharges</td><td width="128">1</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">ReloadTime</td><td width="128">120</td><td width="128">Integer</td><td width="512">Reload time (for all charges).</td></tr>
<tr><td width="256">InitialChargeDelay</td><td width="128">22</td><td width="128">Integer</td><td width="512">Delay for first charge. Needs to match FireDelay for Obelisk.</td></tr>
<tr><td width="256">ChargeDelay</td><td width="128">3</td><td width="128">Integer</td><td width="512">Delay for additional charges if MaxCharge is larger than 1.</td></tr>
<tr><td width="256">Armaments</td><td width="128">primary,secondary</td><td width="128">String[]</td><td width="512">Armament names</td></tr>
<tr><td width="256">Cursor</td><td width="128">attack</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">OutsideRangeCursor</td><td width="128">attackoutsiderange</td><td width="128">String</td><td width="512"></td></tr>
</table>
### AttackLoyalty
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">FacingTolerance</td><td width="128">1</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Armaments</td><td width="128">primary,secondary</td><td width="128">String[]</td><td width="512">Armament names</td></tr>
<tr><td width="256">Cursor</td><td width="128">attack</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">OutsideRangeCursor</td><td width="128">attackoutsiderange</td><td width="128">String</td><td width="512"></td></tr>
</table>
### AttackOmni
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Armaments</td><td width="128">primary,secondary</td><td width="128">String[]</td><td width="512">Armament names</td></tr>
<tr><td width="256">Cursor</td><td width="128">attack</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">OutsideRangeCursor</td><td width="128">attackoutsiderange</td><td width="128">String</td><td width="512"></td></tr>
</table>
### AttackWander
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">MoveRadius</td><td width="128">4</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### CombatDebugOverlay
### LimitedAmmo
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Ammo</td><td width="128">0</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">PipCount</td><td width="128">0</td><td width="128">Integer</td><td width="512">Defaults to value in Ammo.</td></tr>
<tr><td width="256">ReloadTicks</td><td width="128">50</td><td width="128">Integer</td><td width="512">Time to reload measured in ticks.</td></tr>
</table>
### CreateMPPlayers
### StrategicPoint
### StrategicVictoryConditions
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">TicksToHold</td><td width="128">7500</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">ResetOnHoldLost</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">RatioRequired</td><td width="128">0.5</td><td width="128">Real Number</td><td width="512"></td></tr>
</table>
### AutoTarget
The actor will automatically engage the enemy when it is in range.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">AllowMovement</td><td width="128">True</td><td width="128">Boolean</td><td width="512">It will try to hunt down the enemy if it is not set to defend.</td></tr>
<tr><td width="256">ScanRadius</td><td width="128">-1</td><td width="128">Integer</td><td width="512">Set to a value >1 to override weapons maximum range for this.</td></tr>
<tr><td width="256">InitialStance</td><td width="128">AttackAnything</td><td width="128">UnitStance</td><td width="512"></td></tr>
<tr><td width="256">MinimumScanTimeInterval</td><td width="128">3</td><td width="128">Integer</td><td width="512">Ticks to wait until next AutoTarget: attempt.</td></tr>
<tr><td width="256">MaximumScanTimeInterval</td><td width="128">8</td><td width="128">Integer</td><td width="512">Ticks to wait until next AutoTarget: attempt.</td></tr>
<tr><td width="256">TargetWhenIdle</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">TargetWhenDamaged</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">EnableStances</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### AutoTargetIgnore
Will not get automatically targeted by enemy (like walls)
### ExternalCaptures
This actor can capture other actors which have the ExternalCapturable: trait.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">CaptureTypes</td><td width="128">building</td><td width="128">String[]</td><td width="512">Types of actors that it can capture, as long as the type also exists in the ExternalCapturable Type: trait.</td></tr>
<tr><td width="256">ConsumeActor</td><td width="128">False</td><td width="128">Boolean</td><td width="512">Destroy the unit after capturing.</td></tr>
</table>
### ProximityCapturable
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Permanent</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">Range</td><td width="128">5</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">MustBeClear</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">CaptorTypes</td><td width="128">Vehicle,Tank,Infantry</td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### PrimaryBuilding
Used together with ClassicProductionQueue.
### CrateAction
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">SelectionShares</td><td width="128">10</td><td width="128">Integer</td><td width="512">Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td width="256">Effect</td><td width="128"></td><td width="128">String</td><td width="512">An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td width="256">Notification</td><td width="128"></td><td width="128">String</td><td width="512">Audio clip to play when the crate is collected.</td></tr>
<tr><td width="256">ExcludedActorTypes</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### InfiltrateForSupportPower
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Proxy</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
</table>
### LightPaletteRotator
Palette effect used for blinking "animations" on actors.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">ExcludePalettes</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### ProximityCaptor
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Types</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### BelowUnits
### DetectCloaked
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">CloakTypes</td><td width="128">Cloak</td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">Range</td><td width="128">5</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### TargetableUnit
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">TargetTypes</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">RequiresForceFire</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### Demolishable
Handle demolitions from C4 explosives.
### EmitCargoOnSell
### InfiltrateForCash
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Percentage</td><td width="128">50</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Minimum</td><td width="128">500</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">SoundToVictim</td><td width="128">credit1.aud</td><td width="128">String</td><td width="512"></td></tr>
</table>
### SmokeTrailWhenDamaged
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Offset</td><td width="128">0,0,0</td><td width="128">3D World Vector</td><td width="512">Position relative to body</td></tr>
<tr><td width="256">Interval</td><td width="128">3</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Sprite</td><td width="128">smokey</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">MinDamage</td><td width="128">Heavy</td><td width="128">DamageState</td><td width="512"></td></tr>
</table>
### JamsMissiles
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Range</td><td width="128">0</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">AlliedMissiles</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">Chance</td><td width="128">100</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### RenderJammerCircle
### MPStartUnits
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Class</td><td width="128">none</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Races</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">BaseActor</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">SupportActors</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">InnerSupportRadius</td><td width="128">2</td><td width="128">Integer</td><td width="512">Inner radius for spawning support actors</td></tr>
<tr><td width="256">OuterSupportRadius</td><td width="128">4</td><td width="128">Integer</td><td width="512">Outer radius for spawning support actors</td></tr>
</table>
### RepairsUnits
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">ValuePercentage</td><td width="128">20</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">HpPerStep</td><td width="128">10</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Interval</td><td width="128">24</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### Cargo
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">MaxWeight</td><td width="128">0</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">PipCount</td><td width="128">0</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Types</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">InitialUnits</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### BridgeLayer
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Bridges</td><td width="128">bridge1,bridge2</td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### PaletteFromFile
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Name</td><td width="128"></td><td width="128">String</td><td width="512">internal palette name</td></tr>
<tr><td width="256">Tileset</td><td width="128"></td><td width="128">String</td><td width="512">If defined, load the palette only for this tileset.</td></tr>
<tr><td width="256">Filename</td><td width="128"></td><td width="128">String</td><td width="512">filename to load</td></tr>
<tr><td width="256">ShadowIndex</td><td width="128"></td><td width="128">Int32[]</td><td width="512">Map listed indices to shadow. Ignores previous color.</td></tr>
<tr><td width="256">AllowModifiers</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### SpawnMPUnits
### Transforms
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">IntoActor</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Offset</td><td width="128">0,0</td><td width="128">2D Integer</td><td width="512"></td></tr>
<tr><td width="256">Facing</td><td width="128">96</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">TransformSounds</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">NoTransformSounds</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### Husk
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">AllowedTerrain</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### AppearsOnRadar
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">UseLocation</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### Buildable
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Prerequisites</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">Owner</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">Queue</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Hidden</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">BuildLimit</td><td width="128">0</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">BuildPaletteOrder</td><td width="128">9999</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Hotkey</td><td width="128">UNKNOWN None</td><td width="128">Hotkey</td><td width="512"></td></tr>
</table>
### Turreted
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Turret</td><td width="128">primary</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">ROT</td><td width="128">255</td><td width="128">Integer</td><td width="512">Rate of Turning</td></tr>
<tr><td width="256">InitialFacing</td><td width="128">128</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">AlignWhenIdle</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">Offset</td><td width="128">0,0,0</td><td width="128">3D World Vector</td><td width="512">Muzzle position relative to turret or body. (forward, right, up) triples</td></tr>
</table>
### Armament
Allows you to attach weapons to the unit (use @IdentifierSuffix for > 1)
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Name</td><td width="128">primary</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Weapon</td><td width="128"></td><td width="128">String</td><td width="512">Has to be defined here and in weapons.yaml.</td></tr>
<tr><td width="256">Turret</td><td width="128">primary</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">FireDelay</td><td width="128">0</td><td width="128">Integer</td><td width="512">Time (in frames) until the weapon can fire again.</td></tr>
<tr><td width="256">LocalOffset</td><td width="128"></td><td width="128">WRange[]</td><td width="512">Muzzle position relative to turret or body. (forward, right, up) triples</td></tr>
<tr><td width="256">LocalYaw</td><td width="128"></td><td width="128">WAngle[]</td><td width="512">Muzzle yaw relative to turret or body.</td></tr>
<tr><td width="256">Recoil</td><td width="128">0</td><td width="128">3D World Range</td><td width="512">Move the turret backwards when firing.</td></tr>
<tr><td width="256">RecoilRecovery</td><td width="128">9</td><td width="128">3D World Range</td><td width="512">Recoil recovery per-frame</td></tr>
<tr><td width="256">MuzzleSequence</td><td width="128"></td><td width="128">String</td><td width="512">Muzzle flash sequence to render</td></tr>
<tr><td width="256">MuzzleSplitFacings</td><td width="128">0</td><td width="128">Integer</td><td width="512">Use multiple muzzle images if non-zero</td></tr>
</table>
### ShroudRenderer
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Sequence</td><td width="128">shroud</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Variants</td><td width="128">shroud</td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">Index</td><td width="128">12,9,8,3,1,6,4,2,13,11,7,14</td><td width="128">Int32[]</td><td width="512">Bitfield of shroud directions for each frame. Lower four bits arecorners clockwise from TL; upper four are edges clockwise from top</td></tr>
<tr><td width="256">UseExtendedIndex</td><td width="128">False</td><td width="128">Boolean</td><td width="512">Use the upper four bits when calculating frame</td></tr>
<tr><td width="256">ShroudColor</td><td width="128">12</td><td width="128">Integer</td><td width="512">Palette index for synthesized unexplored tile</td></tr>
<tr><td width="256">ShroudBlend</td><td width="128">Alpha</td><td width="128">BlendMode</td><td width="512"></td></tr>
</table>
### WaterPaletteRotation
Palette effect used for sprinkle "animations" on terrain tiles.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">ExcludePalettes</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### Repairable
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">RepairBuildings</td><td width="128">fix</td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### EmitInfantryOnSell
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">ValuePercent</td><td width="128">40</td><td width="128">Real Number</td><td width="512"></td></tr>
<tr><td width="256">MinHpPercent</td><td width="128">30</td><td width="128">Real Number</td><td width="512"></td></tr>
<tr><td width="256">ActorTypes</td><td width="128">e1</td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### VoxelNormalsPalette
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Name</td><td width="128">normals</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Type</td><td width="128">TiberianSun</td><td width="128">NormalType</td><td width="512"></td></tr>
</table>
### CrateSpawner
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Minimum</td><td width="128">1</td><td width="128">Integer</td><td width="512">Minimum number of crates</td></tr>
<tr><td width="256">Maximum</td><td width="128">255</td><td width="128">Integer</td><td width="512">Maximum number of crates</td></tr>
<tr><td width="256">SpawnInterval</td><td width="128">180</td><td width="128">Integer</td><td width="512">Average time (seconds) between crate spawn</td></tr>
<tr><td width="256">ValidGround</td><td width="128">Clear,Rough,Road,Ore,Beach</td><td width="128">String[]</td><td width="512">Which terrain types can we drop on?</td></tr>
<tr><td width="256">ValidWater</td><td width="128">Water</td><td width="128">String[]</td><td width="512">Which terrain types count as water?</td></tr>
<tr><td width="256">WaterChance</td><td width="128">0.2</td><td width="128">Real Number</td><td width="512">Chance of generating a water crate instead of a land crate</td></tr>
<tr><td width="256">DeliveryAircraft</td><td width="128"></td><td width="128">String</td><td width="512">If a DeliveryAircraft: is specified, then this actor will deliver crates</td></tr>
<tr><td width="256">CrateActors</td><td width="128">crate</td><td width="128">String[]</td><td width="512">Crate actors to drop</td></tr>
<tr><td width="256">CrateActorShares</td><td width="128">10</td><td width="128">Int32[]</td><td width="512">Chance of each crate actor spawning</td></tr>
</table>
### MPStartLocations
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">InitialExploreRange</td><td width="128">5120</td><td width="128">3D World Range</td><td width="512"></td></tr>
</table>
### AttackMove
### Captures
This actor can capture other actors which have the Capturable: trait.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">CaptureTypes</td><td width="128">building</td><td width="128">String[]</td><td width="512">Types of actors that it can capture, as long as the type also exists in the Capturable Type: trait.</td></tr>
<tr><td width="256">Sabotage</td><td width="128">True</td><td width="128">Boolean</td><td width="512">Unit will do damage to the actor instead of capturing it. Unit is destroyed when sabotaging.</td></tr>
<tr><td width="256">SabotageHPRemoval</td><td width="128">0.5</td><td width="128">Real Number</td><td width="512">Only used if Sabotage=true. Sabotage damage expressed as a percentage of enemy health removed.</td></tr>
</table>
### GivesBounty
You get money for playing this actor.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Percentage</td><td width="128">10</td><td width="128">Integer</td><td width="512">Calculated by Cost or CustomSellValue so they have to be set to avoid crashes.</td></tr>
<tr><td width="256">LevelMod</td><td width="128">125</td><td width="128">Integer</td><td width="512">Higher ranked units give higher bounties.</td></tr>
<tr><td width="256">Stances</td><td width="128">Neutral,Enemy</td><td width="128">Stance[]</td><td width="512">Destroying creeps and enemies is rewarded.</td></tr>
</table>
### Minelayer
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Mine</td><td width="128">minv</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">RearmBuildings</td><td width="128">fix</td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">MinefieldDepth</td><td width="128">1.5</td><td width="128">Real Number</td><td width="512"></td></tr>
</table>
### Chronoshiftable
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">ExplodeInstead</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">ChronoshiftSound</td><td width="128">chrono2.aud</td><td width="128">String</td><td width="512"></td></tr>
</table>
### PlayerPaletteFromCurrentTileset
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Name</td><td width="128"></td><td width="128">String</td><td width="512">internal palette name</td></tr>
<tr><td width="256">ShadowIndex</td><td width="128"></td><td width="128">Int32[]</td><td width="512">Map listed indices to shadow.</td></tr>
<tr><td width="256">AllowModifiers</td><td width="128">True</td><td width="128">Boolean</td><td width="512">Apply palette rotatotors or not.</td></tr>
</table>
### GivesExperience
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Experience</td><td width="128">-1</td><td width="128">Integer</td><td width="512">If -1, use the value of the unit cost.</td></tr>
</table>
### Immobile
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">OccupiesSpace</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### LeavesHusk
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">HuskActor</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
</table>
### InfiltrateForExploration
### RallyPoint
Used to waypoint units after production or repair is finished.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">RallyPoint</td><td width="128">1,3</td><td width="128">Int32[]</td><td width="512"></td></tr>
<tr><td width="256">IndicatorPalettePrefix</td><td width="128">player</td><td width="128">String</td><td width="512"></td></tr>
</table>
### RenderShroudCircle
### DisguiseToolTip
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Description</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Name</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Icon</td><td width="128">icon</td><td width="128">String</td><td width="512">Sequence of the actor that contains the cameo.</td></tr>
</table>
### Disguise
### IgnoresDisguise
### Valued
How much the unit is worth.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Cost</td><td width="128">0</td><td width="128">Integer</td><td width="512">Used in production, but also for bounties so remember to set it > 0 even for NPCs.</td></tr>
</table>
### RenderDetectionCircle
### IronCurtainable
### Capturable
This actor can be captured by a unit with Captures: trait.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Type</td><td width="128">building</td><td width="128">String</td><td width="512">Type of actor (the Captures: trait defines what Types it can capture).</td></tr>
<tr><td width="256">AllowAllies</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">AllowNeutral</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">AllowEnemies</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">CaptureThreshold</td><td width="128">0.5</td><td width="128">Real Number</td><td width="512">Health percentage the target must be at (or below) before it can be captured.</td></tr>
<tr><td width="256">CancelActivity</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### CloakPaletteEffect
### AnnounceOnKill
### BridgeHut
### EngineerRepair
### EngineerRepairable
### MadTank
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">ThumpSequence</td><td width="128">piston</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">ThumpInterval</td><td width="128">8</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">ThumpDamageWeapon</td><td width="128">MADTankThump</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">ThumpShakeIntensity</td><td width="128">3</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">ThumpShakeMultiplier</td><td width="128">(1,0)</td><td width="128">2D Real Number</td><td width="512"></td></tr>
<tr><td width="256">ThumpShakeTime</td><td width="128">10</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">ChargeDelay</td><td width="128">96</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">ChargeSound</td><td width="128">madchrg2.aud</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">DetonationDelay</td><td width="128">42</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">DetonationSound</td><td width="128">madexplo.aud</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">DetonationWeapon</td><td width="128">MADTankDetonate</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">DriverActor</td><td width="128">e1</td><td width="128">String</td><td width="512"></td></tr>
</table>
### TeslaInstantKills
### Infiltratable
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Type</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
</table>
### Infiltrates
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Types</td><td width="128">Cash,SupportPower,Exploration</td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### RepairableNear
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Buildings</td><td width="128">spen,syrd</td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">CloseEnough</td><td width="128">4</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### ActorGroupProxy
### PlaceBeacon
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Duration</td><td width="128">750</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">NotificationType</td><td width="128">Sounds</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Notification</td><td width="128">Beacon</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">PalettePrefix</td><td width="128">player</td><td width="128">String</td><td width="512"></td></tr>
</table>
### AllyRepair
### PlayerStatistics
### UpdatesPlayerStatistics
### ClassicProductionQueue
Attach this to the world actor (not a building!) to define a new shared build queue.
Will only work together with the Production: trait on the actor that actually does the production.
You will also want to add PrimaryBuildings: to let the user choose where new units should exit.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">SpeedUp</td><td width="128">False</td><td width="128">Boolean</td><td width="512">If you build more actors of the same type,the same queue will get its build time lowered for every actor produced there.</td></tr>
<tr><td width="256">BuildTimeSpeedReduction</td><td width="128">100,85,75,65,60,55,50</td><td width="128">Int32[]</td><td width="512">Every time another production building of the same queue iscontructed, the build times of all actors in the queuedecreased by a percentage of the original time.</td></tr>
<tr><td width="256">Type</td><td width="128"></td><td width="128">String</td><td width="512">What kind of production will be added (e.g. Building, Infantry, Vehicle, ...)</td></tr>
<tr><td width="256">Group</td><td width="128"></td><td width="128">String</td><td width="512">Group queues from separate buildings together into the same tab.</td></tr>
<tr><td width="256">BuildSpeed</td><td width="128">0.4</td><td width="128">Real Number</td><td width="512">This value is used to translate the unit cost into build time.</td></tr>
<tr><td width="256">LowPowerSlowdown</td><td width="128">3</td><td width="128">Integer</td><td width="512">The build time is multiplied with this value on low power.</td></tr>
<tr><td width="256">ReadyAudio</td><td width="128">UnitReady</td><td width="128">String</td><td width="512">Notification played when production is complete.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
<tr><td width="256">BlockedAudio</td><td width="128">NoBuild</td><td width="128">String</td><td width="512">Notification played when you can't train another unitwhen the build limit exceeded or the exit is jammed.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
<tr><td width="256">QueuedAudio</td><td width="128">Training</td><td width="128">String</td><td width="512">Notification played when user clicks on the build palette icon.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
<tr><td width="256">OnHoldAudio</td><td width="128">OnHold</td><td width="128">String</td><td width="512">Notification played when player right-clicks on the build palette icon.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
<tr><td width="256">CancelledAudio</td><td width="128">Cancelled</td><td width="128">String</td><td width="512">Notification played when player right-clicks on a build palette icon that is already on hold.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
</table>
### ProductionQueue
Attach this to an actor (usually a building) to let it produce units or construct buildings.
If one builds another actor of this type, he will get a separate queue to create two actors
at the same time. Will only work together with the Production: trait.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Type</td><td width="128"></td><td width="128">String</td><td width="512">What kind of production will be added (e.g. Building, Infantry, Vehicle, ...)</td></tr>
<tr><td width="256">Group</td><td width="128"></td><td width="128">String</td><td width="512">Group queues from separate buildings together into the same tab.</td></tr>
<tr><td width="256">BuildSpeed</td><td width="128">0.4</td><td width="128">Real Number</td><td width="512">This value is used to translate the unit cost into build time.</td></tr>
<tr><td width="256">LowPowerSlowdown</td><td width="128">3</td><td width="128">Integer</td><td width="512">The build time is multiplied with this value on low power.</td></tr>
<tr><td width="256">ReadyAudio</td><td width="128">UnitReady</td><td width="128">String</td><td width="512">Notification played when production is complete.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
<tr><td width="256">BlockedAudio</td><td width="128">NoBuild</td><td width="128">String</td><td width="512">Notification played when you can't train another unitwhen the build limit exceeded or the exit is jammed.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
<tr><td width="256">QueuedAudio</td><td width="128">Training</td><td width="128">String</td><td width="512">Notification played when user clicks on the build palette icon.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
<tr><td width="256">OnHoldAudio</td><td width="128">OnHold</td><td width="128">String</td><td width="512">Notification played when player right-clicks on the build palette icon.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
<tr><td width="256">CancelledAudio</td><td width="128">Cancelled</td><td width="128">String</td><td width="512">Notification played when player right-clicks on a build palette icon that is already on hold.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
</table>
### BaseAttackNotifier
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">NotifyInterval</td><td width="128">30</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">RadarPingColor</td><td width="128">255,255,0,0</td><td width="128">Color</td><td width="512"></td></tr>
<tr><td width="256">RadarPingDuration</td><td width="128">250</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### TechTree
### ProvidesCustomPrerequisite
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Prerequisite</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
</table>
### PlaceBuilding
### HarvesterAttackNotifier
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">NotifyInterval</td><td width="128">30</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">RadarPingColor</td><td width="128">255,255,0,0</td><td width="128">Color</td><td width="512"></td></tr>
<tr><td width="256">RadarPingDuration</td><td width="128">250</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### EjectOnDeath
Eject a ground soldier or a paratrooper while in the air.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">PilotActor</td><td width="128">E1</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">SuccessRate</td><td width="128">50</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">ChuteSound</td><td width="128">chute1.aud</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">EjectInAir</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">EjectOnGround</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### Crate
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Lifetime</td><td width="128">5</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">TerrainTypes</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### Reservable
### PaletteFromR8
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Name</td><td width="128"></td><td width="128">String</td><td width="512">Internal palette name</td></tr>
<tr><td width="256">Filename</td><td width="128"></td><td width="128">String</td><td width="512">Filename to load</td></tr>
<tr><td width="256">Offset</td><td width="128">0</td><td width="128">Int64</td><td width="512">Palette byte offset</td></tr>
<tr><td width="256">AllowModifiers</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">InvertColor</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### FogPaletteFromR8
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Name</td><td width="128"></td><td width="128">String</td><td width="512">Internal palette name</td></tr>
<tr><td width="256">Filename</td><td width="128"></td><td width="128">String</td><td width="512">Filename to load</td></tr>
<tr><td width="256">Offset</td><td width="128">0</td><td width="128">Int64</td><td width="512">Palette byte offset</td></tr>
<tr><td width="256">AllowModifiers</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">InvertColor</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### Huntable
### HackyAI
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Name</td><td width="128">Unnamed Bot</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">SquadSize</td><td width="128">8</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">AssignRolesInterval</td><td width="128">20</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">RushInterval</td><td width="128">600</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">AttackForceInterval</td><td width="128">30</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">ExcessPowerFactor</td><td width="128">1.2</td><td width="128">Real Number</td><td width="512">By what factor should power output exceed power consumption.</td></tr>
<tr><td width="256">MinimumExcessPower</td><td width="128">50</td><td width="128">Integer</td><td width="512">By what minimum amount should power output exceed power consumption.</td></tr>
<tr><td width="256">IdleBaseUnitsMaximum</td><td width="128">12</td><td width="128">Integer</td><td width="512">Only produce units as long as there are less than this amount of units idling inside the base.</td></tr>
<tr><td width="256">RushAttackScanRadius</td><td width="128">15</td><td width="128">Integer</td><td width="512">Radius in cells around enemy BaseBuilder (Construction Yard) where AI scans for targets to rush.</td></tr>
<tr><td width="256">ProtectUnitScanRadius</td><td width="128">15</td><td width="128">Integer</td><td width="512">Radius in cells around the base that should be scanned for units to be protected.</td></tr>
<tr><td width="256">RallyPointScanRadius</td><td width="128">8</td><td width="128">Integer</td><td width="512">Radius in cells around a factory scanned for rally points by the AI.</td></tr>
<tr><td width="256">RallypointTestBuilding</td><td width="128">fact</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">UnitQueues</td><td width="128">Vehicle,Infantry,Plane,Ship,Aircraft</td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">ShouldRepairBuildings</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">UnitsToBuild</td><td width="128"></td><td width="128">Dictionary<String,Real Number></td><td width="512"></td></tr>
<tr><td width="256">BuildingFractions</td><td width="128"></td><td width="128">Dictionary<String,Real Number></td><td width="512"></td></tr>
<tr><td width="256">UnitsCommonNames</td><td width="128"></td><td width="128">Dictionary<String,String[]></td><td width="512"></td></tr>
<tr><td width="256">BuildingCommonNames</td><td width="128"></td><td width="128">Dictionary<String,String[]></td><td width="512"></td></tr>
<tr><td width="256">BuildingLimits</td><td width="128"></td><td width="128">Dictionary<String,Integer></td><td width="512"></td></tr>
</table>
### AttackPlane
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">FacingTolerance</td><td width="128">1</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Armaments</td><td width="128">primary,secondary</td><td width="128">String[]</td><td width="512">Armament names</td></tr>
<tr><td width="256">Cursor</td><td width="128">attack</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">OutsideRangeCursor</td><td width="128">attackoutsiderange</td><td width="128">String</td><td width="512"></td></tr>
</table>
### Helicopter
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">IdealSeparation</td><td width="128">1706</td><td width="128">3D World Range</td><td width="512"></td></tr>
<tr><td width="256">LandWhenIdle</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">LandAltitude</td><td width="128">0</td><td width="128">3D World Range</td><td width="512"></td></tr>
<tr><td width="256">AltitudeVelocity</td><td width="128">43</td><td width="128">3D World Range</td><td width="512"></td></tr>
<tr><td width="256">CruiseAltitude</td><td width="128">1280</td><td width="128">3D World Range</td><td width="512"></td></tr>
<tr><td width="256">RepairBuildings</td><td width="128">fix</td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">RearmBuildings</td><td width="128">hpad,afld</td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">InitialFacing</td><td width="128">128</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">ROT</td><td width="128">255</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Speed</td><td width="128">1</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">LandableTerrainTypes</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### ReturnOnIdle
### FlyAwayOnIdle
### AttackHeli
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">FacingTolerance</td><td width="128">1</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Armaments</td><td width="128">primary,secondary</td><td width="128">String[]</td><td width="512">Armament names</td></tr>
<tr><td width="256">Cursor</td><td width="128">attack</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">OutsideRangeCursor</td><td width="128">attackoutsiderange</td><td width="128">String</td><td width="512"></td></tr>
</table>
### Plane
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">MaximumPitch</td><td width="128">28</td><td width="128">3D World Angle</td><td width="512"></td></tr>
<tr><td width="256">CruiseAltitude</td><td width="128">1280</td><td width="128">3D World Range</td><td width="512"></td></tr>
<tr><td width="256">RepairBuildings</td><td width="128">fix</td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">RearmBuildings</td><td width="128">hpad,afld</td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">InitialFacing</td><td width="128">128</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">ROT</td><td width="128">255</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Speed</td><td width="128">1</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">LandableTerrainTypes</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### Aircraft
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">CruiseAltitude</td><td width="128">1280</td><td width="128">3D World Range</td><td width="512"></td></tr>
<tr><td width="256">RepairBuildings</td><td width="128">fix</td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">RearmBuildings</td><td width="128">hpad,afld</td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">InitialFacing</td><td width="128">128</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">ROT</td><td width="128">255</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Speed</td><td width="128">1</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">LandableTerrainTypes</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### TargetableAircraft
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">GroundedTargetTypes</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">TargetTypes</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">RequiresForceFire</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### FallsToEarth
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Explosion</td><td width="128">UnitExplode</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Spins</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">Moves</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">Velocity</td><td width="128">43</td><td width="128">3D World Range</td><td width="512"></td></tr>
</table>
### BaseProvider
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Range</td><td width="128">10</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Cooldown</td><td width="128">0</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">InitialDelay</td><td width="128">0</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### ShakeOnDeath
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Intensity</td><td width="128">10</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### CustomBuildTimeValue
Overrides the build time calculated by actor value.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Value</td><td width="128">0</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### SoundOnDamageTransition
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">DamagedSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">DestroyedSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
</table>
### Bib
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Sequence</td><td width="128">bib</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Palette</td><td width="128">terrain</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">HasMinibib</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### LaysTerrain
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Template</td><td width="128">0</td><td width="128">UInt16</td><td width="512">The terrain template to place. If the template is PickAny, thenthe actor footprint will be filled with this tile.</td></tr>
<tr><td width="256">TerrainTypes</td><td width="128"></td><td width="128">String[]</td><td width="512">The terrain types that this template will be placed on</td></tr>
<tr><td width="256">Offset</td><td width="128">0,0</td><td width="128">2D Cell Vector</td><td width="512">Offset relative to the actor TopLeft. Not used if the template is PickAny</td></tr>
</table>
### LineBuildNode
LineBuild actors attach to LineBuildNodes.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Types</td><td width="128">wall</td><td width="128">String[]</td><td width="512">This actor is of LineBuild 'NodeType'...</td></tr>
</table>
### CanPowerDown
### PowerManager
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">AdviceInterval</td><td width="128">250</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### BuildingInfluence
### GivesBuildableArea
Remove this trait to limit base-walking by cheap or defensive buildings.
### Building
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Power</td><td width="128">0</td><td width="128">Integer</td><td width="512">If negative, it will drain power, if positive, it will provide power.</td></tr>
<tr><td width="256">TerrainTypes</td><td width="128"></td><td width="128">String[]</td><td width="512">Where you are allowed to place the building (Water, Clear, ...)</td></tr>
<tr><td width="256">Adjacent</td><td width="128">2</td><td width="128">Integer</td><td width="512">The range to the next building it can be constructed. Set it higher for walls.</td></tr>
<tr><td width="256">Footprint</td><td width="128">x</td><td width="128">String</td><td width="512">x means space it blocks, _ is a part that is passable by actors.</td></tr>
<tr><td width="256">Dimensions</td><td width="128">1,1</td><td width="128">2D Integer</td><td width="512"></td></tr>
<tr><td width="256">RequiresBaseProvider</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">AllowInvalidPlacement</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">BuildSounds</td><td width="128">placbldg.aud,build5.aud</td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">SellSounds</td><td width="128">cashturn.aud</td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### LineBuild
Place the second actor in line to build more of the same at once (used for walls).
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Range</td><td width="128">5</td><td width="128">Integer</td><td width="512">The maximum allowed length of the line.</td></tr>
<tr><td width="256">NodeTypes</td><td width="128">wall</td><td width="128">String[]</td><td width="512">LineBuildNode 'Types' to attach to.</td></tr>
</table>
### RequiresPower
### CustomSellValue
Allow a non-standard sell/repair value to avoid buy-sell exploits.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Value</td><td width="128">0</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### Wall
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">CrushClasses</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">CrushSound</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
</table>
### RepairableBuilding
Building can be repaired by the repair button.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">RepairPercent</td><td width="128">20</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">RepairInterval</td><td width="128">24</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">RepairStep</td><td width="128">7</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">IndicatorPalettePrefix</td><td width="128">player</td><td width="128">String</td><td width="512"></td></tr>
</table>
### SupportPowerCrateAction
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Proxy</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">SelectionShares</td><td width="128">10</td><td width="128">Integer</td><td width="512">Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td width="256">Effect</td><td width="128"></td><td width="128">String</td><td width="512">An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td width="256">Notification</td><td width="128"></td><td width="128">String</td><td width="512">Audio clip to play when the crate is collected.</td></tr>
<tr><td width="256">ExcludedActorTypes</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### GiveUnitCrateAction
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Unit</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Owner</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">SelectionShares</td><td width="128">10</td><td width="128">Integer</td><td width="512">Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td width="256">Effect</td><td width="128"></td><td width="128">String</td><td width="512">An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td width="256">Notification</td><td width="128"></td><td width="128">String</td><td width="512">Audio clip to play when the crate is collected.</td></tr>
<tr><td width="256">ExcludedActorTypes</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### UnitUpgradeCrateAction
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Upgrade</td><td width="128"></td><td width="128">Nullable`1</td><td width="512"></td></tr>
<tr><td width="256">Levels</td><td width="128">1</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">SelectionShares</td><td width="128">10</td><td width="128">Integer</td><td width="512">Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td width="256">Effect</td><td width="128"></td><td width="128">String</td><td width="512">An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td width="256">Notification</td><td width="128"></td><td width="128">String</td><td width="512">Audio clip to play when the crate is collected.</td></tr>
<tr><td width="256">ExcludedActorTypes</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### GiveMcvCrateAction
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">NoBaseSelectionShares</td><td width="128">1000</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Unit</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Owner</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">SelectionShares</td><td width="128">10</td><td width="128">Integer</td><td width="512">Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td width="256">Effect</td><td width="128"></td><td width="128">String</td><td width="512">An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td width="256">Notification</td><td width="128"></td><td width="128">String</td><td width="512">Audio clip to play when the crate is collected.</td></tr>
<tr><td width="256">ExcludedActorTypes</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### HealUnitsCrateAction
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">SelectionShares</td><td width="128">10</td><td width="128">Integer</td><td width="512">Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td width="256">Effect</td><td width="128"></td><td width="128">String</td><td width="512">An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td width="256">Notification</td><td width="128"></td><td width="128">String</td><td width="512">Audio clip to play when the crate is collected.</td></tr>
<tr><td width="256">ExcludedActorTypes</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### CloakCrateAction
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">SelectionShares</td><td width="128">10</td><td width="128">Integer</td><td width="512">Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td width="256">Effect</td><td width="128"></td><td width="128">String</td><td width="512">An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td width="256">Notification</td><td width="128"></td><td width="128">String</td><td width="512">Audio clip to play when the crate is collected.</td></tr>
<tr><td width="256">ExcludedActorTypes</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### GpsDot
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">String</td><td width="128">Infantry</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">IndicatorPalettePrefix</td><td width="128">player</td><td width="128">String</td><td width="512"></td></tr>
</table>
### PathFinder
### Mobile
Unit is able to move.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">TerrainSpeeds</td><td width="128"></td><td width="128">Dictionary<String,TerrainInfo></td><td width="512">Set Water: 0 for ground units and lower the value on rough terrain.</td></tr>
<tr><td width="256">Crushes</td><td width="128"></td><td width="128">String[]</td><td width="512">e.g. crate, wall, infantry</td></tr>
<tr><td width="256">WaitAverage</td><td width="128">5</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">WaitSpread</td><td width="128">2</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">InitialFacing</td><td width="128">128</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">ROT</td><td width="128">255</td><td width="128">Integer</td><td width="512">Rate of Turning</td></tr>
<tr><td width="256">Speed</td><td width="128">1</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">OnRails</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">SharesCell</td><td width="128">False</td><td width="128">Boolean</td><td width="512">Allow multiple (infantry) units in one cell.</td></tr>
</table>
### WithResources
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Sequence</td><td width="128">resources</td><td width="128">String</td><td width="512">Sequence name to use</td></tr>
</table>
### WithTurret
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Sequence</td><td width="128">turret</td><td width="128">String</td><td width="512">Sequence name to use</td></tr>
<tr><td width="256">AimSequence</td><td width="128"></td><td width="128">String</td><td width="512">Sequence name to use when prepared to fire</td></tr>
<tr><td width="256">Turret</td><td width="128">primary</td><td width="128">String</td><td width="512">Turreted 'Turret' key to display</td></tr>
<tr><td width="256">Recoils</td><td width="128">True</td><td width="128">Boolean</td><td width="512">Render recoil</td></tr>
</table>
### WithShadow
### WithBuildingPlacedAnimation
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Sequence</td><td width="128">build</td><td width="128">String</td><td width="512">Sequence name to use</td></tr>
</table>
### RenderUnitReload
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Armament</td><td width="128">primary</td><td width="128">String</td><td width="512">Armament name</td></tr>
<tr><td width="256">Image</td><td width="128"></td><td width="128">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="256">Palette</td><td width="128"></td><td width="128">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="256">PlayerPalette</td><td width="128">player</td><td width="128">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="256">Scale</td><td width="128">1</td><td width="128">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### RenderBuildingCharge
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">ChargeAudio</td><td width="128"></td><td width="128">String</td><td width="512">Sound to play when building charges.</td></tr>
<tr><td width="256">ChargeSequence</td><td width="128">active</td><td width="128">String</td><td width="512">Sequence to use for building charge animation.</td></tr>
<tr><td width="256">HasMakeAnimation</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">PauseOnLowPower</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">Image</td><td width="128"></td><td width="128">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="256">Palette</td><td width="128"></td><td width="128">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="256">PlayerPalette</td><td width="128">player</td><td width="128">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="256">Scale</td><td width="128">1</td><td width="128">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### RenderBuildingWarFactory
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">HasMakeAnimation</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">PauseOnLowPower</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">Image</td><td width="128"></td><td width="128">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="256">Palette</td><td width="128"></td><td width="128">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="256">PlayerPalette</td><td width="128">player</td><td width="128">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="256">Scale</td><td width="128">1</td><td width="128">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### WithIdleOverlay
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Sequence</td><td width="128">idle-overlay</td><td width="128">String</td><td width="512">Sequence name to use</td></tr>
<tr><td width="256">Offset</td><td width="128">0,0,0</td><td width="128">3D World Vector</td><td width="512">Position relative to body</td></tr>
<tr><td width="256">PauseOnLowPower</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### RenderUnit
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Image</td><td width="128"></td><td width="128">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="256">Palette</td><td width="128"></td><td width="128">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="256">PlayerPalette</td><td width="128">player</td><td width="128">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="256">Scale</td><td width="128">1</td><td width="128">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### RenderBuildingSilo
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">HasMakeAnimation</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">PauseOnLowPower</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">Image</td><td width="128"></td><td width="128">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="256">Palette</td><td width="128"></td><td width="128">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="256">PlayerPalette</td><td width="128">player</td><td width="128">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="256">Scale</td><td width="128">1</td><td width="128">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### RenderBuildingWall
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Type</td><td width="128">wall</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Sequence</td><td width="128">idle</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">HasMakeAnimation</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">PauseOnLowPower</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">Image</td><td width="128"></td><td width="128">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="256">Palette</td><td width="128"></td><td width="128">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="256">PlayerPalette</td><td width="128">player</td><td width="128">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="256">Scale</td><td width="128">1</td><td width="128">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### RenderInfantryPanic
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">MinIdleWaitTicks</td><td width="128">30</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">MaxIdleWaitTicks</td><td width="128">110</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">IdleAnimations</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">StandAnimations</td><td width="128">stand</td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">Image</td><td width="128"></td><td width="128">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="256">Palette</td><td width="128"></td><td width="128">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="256">PlayerPalette</td><td width="128">player</td><td width="128">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="256">Scale</td><td width="128">1</td><td width="128">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### RenderHarvester
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">ImagesByFullness</td><td width="128">harv</td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">Image</td><td width="128"></td><td width="128">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="256">Palette</td><td width="128"></td><td width="128">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="256">PlayerPalette</td><td width="128">player</td><td width="128">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="256">Scale</td><td width="128">1</td><td width="128">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### WithMuzzleFlash
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">IgnoreOffset</td><td width="128">False</td><td width="128">Boolean</td><td width="512">Ignore the weapon position, and always draw relative to the center of the actor</td></tr>
</table>
### RenderNameTag
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">MaxLength</td><td width="128">10</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### WithCrateBody
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Images</td><td width="128">crate</td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">XmasImages</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### WithHarvestAnimation
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Sequence</td><td width="128">harvest</td><td width="128">String</td><td width="512">Sequence name to use</td></tr>
<tr><td width="256">Offset</td><td width="128">0,0,0</td><td width="128">3D World Vector</td><td width="512">Position relative to body</td></tr>
</table>
### RenderLandingCraft
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">OpenTerrainTypes</td><td width="128">Clear</td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">OpenAnim</td><td width="128">open</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">UnloadAnim</td><td width="128">unload</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Image</td><td width="128"></td><td width="128">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="256">Palette</td><td width="128"></td><td width="128">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="256">PlayerPalette</td><td width="128">player</td><td width="128">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="256">Scale</td><td width="128">1</td><td width="128">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### RenderDisguise
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">MinIdleWaitTicks</td><td width="128">30</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">MaxIdleWaitTicks</td><td width="128">110</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">IdleAnimations</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">StandAnimations</td><td width="128">stand</td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">Image</td><td width="128"></td><td width="128">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="256">Palette</td><td width="128"></td><td width="128">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="256">PlayerPalette</td><td width="128">player</td><td width="128">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="256">Scale</td><td width="128">1</td><td width="128">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### WithVoxelTurret
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Sequence</td><td width="128">turret</td><td width="128">String</td><td width="512">Voxel sequence name to use</td></tr>
<tr><td width="256">Turret</td><td width="128">primary</td><td width="128">String</td><td width="512">Turreted 'Turret' key to display</td></tr>
</table>
### WithBuildingExplosion
### RenderFlare
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Image</td><td width="128"></td><td width="128">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="256">Palette</td><td width="128"></td><td width="128">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="256">PlayerPalette</td><td width="128">player</td><td width="128">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="256">Scale</td><td width="128">1</td><td width="128">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### RenderEditorOnly
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Image</td><td width="128"></td><td width="128">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="256">Palette</td><td width="128"></td><td width="128">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="256">PlayerPalette</td><td width="128">player</td><td width="128">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="256">Scale</td><td width="128">1</td><td width="128">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### WithVoxelWalkerBody
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">TickRate</td><td width="128">5</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### RenderBuilding
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">HasMakeAnimation</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">PauseOnLowPower</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">Image</td><td width="128"></td><td width="128">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="256">Palette</td><td width="128"></td><td width="128">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="256">PlayerPalette</td><td width="128">player</td><td width="128">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="256">Scale</td><td width="128">1</td><td width="128">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### WithVoxelBody
### WithVoxelBarrel
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Sequence</td><td width="128">barrel</td><td width="128">String</td><td width="512">Voxel sequence name to use</td></tr>
<tr><td width="256">Armament</td><td width="128">primary</td><td width="128">String</td><td width="512">Armament to use for recoil</td></tr>
<tr><td width="256">LocalOffset</td><td width="128">0,0,0</td><td width="128">3D World Vector</td><td width="512">Visual offset</td></tr>
</table>
### WithRotor
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Sequence</td><td width="128">rotor</td><td width="128">String</td><td width="512">Sequence name to use when flying</td></tr>
<tr><td width="256">GroundSequence</td><td width="128">slow-rotor</td><td width="128">String</td><td width="512">Sequence name to use when landed</td></tr>
<tr><td width="256">Offset</td><td width="128">0,0,0</td><td width="128">3D World Vector</td><td width="512">Position relative to body</td></tr>
<tr><td width="256">Id</td><td width="128">rotor</td><td width="128">String</td><td width="512"></td></tr>
</table>
### RenderInfantry
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">MinIdleWaitTicks</td><td width="128">30</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">MaxIdleWaitTicks</td><td width="128">110</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">IdleAnimations</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">StandAnimations</td><td width="128">stand</td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">Image</td><td width="128"></td><td width="128">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="256">Palette</td><td width="128"></td><td width="128">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="256">PlayerPalette</td><td width="128">player</td><td width="128">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="256">Scale</td><td width="128">1</td><td width="128">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### RenderBuildingTurreted
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">HasMakeAnimation</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">PauseOnLowPower</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">Image</td><td width="128"></td><td width="128">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="256">Palette</td><td width="128"></td><td width="128">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="256">PlayerPalette</td><td width="128">player</td><td width="128">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="256">Scale</td><td width="128">1</td><td width="128">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### WithSmoke
### RenderVoxels
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Image</td><td width="128"></td><td width="128">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="256">Palette</td><td width="128"></td><td width="128">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="256">PlayerPalette</td><td width="128">player</td><td width="128">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="256">NormalsPalette</td><td width="128">normals</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Scale</td><td width="128">10</td><td width="128">Real Number</td><td width="512">Change the image size.</td></tr>
<tr><td width="256">LightPitch</td><td width="128">142</td><td width="128">3D World Angle</td><td width="512"></td></tr>
<tr><td width="256">LightYaw</td><td width="128">682</td><td width="128">3D World Angle</td><td width="512"></td></tr>
<tr><td width="256">LightAmbientColor</td><td width="128">0,6,0,6,0,6</td><td width="128">Single[]</td><td width="512"></td></tr>
<tr><td width="256">LightDiffuseColor</td><td width="128">0,4,0,4,0,4</td><td width="128">Single[]</td><td width="512"></td></tr>
</table>
### RenderGunboat
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Turret</td><td width="128">primary</td><td width="128">String</td><td width="512">Turreted 'Turret' key to display</td></tr>
<tr><td width="256">Image</td><td width="128"></td><td width="128">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="256">Palette</td><td width="128"></td><td width="128">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="256">PlayerPalette</td><td width="128">player</td><td width="128">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="256">Scale</td><td width="128">1</td><td width="128">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### WithProductionOverlay
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Sequence</td><td width="128">production-overlay</td><td width="128">String</td><td width="512">Sequence name to use</td></tr>
<tr><td width="256">Offset</td><td width="128">0,0,0</td><td width="128">3D World Vector</td><td width="512">Position relative to body</td></tr>
</table>
### WithCrumbleOverlay
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Sequence</td><td width="128">crumble-overlay</td><td width="128">String</td><td width="512">Sequence name to use</td></tr>
</table>
### WithBuildingPlacedOverlay
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Sequence</td><td width="128">crane-overlay</td><td width="128">String</td><td width="512">Sequence name to use</td></tr>
<tr><td width="256">Offset</td><td width="128">0,0,0</td><td width="128">3D World Vector</td><td width="512">Position relative to body</td></tr>
</table>
### LuaScriptInterface
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">LuaScripts</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### LuaScriptEvents
### EditorAppearance
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">RelativeToTopLeft</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">UseTerrainPalette</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### Selectable
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Selectable</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">Priority</td><td width="128">10</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Bounds</td><td width="128"></td><td width="128">Int32[]</td><td width="512"></td></tr>
<tr><td width="256">Voice</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
</table>
### ResourceLayer
### ResourceType
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">EditorSprite</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Variants</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">Palette</td><td width="128">terrain</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">ResourceType</td><td width="128">1</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">ValuePerUnit</td><td width="128">0</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">MaxDensity</td><td width="128">10</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Name</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">TerrainType</td><td width="128">Ore</td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">AllowedTerrainTypes</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">AllowUnderActors</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">PipColor</td><td width="128">Yellow</td><td width="128">PipType</td><td width="512"></td></tr>
</table>
### ScreenShaker
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">MinMultiplier</td><td width="128">(-3,-3)</td><td width="128">2D Real Number</td><td width="512"></td></tr>
<tr><td width="256">MaxMultiplier</td><td width="128">(3,3)</td><td width="128">2D Real Number</td><td width="512"></td></tr>
</table>
### ActorMap
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">BinSize</td><td width="128">10</td><td width="128">Integer</td><td width="512">Size of partition bins (cells)</td></tr>
</table>
### Country
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Name</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Race</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
<tr><td width="256">Selectable</td><td width="128">True</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### ScreenMap
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">BinSize</td><td width="128">250</td><td width="128">Integer</td><td width="512">Size of partition bins (world pixels)</td></tr>
</table>
### Shroud
### CreatesShroud
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Range</td><td width="128">0</td><td width="128">3D World Range</td><td width="512"></td></tr>
</table>
### DebugPauseState
### DrawLineToTarget
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Ticks</td><td width="128">60</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### RejectsOrders
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Except</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### RenderSprites
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Image</td><td width="128"></td><td width="128">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="256">Palette</td><td width="128"></td><td width="128">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="256">PlayerPalette</td><td width="128">player</td><td width="128">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="256">Scale</td><td width="128">1</td><td width="128">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### RenderSimple
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Image</td><td width="128"></td><td width="128">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="256">Palette</td><td width="128"></td><td width="128">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="256">PlayerPalette</td><td width="128">player</td><td width="128">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="256">Scale</td><td width="128">1</td><td width="128">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### EditorTilesetFilter
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">RequireTilesets</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
<tr><td width="256">ExcludeTilesets</td><td width="128"></td><td width="128">String[]</td><td width="512"></td></tr>
</table>
### RevealsShroud
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Range</td><td width="128">0</td><td width="128">3D World Range</td><td width="512"></td></tr>
</table>
### Health
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">HP</td><td width="128">0</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">Radius</td><td width="128">426</td><td width="128">3D World Range</td><td width="512">Physical size of the unit used for damage calculations.  Impacts within this radius apply full damage</td></tr>
</table>
### Armor
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Type</td><td width="128"></td><td width="128">String</td><td width="512"></td></tr>
</table>
### SelectionDecorations
### BodyOrientation
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">QuantizedFacings</td><td width="128">-1</td><td width="128">Integer</td><td width="512">Number of facings for gameplay calculations. -1 indiciates auto-detection from sequence</td></tr>
<tr><td width="256">CameraPitch</td><td width="128">113</td><td width="128">3D World Angle</td><td width="512">Camera pitch for rotation calculations</td></tr>
</table>
### PlayerResources
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">SelectableCash</td><td width="128">2500,5000,10000,20000</td><td width="128">Int32[]</td><td width="512"></td></tr>
<tr><td width="256">DefaultCash</td><td width="128">5000</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">AdviceInterval</td><td width="128">250</td><td width="128">Integer</td><td width="512"></td></tr>
</table>
### PlayerColorPalette
Add this to the Player actor definition.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">BasePalette</td><td width="128"></td><td width="128">String</td><td width="512">The name of the palette to base off.</td></tr>
<tr><td width="256">BaseName</td><td width="128">player</td><td width="128">String</td><td width="512">The prefix for the resulting player palettes</td></tr>
<tr><td width="256">RemapIndex</td><td width="128"></td><td width="128">Int32[]</td><td width="512">Remap these indices to player colors.</td></tr>
<tr><td width="256">Ramp</td><td width="128">0.05</td><td width="128">Real Number</td><td width="512">Luminosity range to span.</td></tr>
<tr><td width="256">AllowModifiers</td><td width="128">True</td><td width="128">Boolean</td><td width="512">Allow palette modifiers to change the palette.</td></tr>
</table>
### PlayerHighlightPalette
Add this to the Player actor definition.
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">BaseName</td><td width="128">highlight</td><td width="128">String</td><td width="512">The prefix for the resulting player palettes</td></tr>
</table>
### FrozenActorLayer
### DeveloperMode
<table align="center" width="1024">
<tr><th width="256">Property</th><th width="128">Default Value</th><th width="128">Type</th><th width="512">Description</th></tr>
<tr><td width="256">Cash</td><td width="128">20000</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">ResourceGrowth</td><td width="128">100</td><td width="128">Integer</td><td width="512"></td></tr>
<tr><td width="256">FastBuild</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">FastCharge</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">DisableShroud</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">PathDebug</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">UnlimitedPower</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">BuildAnywhere</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">ShowCombatGeometry</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
<tr><td width="256">ShowDebugGeometry</td><td width="128">False</td><td width="128">Boolean</td><td width="512"></td></tr>
</table>
### ValidateOrder
### D2kResourceLayer
