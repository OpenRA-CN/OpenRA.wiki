This documentation is aimed at modders. It displays all traits with default values and developer commentary. Please do not edit it directly, but add new `[Desc("String")]` tags to the source code. This file has been automatically generated for version {DEV_VERSION} of OpenRA.
### DeadBuildingState
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">LingerTime</td><td width="156">20</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### IonCannonPower
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">CameraActor</td><td width="156"></td><td width="156">String</td><td width="512">Actor to spawn when the attack starts</td></tr>
<tr><td width="200">CameraRemoveDelay</td><td width="156">25</td><td width="156">Integer</td><td width="512">Amount of time to keep the camera alive</td></tr>
<tr><td width="200">ChargeTime</td><td width="156">0</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Icon</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Description</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">LongDesc</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">AllowMultiple</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">OneShot</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">BeginChargeSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">EndChargeSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">SelectTargetSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">InsufficientPowerSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">LaunchSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">IncomingSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">DisplayTimer</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">DisplayBeacon</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">BeaconDuration</td><td width="156">250</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">BeaconPalettePrefix</td><td width="156">player</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">BeaconPoster</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">BeaconPosterPalette</td><td width="156">chrome</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">DisplayRadarPing</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">OrderName</td><td width="156">IonCannonPowerInfoOrder</td><td width="156">String</td><td width="512"></td></tr>
</table>
### PoisonedByTiberium
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Weapon</td><td width="156">Tiberium</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Resources</td><td width="156">Tiberium,BlueTiberium</td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### ProductionAirdrop
Deliver the unit in production via skylift.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">ReadyAudio</td><td width="156">Reinforce</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">ActorType</td><td width="156">c17</td><td width="156">String</td><td width="512">Cargo aircraft used.</td></tr>
<tr><td width="200">Produces</td><td width="156"></td><td width="156">Multiple String</td><td width="512">e.g. Infantry, Vehicles, Aircraft, Buildings</td></tr>
</table>
### WithCargo
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">LocalOffset</td><td width="156"></td><td width="156">Multiple 3D World Range</td><td width="512">Cargo position relative to turret or body. (forward, right, up) triples</td></tr>
<tr><td width="200">DisplayTypes</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### SpawnViceroid
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">ViceroidActor</td><td width="156">vice</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Probability</td><td width="156">10</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Owner</td><td width="156">Creeps</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">InfDeath</td><td width="156">6</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### TiberiumRefinery
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">DockOffset</td><td width="156">1,2</td><td width="156">2D Integer</td><td width="512"></td></tr>
<tr><td width="200">ShowTicks</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">TickLifetime</td><td width="156">30</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">TickVelocity</td><td width="156">2</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">TickRate</td><td width="156">10</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">DockAngle</td><td width="156">64</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### WithFire
### WithRoof
### DamagedWithoutFoundation
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Weapon</td><td width="156">weathering</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">SafeTerrain</td><td width="156">Concrete</td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">DamageThreshold</td><td width="156">50</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### ProductionQueueFromSelection
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">ProductionTabsWidget</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
</table>
### ThrowsShrapnel
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Weapons</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">Pieces</td><td width="156">3,10</td><td width="156">Multiple Integer</td><td width="512"></td></tr>
<tr><td width="200">Range</td><td width="156">2048,5120</td><td width="156">Multiple 3D World Range</td><td width="512"></td></tr>
</table>
### AcceptsSupplies
Tag trait for SupplyTruck: actors.
### ActorLostNotification
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Notification</td><td width="156">UnitLost</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">NotifyAll</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### PlaceBeacon
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Duration</td><td width="156">750</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">NotificationType</td><td width="156">Sounds</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Notification</td><td width="156">Beacon</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">PalettePrefix</td><td width="156">player</td><td width="156">String</td><td width="512"></td></tr>
</table>
### MenuPaletteEffect
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">FadeLength</td><td width="156">10</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### EjectOnDeath
Eject a ground soldier or a paratrooper while in the air.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">PilotActor</td><td width="156">E1</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">SuccessRate</td><td width="156">50</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">ChuteSound</td><td width="156">chute1.aud</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">EjectInAir</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">EjectOnGround</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### AnnounceOnBuild
### AnnounceOnKill
### AppearsOnRadar
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">UseLocation</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### AttackMove
### AttackFrontal
Unit got to face the target
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">FacingTolerance</td><td width="156">1</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Armaments</td><td width="156">primary,secondary</td><td width="156">Multiple String</td><td width="512">Armament names</td></tr>
<tr><td width="200">Cursor</td><td width="156">attack</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">OutsideRangeCursor</td><td width="156">attackoutsiderange</td><td width="156">String</td><td width="512"></td></tr>
</table>
### AttackLeap
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Speed</td><td width="156">426</td><td width="156">3D World Range</td><td width="512">Leap speed (in units/tick).</td></tr>
<tr><td width="200">Angle</td><td width="156">56</td><td width="156">3D World Angle</td><td width="512"></td></tr>
<tr><td width="200">FacingTolerance</td><td width="156">1</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Armaments</td><td width="156">primary,secondary</td><td width="156">Multiple String</td><td width="512">Armament names</td></tr>
<tr><td width="200">Cursor</td><td width="156">attack</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">OutsideRangeCursor</td><td width="156">attackoutsiderange</td><td width="156">String</td><td width="512"></td></tr>
</table>
### AttackLoyalty
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">FacingTolerance</td><td width="156">1</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Armaments</td><td width="156">primary,secondary</td><td width="156">Multiple String</td><td width="512">Armament names</td></tr>
<tr><td width="200">Cursor</td><td width="156">attack</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">OutsideRangeCursor</td><td width="156">attackoutsiderange</td><td width="156">String</td><td width="512"></td></tr>
</table>
### AttackMedic
Give the unit a "heal-weapon" that attacks friendly targets if they are damaged.
It conflicts with any other weapon or Attack*: trait because it will hurt friendlies during the
heal process then. It also won't work with buildings (use RepairsUnits: for them)
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">FacingTolerance</td><td width="156">1</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Armaments</td><td width="156">primary,secondary</td><td width="156">Multiple String</td><td width="512">Armament names</td></tr>
<tr><td width="200">Cursor</td><td width="156">attack</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">OutsideRangeCursor</td><td width="156">attackoutsiderange</td><td width="156">String</td><td width="512"></td></tr>
</table>
### AttackOmni
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Armaments</td><td width="156">primary,secondary</td><td width="156">Multiple String</td><td width="512">Armament names</td></tr>
<tr><td width="200">Cursor</td><td width="156">attack</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">OutsideRangeCursor</td><td width="156">attackoutsiderange</td><td width="156">String</td><td width="512"></td></tr>
</table>
### AttackPopupTurreted
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">CloseDelay</td><td width="156">125</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">DefaultFacing</td><td width="156">0</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">ClosedDamageMultiplier</td><td width="156">0.5</td><td width="156">Real Number</td><td width="512"></td></tr>
<tr><td width="200">Armaments</td><td width="156">primary,secondary</td><td width="156">Multiple String</td><td width="512">Armament names</td></tr>
<tr><td width="200">Cursor</td><td width="156">attack</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">OutsideRangeCursor</td><td width="156">attackoutsiderange</td><td width="156">String</td><td width="512"></td></tr>
</table>
### AttackCharge
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">MaxCharges</td><td width="156">1</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">ReloadTime</td><td width="156">120</td><td width="156">Integer</td><td width="512">Reload time (for all charges).</td></tr>
<tr><td width="200">InitialChargeDelay</td><td width="156">22</td><td width="156">Integer</td><td width="512">Delay for first charge. Needs to match FireDelay for Obelisk.</td></tr>
<tr><td width="200">ChargeDelay</td><td width="156">3</td><td width="156">Integer</td><td width="512">Delay for additional charges if MaxCharge is larger than 1.</td></tr>
<tr><td width="200">Armaments</td><td width="156">primary,secondary</td><td width="156">Multiple String</td><td width="512">Armament names</td></tr>
<tr><td width="200">Cursor</td><td width="156">attack</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">OutsideRangeCursor</td><td width="156">attackoutsiderange</td><td width="156">String</td><td width="512"></td></tr>
</table>
### AttackTurreted
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Armaments</td><td width="156">primary,secondary</td><td width="156">Multiple String</td><td width="512">Armament names</td></tr>
<tr><td width="200">Cursor</td><td width="156">attack</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">OutsideRangeCursor</td><td width="156">attackoutsiderange</td><td width="156">String</td><td width="512"></td></tr>
</table>
### AttackWander
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">MoveRadius</td><td width="156">4</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### AutoHeal
Used together with AttackMedic: to make the healer do it's job automatically to nearby units.
### AutoTarget
The actor will automatically engage the enemy when it is in range.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">AllowMovement</td><td width="156">True</td><td width="156">Boolean</td><td width="512">It will try to hunt down the enemy if it is not set to defend.</td></tr>
<tr><td width="200">ScanRadius</td><td width="156">-1</td><td width="156">Integer</td><td width="512">Set to a value >1 to override weapons maximum range for this.</td></tr>
<tr><td width="200">InitialStance</td><td width="156">AttackAnything</td><td width="156">UnitStance</td><td width="512"></td></tr>
<tr><td width="200">MinimumScanTimeInterval</td><td width="156">3</td><td width="156">Integer</td><td width="512">Ticks to wait until next AutoTarget: attempt.</td></tr>
<tr><td width="200">MaximumScanTimeInterval</td><td width="156">8</td><td width="156">Integer</td><td width="512">Ticks to wait until next AutoTarget: attempt.</td></tr>
<tr><td width="200">TargetWhenIdle</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">TargetWhenDamaged</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">EnableStances</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### AutoTargetIgnore
Will not get automatically targeted by enemy (like walls)
### BaseBuilding
Tag trait for construction yard and MCVs. Used by the cycle bases hotkey to identify actors.
### BelowUnits
### Bridge
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Long</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">RepairPropagationDelay</td><td width="156">20</td><td width="156">Integer</td><td width="512">Delay (in ticks) between repairing adjacent spans in long bridges</td></tr>
<tr><td width="200">Template</td><td width="156">0</td><td width="156">UInt16</td><td width="512"></td></tr>
<tr><td width="200">DamagedTemplate</td><td width="156">0</td><td width="156">UInt16</td><td width="512"></td></tr>
<tr><td width="200">DestroyedTemplate</td><td width="156">0</td><td width="156">UInt16</td><td width="512"></td></tr>
<tr><td width="200">DestroyedPlusNorthTemplate</td><td width="156">0</td><td width="156">UInt16</td><td width="512"></td></tr>
<tr><td width="200">DestroyedPlusSouthTemplate</td><td width="156">0</td><td width="156">UInt16</td><td width="512"></td></tr>
<tr><td width="200">DestroyedPlusBothTemplate</td><td width="156">0</td><td width="156">UInt16</td><td width="512"></td></tr>
<tr><td width="200">ShorePieces</td><td width="156">br1,br2</td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">NorthOffset</td><td width="156"></td><td width="156">Multiple Integer</td><td width="512"></td></tr>
<tr><td width="200">SouthOffset</td><td width="156"></td><td width="156">Multiple Integer</td><td width="512"></td></tr>
</table>
### BridgeLayer
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Bridges</td><td width="156">bridge1,bridge2</td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### Buildable
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Prerequisites</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">Owner</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">Queue</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Hidden</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">BuildLimit</td><td width="156">0</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">BuildPaletteOrder</td><td width="156">9999</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Hotkey</td><td width="156">UNKNOWN None</td><td width="156">Hotkey</td><td width="512"></td></tr>
</table>
### CaptureNotification
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Notification</td><td width="156">BuildingCaptured</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">NewOwnerVoice</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### Burns
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Anim</td><td width="156">1</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Damage</td><td width="156">1</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Interval</td><td width="156">8</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### C4Demolition
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">C4Delay</td><td width="156">45</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### ExternalCapturable
This actor can be captured by a unit with ExternalCaptures: trait.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Type</td><td width="156">building</td><td width="156">String</td><td width="512">Type of actor (the ExternalCaptures: trait defines what Types it can capture).</td></tr>
<tr><td width="200">AllowAllies</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">AllowNeutral</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">AllowEnemies</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">CaptureCompleteTime</td><td width="156">15</td><td width="156">Integer</td><td width="512">Seconds it takes to change the owner.You might want to add a ExternalCapturableBar: trait, too.</td></tr>
</table>
### ExternalCapturableBar
Visualize the remaining CaptureCompleteTime from ExternalCapturable: trait.
### Capturable
This actor can be captured by a unit with Captures: trait.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Type</td><td width="156">building</td><td width="156">String</td><td width="512">Type of actor (the Captures: trait defines what Types it can capture).</td></tr>
<tr><td width="200">AllowAllies</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">AllowNeutral</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">AllowEnemies</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">CaptureThreshold</td><td width="156">0.5</td><td width="156">Real Number</td><td width="512">Health percentage the target must be at (or below) before it can be captured.</td></tr>
<tr><td width="200">CancelActivity</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### ExternalCaptures
This actor can capture other actors which have the ExternalCapturable: trait.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">CaptureTypes</td><td width="156">building</td><td width="156">Multiple String</td><td width="512">Types of actors that it can capture, as long as the type also exists in the ExternalCapturable Type: trait.</td></tr>
<tr><td width="200">ConsumeActor</td><td width="156">False</td><td width="156">Boolean</td><td width="512">Destroy the unit after capturing.</td></tr>
</table>
### Cargo
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">MaxWeight</td><td width="156">0</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">PipCount</td><td width="156">0</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Types</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">InitialUnits</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### CashTrickler
Lets the actor generate cash in a set periodic time.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Period</td><td width="156">50</td><td width="156">Integer</td><td width="512">Number of ticks to wait between giving money.</td></tr>
<tr><td width="200">Amount</td><td width="156">15</td><td width="156">Integer</td><td width="512">Amount of money to give each time.</td></tr>
<tr><td width="200">ShowTicks</td><td width="156">True</td><td width="156">Boolean</td><td width="512">Whether to show the cash tick indicators (+$15 rising from actor).</td></tr>
<tr><td width="200">CaptureAmount</td><td width="156">0</td><td width="156">Integer</td><td width="512">Amount of money awarded for capturing the actor.</td></tr>
</table>
### ChronoshiftPaletteEffect
### Chronoshiftable
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">ExplodeInstead</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">ChronoshiftSound</td><td width="156">chrono2.aud</td><td width="156">String</td><td width="512"></td></tr>
</table>
### Cloak
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">InitialDelay</td><td width="156">10</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">CloakDelay</td><td width="156">30</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">UncloakOnMove</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">UncloakOnUnload</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">RequiresCrate</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">CloakSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">UncloakSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Palette</td><td width="156">cloak</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">CloakTypes</td><td width="156">Cloak</td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### ConquestVictoryConditions
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">NotificationDelay</td><td width="156">1500</td><td width="156">Integer</td><td width="512">Milliseconds</td></tr>
</table>
### MustBeDestroyed
Tag trait for things that must be destroyed for a short game to end.
### ConquestObjectivesPanel
Provides game mode information for players/observers.
Goes on WorldActor - observers don't have a player it can live on.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">ObjectivesPanel</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
</table>
### ContainsCrate
### Crate
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Lifetime</td><td width="156">5</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">TerrainTypes</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### CrateAction
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">SelectionShares</td><td width="156">10</td><td width="156">Integer</td><td width="512">Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td width="200">Effect</td><td width="156"></td><td width="156">String</td><td width="512">An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td width="200">Notification</td><td width="156"></td><td width="156">String</td><td width="512">Audio clip to play when the crate is collected.</td></tr>
<tr><td width="200">ExcludedActorTypes</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### CrateSpawner
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Minimum</td><td width="156">1</td><td width="156">Integer</td><td width="512">Minimum number of crates</td></tr>
<tr><td width="200">Maximum</td><td width="156">255</td><td width="156">Integer</td><td width="512">Maximum number of crates</td></tr>
<tr><td width="200">SpawnInterval</td><td width="156">180</td><td width="156">Integer</td><td width="512">Average time (seconds) between crate spawn</td></tr>
<tr><td width="200">ValidGround</td><td width="156">Clear,Rough,Road,Ore,Beach</td><td width="156">Multiple String</td><td width="512">Which terrain types can we drop on?</td></tr>
<tr><td width="200">ValidWater</td><td width="156">Water</td><td width="156">Multiple String</td><td width="512">Which terrain types count as water?</td></tr>
<tr><td width="200">WaterChance</td><td width="156">0.2</td><td width="156">Real Number</td><td width="512">Chance of generating a water crate instead of a land crate</td></tr>
<tr><td width="200">DeliveryAircraft</td><td width="156"></td><td width="156">String</td><td width="512">If a DeliveryAircraft: is specified, then this actor will deliver crates</td></tr>
<tr><td width="200">CrateActors</td><td width="156">crate</td><td width="156">Multiple String</td><td width="512">Crate actors to drop</td></tr>
<tr><td width="200">CrateActorShares</td><td width="156">10</td><td width="156">Multiple Integer</td><td width="512">Chance of each crate actor spawning</td></tr>
</table>
### ExplodeCrateAction
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Weapon</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">SelectionShares</td><td width="156">10</td><td width="156">Integer</td><td width="512">Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td width="200">Effect</td><td width="156"></td><td width="156">String</td><td width="512">An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td width="200">Notification</td><td width="156"></td><td width="156">String</td><td width="512">Audio clip to play when the crate is collected.</td></tr>
<tr><td width="200">ExcludedActorTypes</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### GiveCashCrateAction
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Amount</td><td width="156">2000</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">UseCashTick</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">SelectionShares</td><td width="156">10</td><td width="156">Integer</td><td width="512">Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td width="200">Effect</td><td width="156"></td><td width="156">String</td><td width="512">An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td width="200">Notification</td><td width="156"></td><td width="156">String</td><td width="512">Audio clip to play when the crate is collected.</td></tr>
<tr><td width="200">ExcludedActorTypes</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### HideMapCrateAction
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">SelectionShares</td><td width="156">10</td><td width="156">Integer</td><td width="512">Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td width="200">Effect</td><td width="156"></td><td width="156">String</td><td width="512">An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td width="200">Notification</td><td width="156"></td><td width="156">String</td><td width="512">Audio clip to play when the crate is collected.</td></tr>
<tr><td width="200">ExcludedActorTypes</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### LevelUpCrateAction
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Levels</td><td width="156">1</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">SelectionShares</td><td width="156">10</td><td width="156">Integer</td><td width="512">Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td width="200">Effect</td><td width="156"></td><td width="156">String</td><td width="512">An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td width="200">Notification</td><td width="156"></td><td width="156">String</td><td width="512">Audio clip to play when the crate is collected.</td></tr>
<tr><td width="200">ExcludedActorTypes</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### RevealMapCrateAction
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">IncludeAllies</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">SelectionShares</td><td width="156">10</td><td width="156">Integer</td><td width="512">Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td width="200">Effect</td><td width="156"></td><td width="156">String</td><td width="512">An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td width="200">Notification</td><td width="156"></td><td width="156">String</td><td width="512">Audio clip to play when the crate is collected.</td></tr>
<tr><td width="200">ExcludedActorTypes</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### CreateMPPlayers
### CrushableInfantry
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">CrushSound</td><td width="156">squish2.aud</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">CorpseSequence</td><td width="156">die-crushed</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">CrushClasses</td><td width="156">infantry</td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">WarnProbability</td><td width="156">75</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### DemoTruck
### DetectCloaked
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">CloakTypes</td><td width="156">Cloak</td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">Range</td><td width="156">5</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### Contrail
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Offset</td><td width="156">0,0,0</td><td width="156">3D World Vector</td><td width="512">Position relative to body</td></tr>
<tr><td width="200">TrailLength</td><td width="156">25</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Color</td><td width="156">255,255,255,255</td><td width="156">Color</td><td width="512"></td></tr>
<tr><td width="200">UsePlayerColor</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### EmitCargoOnSell
### EmitInfantryOnSell
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">ValuePercent</td><td width="156">40</td><td width="156">Real Number</td><td width="512"></td></tr>
<tr><td width="200">MinHpPercent</td><td width="156">30</td><td width="156">Real Number</td><td width="512"></td></tr>
<tr><td width="200">ActorTypes</td><td width="156">e1</td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### EngineerRepair
### EngineerRepairable
### Explodes
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Weapon</td><td width="156">UnitExplode</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">EmptyWeapon</td><td width="156">UnitExplode</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Chance</td><td width="156">100</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">InfDeath</td><td width="156"></td><td width="156">Multiple Integer</td><td width="512"></td></tr>
</table>
### Fake
### FreeActor
Player recives a unit for free once the building is placed. This also works for structures.
If you want more than one unit to appear copy this section and assign IDs like FreeActor@2, ...
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Actor</td><td width="156"></td><td width="156">String</td><td width="512">Name of actor (use HARV if this trait is for refineries)</td></tr>
<tr><td width="200">InitialActivity</td><td width="156"></td><td width="156">String</td><td width="512">What the unit should start doing. Warning: If this is not a harvesterit will break if you use FindResources.</td></tr>
<tr><td width="200">SpawnOffset</td><td width="156">0,0</td><td width="156">2D Integer</td><td width="512">Offset relative to structure-center in 2D (e.g. 1, 2)</td></tr>
<tr><td width="200">Facing</td><td width="156">0</td><td width="156">Integer</td><td width="512">Which direction the unit should face.</td></tr>
</table>
### GainsExperience
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">CostThreshold</td><td width="156">2,4,8,16</td><td width="156">Multiple Real Number</td><td width="512">XP requirements for each level, as multiples of our own cost.</td></tr>
<tr><td width="200">FirepowerModifier</td><td width="156">1,1,1,15,1,2,1,5</td><td width="156">Multiple Real Number</td><td width="512"></td></tr>
<tr><td width="200">ArmorModifier</td><td width="156">1,1,1,2,1,3,1,5</td><td width="156">Multiple Real Number</td><td width="512"></td></tr>
<tr><td width="200">SpeedModifier</td><td width="156">1,1,1,15,1,2,1,5</td><td width="156">Multiple Real Number</td><td width="512"></td></tr>
</table>
### GainsUnitUpgrades
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">FirepowerMaxLevel</td><td width="156">15</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">FirepowerModifier</td><td width="156">0.2</td><td width="156">Real Number</td><td width="512"></td></tr>
<tr><td width="200">ArmorMaxLevel</td><td width="156">15</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">ArmorModifier</td><td width="156">0.2</td><td width="156">Real Number</td><td width="512"></td></tr>
<tr><td width="200">SpeedMaxLevel</td><td width="156">15</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">SpeedModifier</td><td width="156">0,2</td><td width="156">Real Number</td><td width="512"></td></tr>
</table>
### GivesBounty
You get money for playing this actor.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Percentage</td><td width="156">10</td><td width="156">Integer</td><td width="512">Calculated by Cost or CustomSellValue so they have to be set to avoid crashes.</td></tr>
<tr><td width="200">LevelMod</td><td width="156">125</td><td width="156">Integer</td><td width="512">Higher ranked units give higher bounties.</td></tr>
<tr><td width="200">Stances</td><td width="156">Neutral,Enemy</td><td width="156">Multiple Stance</td><td width="512">Destroying creeps and enemies is rewarded.</td></tr>
</table>
### GivesExperience
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Experience</td><td width="156">-1</td><td width="156">Integer</td><td width="512">If -1, use the value of the unit cost.</td></tr>
</table>
### Guard
### Guardable
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Range</td><td width="156">2</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### Harvester
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">DeliveryBuildings</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">Capacity</td><td width="156">28</td><td width="156">Integer</td><td width="512">How much resources it can carry.</td></tr>
<tr><td width="200">LoadTicksPerBale</td><td width="156">4</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">UnloadTicksPerBale</td><td width="156">4</td><td width="156">Integer</td><td width="512">How fast it can dump it's carryage.</td></tr>
<tr><td width="200">PipCount</td><td width="156">7</td><td width="156">Integer</td><td width="512">How many squares to show the fill level.</td></tr>
<tr><td width="200">HarvestFacings</td><td width="156">0</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Resources</td><td width="156"></td><td width="156">Multiple String</td><td width="512">Which resources it can harvest.</td></tr>
<tr><td width="200">FullyLoadedSpeed</td><td width="156">0,85</td><td width="156">Real Number</td><td width="512">How much it is slowed down when returning to the refinery.</td></tr>
<tr><td width="200">SearchFromProcRadius</td><td width="156">24</td><td width="156">Integer</td><td width="512">Initial search radius (in cells) from the refinery that created us.</td></tr>
<tr><td width="200">SearchFromOrderRadius</td><td width="156">12</td><td width="156">Integer</td><td width="512">Search radius (in cells) from the last harvest order location to find more resources.</td></tr>
</table>
### HarvesterHuskModifier
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">FullHuskActor</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">FullnessThreshold</td><td width="156">50</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### Husk
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">AllowedTerrain</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### InfiltrateForSupportPower
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Proxy</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
</table>
### Invulnerable
### IronCurtainable
### JamsMissiles
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Range</td><td width="156">0</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">AlliedMissiles</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">Chance</td><td width="156">100</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### LeavesHusk
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">HuskActor</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
</table>
### Captures
This actor can capture other actors which have the Capturable: trait.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">CaptureTypes</td><td width="156">building</td><td width="156">Multiple String</td><td width="512">Types of actors that it can capture, as long as the type also exists in the Capturable Type: trait.</td></tr>
<tr><td width="200">Sabotage</td><td width="156">True</td><td width="156">Boolean</td><td width="512">Unit will do damage to the actor instead of capturing it. Unit is destroyed when sabotaging.</td></tr>
<tr><td width="200">SabotageHPRemoval</td><td width="156">0.5</td><td width="156">Real Number</td><td width="512">Only used if Sabotage=true. Sabotage damage expressed as a percentage of enemy health removed.</td></tr>
</table>
### LightPaletteRotator
Palette effect used for blinking "animations" on actors.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">ExcludePalettes</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### LimitedAmmo
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Ammo</td><td width="156">0</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">PipCount</td><td width="156">0</td><td width="156">Integer</td><td width="512">Defaults to value in Ammo.</td></tr>
<tr><td width="200">ReloadTicks</td><td width="156">50</td><td width="156">Integer</td><td width="512">Time to reload measured in ticks.</td></tr>
</table>
### MadTank
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">ThumpSequence</td><td width="156">piston</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">ThumpInterval</td><td width="156">8</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">ThumpDamageWeapon</td><td width="156">MADTankThump</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">ThumpShakeIntensity</td><td width="156">3</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">ThumpShakeMultiplier</td><td width="156">(1,0)</td><td width="156">2D Real Number</td><td width="512"></td></tr>
<tr><td width="200">ThumpShakeTime</td><td width="156">10</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">ChargeDelay</td><td width="156">96</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">ChargeSound</td><td width="156">madchrg2.aud</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">DetonationDelay</td><td width="156">42</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">DetonationSound</td><td width="156">madexplo.aud</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">DetonationWeapon</td><td width="156">MADTankDetonate</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">DriverActor</td><td width="156">e1</td><td width="156">String</td><td width="512"></td></tr>
</table>
### MPStartLocations
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">InitialExploreRange</td><td width="156">5120</td><td width="156">3D World Range</td><td width="512"></td></tr>
</table>
### Mine
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">CrushClasses</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">AvoidFriendly</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">DetonateClasses</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### MineImmune
### Minelayer
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Mine</td><td width="156">minv</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">RearmBuildings</td><td width="156">fix</td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">MinefieldDepth</td><td width="156">1.5</td><td width="156">Real Number</td><td width="512"></td></tr>
</table>
### FrozenUnderFog
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">StartsRevealed</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### HiddenUnderFog
### NukePaletteEffect
### LoadWidgetAtGameStart
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Widget</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">ClearRoot</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### OreRefinery
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">DockOffset</td><td width="156">1,2</td><td width="156">2D Integer</td><td width="512"></td></tr>
<tr><td width="200">ShowTicks</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">TickLifetime</td><td width="156">30</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">TickVelocity</td><td width="156">2</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">TickRate</td><td width="156">10</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">DockAngle</td><td width="156">64</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### PlayerPaletteFromCurrentTileset
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Name</td><td width="156"></td><td width="156">String</td><td width="512">internal palette name</td></tr>
<tr><td width="200">ShadowIndex</td><td width="156"></td><td width="156">Multiple Integer</td><td width="512">Map listed indices to shadow.</td></tr>
<tr><td width="200">AllowModifiers</td><td width="156">True</td><td width="156">Boolean</td><td width="512">Apply palette rotatotors or not.</td></tr>
</table>
### PaletteFromCurrentTileset
Loads the palette specified in the tileset definition
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Name</td><td width="156"></td><td width="156">String</td><td width="512">internal palette name</td></tr>
<tr><td width="200">ShadowIndex</td><td width="156"></td><td width="156">Multiple Integer</td><td width="512">Map listed indices to shadow. Ignores previous color.</td></tr>
<tr><td width="200">AllowModifiers</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### PaletteFromFile
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Name</td><td width="156"></td><td width="156">String</td><td width="512">internal palette name</td></tr>
<tr><td width="200">Tileset</td><td width="156"></td><td width="156">String</td><td width="512">If defined, load the palette only for this tileset.</td></tr>
<tr><td width="200">Filename</td><td width="156"></td><td width="156">String</td><td width="512">filename to load</td></tr>
<tr><td width="200">ShadowIndex</td><td width="156"></td><td width="156">Multiple Integer</td><td width="512">Map listed indices to shadow. Ignores previous color.</td></tr>
<tr><td width="200">AllowModifiers</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### PaletteFromRGBA
Creates a single color palette without any base palette file.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Name</td><td width="156"></td><td width="156">String</td><td width="512">internal palette name</td></tr>
<tr><td width="200">Tileset</td><td width="156"></td><td width="156">String</td><td width="512">If defined, load the palette only for this tileset.</td></tr>
<tr><td width="200">R</td><td width="156">0</td><td width="156">Integer</td><td width="512">red color component</td></tr>
<tr><td width="200">G</td><td width="156">0</td><td width="156">Integer</td><td width="512">green color component</td></tr>
<tr><td width="200">B</td><td width="156">0</td><td width="156">Integer</td><td width="512">blue color component</td></tr>
<tr><td width="200">A</td><td width="156">255</td><td width="156">Integer</td><td width="512">alpha channel (transparency)</td></tr>
<tr><td width="200">AllowModifiers</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### ParaDrop
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">LZRange</td><td width="156">4</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">ChuteSound</td><td width="156">chute1.aud</td><td width="156">String</td><td width="512"></td></tr>
</table>
### ParachuteAttachment
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">ParachuteSprite</td><td width="156">parach</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Offset</td><td width="156">0,0,0</td><td width="156">3D World Vector</td><td width="512"></td></tr>
</table>
### Passenger
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">CargoType</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">PipType</td><td width="156">Green</td><td width="156">PipType</td><td width="512"></td></tr>
<tr><td width="200">Weight</td><td width="156">1</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### PlayerStatistics
### UpdatesPlayerStatistics
### ActorGroupProxy
### AllyRepair
### ClassicProductionQueue
Attach this to the world actor (not a building!) to define a new shared build queue.
Will only work together with the Production: trait on the actor that actually does the production.
You will also want to add PrimaryBuildings: to let the user choose where new units should exit.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">SpeedUp</td><td width="156">False</td><td width="156">Boolean</td><td width="512">If you build more actors of the same type,the same queue will get its build time lowered for every actor produced there.</td></tr>
<tr><td width="200">BuildTimeSpeedReduction</td><td width="156">100,85,75,65,60,55,50</td><td width="156">Multiple Integer</td><td width="512">Every time another production building of the same queue iscontructed, the build times of all actors in the queuedecreased by a percentage of the original time.</td></tr>
<tr><td width="200">Type</td><td width="156"></td><td width="156">String</td><td width="512">What kind of production will be added (e.g. Building, Infantry, Vehicle, ...)</td></tr>
<tr><td width="200">Group</td><td width="156"></td><td width="156">String</td><td width="512">Group queues from separate buildings together into the same tab.</td></tr>
<tr><td width="200">BuildSpeed</td><td width="156">0.4</td><td width="156">Real Number</td><td width="512">This value is used to translate the unit cost into build time.</td></tr>
<tr><td width="200">LowPowerSlowdown</td><td width="156">3</td><td width="156">Integer</td><td width="512">The build time is multiplied with this value on low power.</td></tr>
<tr><td width="200">ReadyAudio</td><td width="156">UnitReady</td><td width="156">String</td><td width="512">Notification played when production is complete.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
<tr><td width="200">BlockedAudio</td><td width="156">NoBuild</td><td width="156">String</td><td width="512">Notification played when you can't train another unitwhen the build limit exceeded or the exit is jammed.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
<tr><td width="200">QueuedAudio</td><td width="156">Training</td><td width="156">String</td><td width="512">Notification played when user clicks on the build palette icon.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
<tr><td width="200">OnHoldAudio</td><td width="156">OnHold</td><td width="156">String</td><td width="512">Notification played when player right-clicks on the build palette icon.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
<tr><td width="200">CancelledAudio</td><td width="156">Cancelled</td><td width="156">String</td><td width="512">Notification played when player right-clicks on a build palette icon that is already on hold.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
</table>
### PlaceBuilding
### ProductionQueue
Attach this to an actor (usually a building) to let it produce units or construct buildings.
If one builds another actor of this type, he will get a separate queue to create two actors
at the same time. Will only work together with the Production: trait.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Type</td><td width="156"></td><td width="156">String</td><td width="512">What kind of production will be added (e.g. Building, Infantry, Vehicle, ...)</td></tr>
<tr><td width="200">Group</td><td width="156"></td><td width="156">String</td><td width="512">Group queues from separate buildings together into the same tab.</td></tr>
<tr><td width="200">BuildSpeed</td><td width="156">0.4</td><td width="156">Real Number</td><td width="512">This value is used to translate the unit cost into build time.</td></tr>
<tr><td width="200">LowPowerSlowdown</td><td width="156">3</td><td width="156">Integer</td><td width="512">The build time is multiplied with this value on low power.</td></tr>
<tr><td width="200">ReadyAudio</td><td width="156">UnitReady</td><td width="156">String</td><td width="512">Notification played when production is complete.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
<tr><td width="200">BlockedAudio</td><td width="156">NoBuild</td><td width="156">String</td><td width="512">Notification played when you can't train another unitwhen the build limit exceeded or the exit is jammed.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
<tr><td width="200">QueuedAudio</td><td width="156">Training</td><td width="156">String</td><td width="512">Notification played when user clicks on the build palette icon.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
<tr><td width="200">OnHoldAudio</td><td width="156">OnHold</td><td width="156">String</td><td width="512">Notification played when player right-clicks on the build palette icon.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
<tr><td width="200">CancelledAudio</td><td width="156">Cancelled</td><td width="156">String</td><td width="512">Notification played when player right-clicks on a build palette icon that is already on hold.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
</table>
### PortableChrono
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">ChargeTime</td><td width="156">20</td><td width="156">Integer</td><td width="512">Cooldown in seconds until the unit can teleport.</td></tr>
<tr><td width="200">HasDistanceLimit</td><td width="156">True</td><td width="156">Boolean</td><td width="512">Can the unit teleport only a certain distance?</td></tr>
<tr><td width="200">MaxDistance</td><td width="156">12</td><td width="156">Integer</td><td width="512">The maximum distance in cells this unit can teleport (only used if HasDistanceLimit = true).</td></tr>
<tr><td width="200">ChronoshiftSound</td><td width="156">chrotnk1.aud</td><td width="156">String</td><td width="512">Sound to play when teleporting.</td></tr>
</table>
### RadarPings
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">FromRadius</td><td width="156">200</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">ToRadius</td><td width="156">15</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">ShrinkSpeed</td><td width="156">4</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">RotationSpeed</td><td width="156">0.12</td><td width="156">Real Number</td><td width="512"></td></tr>
</table>
### TechTree
### ProvidesCustomPrerequisite
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Prerequisite</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
</table>
### PrimaryBuilding
Used together with ClassicProductionQueue.
### Production
This unit has access to build queues.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Produces</td><td width="156"></td><td width="156">Multiple String</td><td width="512">e.g. Infantry, Vehicles, Aircraft, Buildings</td></tr>
</table>
### Exit
Where the unit should leave the building. Multiples are allowed if IDs are added: Exit@2, ...
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">SpawnOffset</td><td width="156">0,0,0</td><td width="156">3D World Vector</td><td width="512">Offset at which that the exiting actor is spawned</td></tr>
<tr><td width="200">ExitCell</td><td width="156">0,0</td><td width="156">2D Cell Vector</td><td width="512">Cell offset where the exiting actor enters the ActorMap</td></tr>
<tr><td width="200">Facing</td><td width="156">-1</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">MoveIntoWorld</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### ProductionBar
Visualizes the remaining build time of actor produced here.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">ProductionType</td><td width="156"></td><td width="156">String</td><td width="512">Production queue type, for actors with multiple queues.</td></tr>
</table>
### ProvidesRadar
### JamsRadar
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Range</td><td width="156">0</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### ProximityCaptor
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Types</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### ProximityCapturable
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Permanent</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">Range</td><td width="156">5</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">MustBeClear</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">CaptorTypes</td><td width="156">Vehicle,Tank,Infantry</td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### RadarColorFromTerrain
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Terrain</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
</table>
### RallyPoint
Used to waypoint units after production or repair is finished.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">RallyPoint</td><td width="156">1,3</td><td width="156">Multiple Integer</td><td width="512"></td></tr>
<tr><td width="200">IndicatorPalettePrefix</td><td width="156">player</td><td width="156">String</td><td width="512"></td></tr>
</table>
### Reloads
Unit will reload its limited ammo itself.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Count</td><td width="156">0</td><td width="156">Integer</td><td width="512">How much ammo is reloaded after a certain period.</td></tr>
<tr><td width="200">Period</td><td width="156">50</td><td width="156">Integer</td><td width="512">How long it takes to do so.</td></tr>
</table>
### RenderDetectionCircle
### RenderJammerCircle
### RenderRangeCircle
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">RangeCircleType</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">FallbackRange</td><td width="156">0</td><td width="156">3D World Range</td><td width="512">Range to draw if no armaments are available</td></tr>
</table>
### Repairable
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">RepairBuildings</td><td width="156">fix</td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### RepairableNear
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Buildings</td><td width="156">spen,syrd</td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">CloseEnough</td><td width="156">4</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### RepairsUnits
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">ValuePercentage</td><td width="156">20</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">HpPerStep</td><td width="156">10</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Interval</td><td width="156">24</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### Reservable
### ScaredyCat
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">PanicLength</td><td width="156">250</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">PanicSpeedModifier</td><td width="156">2</td><td width="156">Real Number</td><td width="512"></td></tr>
<tr><td width="200">AttackPanicChance</td><td width="156">20</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### SeedsResource
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Interval</td><td width="156">75</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">ResourceType</td><td width="156">Ore</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">MaxRange</td><td width="156">100</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">AnimationInterval</td><td width="156">750</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### SelfHealing
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Step</td><td width="156">5</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Ticks</td><td width="156">5</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">HealIfBelow</td><td width="156">0.5</td><td width="156">Real Number</td><td width="512"></td></tr>
<tr><td width="200">DamageCooldown</td><td width="156">0</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">RequiresTech</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
</table>
### SelfHealingTech
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Type</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
</table>
### Sellable
Building can be sold
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">RefundPercent</td><td width="156">50</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### ShroudPalette
Adds the hard-coded shroud palette to the game
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Name</td><td width="156">shroud</td><td width="156">String</td><td width="512">Internal palette name</td></tr>
<tr><td width="200">Fog</td><td width="156">False</td><td width="156">Boolean</td><td width="512">Palette type</td></tr>
</table>
### SmokeTrailWhenDamaged
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Offset</td><td width="156">0,0,0</td><td width="156">3D World Vector</td><td width="512">Position relative to body</td></tr>
<tr><td width="200">Interval</td><td width="156">3</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Sprite</td><td width="156">smokey</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">MinDamage</td><td width="156">Heavy</td><td width="156">DamageState</td><td width="512"></td></tr>
</table>
### SpawnMPUnits
### SpawnMapActors
### DisguiseToolTip
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Description</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Name</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Icon</td><td width="156">icon</td><td width="156">String</td><td width="512">Sequence of the actor that contains the cameo.</td></tr>
</table>
### Disguise
### IgnoresDisguise
### StoresOre
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">PipCount</td><td width="156">0</td><td width="156">Integer</td><td width="512">Number of little squares used to display how filled unit is.</td></tr>
<tr><td width="200">PipColor</td><td width="156">Yellow</td><td width="156">PipType</td><td width="512"></td></tr>
<tr><td width="200">Capacity</td><td width="156">0</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### StrategicPoint
### StrategicVictoryConditions
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">TicksToHold</td><td width="156">7500</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">ResetOnHoldLost</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">RatioRequired</td><td width="156">0.5</td><td width="156">Real Number</td><td width="512"></td></tr>
</table>
### SupplyTruck
Donate money to building if it has the AcceptSupplies: trait.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Payload</td><td width="156">500</td><td width="156">Integer</td><td width="512">The amount of cash the owner of the building recieves.</td></tr>
</table>
### AirstrikePower
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">UnitType</td><td width="156">badr.bomber</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">SquadSize</td><td width="156">1</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">SquadOffset</td><td width="156">-1536,1536,0</td><td width="156">3D World Vector</td><td width="512"></td></tr>
<tr><td width="200">QuantizedFacings</td><td width="156">32</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Cordon</td><td width="156">5120</td><td width="156">3D World Range</td><td width="512"></td></tr>
<tr><td width="200">FlareActor</td><td width="156"></td><td width="156">String</td><td width="512">Actor to spawn when the aircraft first enter the map</td></tr>
<tr><td width="200">FlareRemoveDelay</td><td width="156">25</td><td width="156">Integer</td><td width="512">Amount of time to keep the flare alive after the aircraft have finished attacking</td></tr>
<tr><td width="200">CameraActor</td><td width="156"></td><td width="156">String</td><td width="512">Actor to spawn when the aircraft start attacking</td></tr>
<tr><td width="200">CameraRemoveDelay</td><td width="156">25</td><td width="156">Integer</td><td width="512">Amount of time to keep the camera alive after the aircraft have finished attacking</td></tr>
<tr><td width="200">ChargeTime</td><td width="156">0</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Icon</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Description</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">LongDesc</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">AllowMultiple</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">OneShot</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">BeginChargeSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">EndChargeSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">SelectTargetSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">InsufficientPowerSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">LaunchSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">IncomingSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">DisplayTimer</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">DisplayBeacon</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">BeaconDuration</td><td width="156">250</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">BeaconPalettePrefix</td><td width="156">player</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">BeaconPoster</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">BeaconPosterPalette</td><td width="156">chrome</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">DisplayRadarPing</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">OrderName</td><td width="156">AirstrikePowerInfoOrder</td><td width="156">String</td><td width="512"></td></tr>
</table>
### ChronoshiftPower
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Range</td><td width="156">1</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Duration</td><td width="156">30</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">KillCargo</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">ChargeTime</td><td width="156">0</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Icon</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Description</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">LongDesc</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">AllowMultiple</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">OneShot</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">BeginChargeSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">EndChargeSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">SelectTargetSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">InsufficientPowerSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">LaunchSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">IncomingSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">DisplayTimer</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">DisplayBeacon</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">BeaconDuration</td><td width="156">250</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">BeaconPalettePrefix</td><td width="156">player</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">BeaconPoster</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">BeaconPosterPalette</td><td width="156">chrome</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">DisplayRadarPing</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">OrderName</td><td width="156">ChronoshiftPowerInfoOrder</td><td width="156">String</td><td width="512"></td></tr>
</table>
### GpsWatcher
### GpsPower
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">RevealDelay</td><td width="156">0</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">ChargeTime</td><td width="156">0</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Icon</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Description</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">LongDesc</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">AllowMultiple</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">OneShot</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">BeginChargeSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">EndChargeSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">SelectTargetSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">InsufficientPowerSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">LaunchSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">IncomingSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">DisplayTimer</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">DisplayBeacon</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">BeaconDuration</td><td width="156">250</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">BeaconPalettePrefix</td><td width="156">player</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">BeaconPoster</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">BeaconPosterPalette</td><td width="156">chrome</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">DisplayRadarPing</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">OrderName</td><td width="156">GpsPowerInfoOrder</td><td width="156">String</td><td width="512"></td></tr>
</table>
### IronCurtainPower
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Duration</td><td width="156">10</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Range</td><td width="156">1</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">ChargeTime</td><td width="156">0</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Icon</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Description</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">LongDesc</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">AllowMultiple</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">OneShot</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">BeginChargeSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">EndChargeSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">SelectTargetSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">InsufficientPowerSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">LaunchSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">IncomingSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">DisplayTimer</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">DisplayBeacon</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">BeaconDuration</td><td width="156">250</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">BeaconPalettePrefix</td><td width="156">player</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">BeaconPoster</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">BeaconPosterPalette</td><td width="156">chrome</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">DisplayRadarPing</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">OrderName</td><td width="156">IronCurtainPowerInfoOrder</td><td width="156">String</td><td width="512"></td></tr>
</table>
### NukePower
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">MissileWeapon</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">SpawnOffset</td><td width="156">0,0,0</td><td width="156">3D World Vector</td><td width="512"></td></tr>
<tr><td width="200">FlightDelay</td><td width="156">400</td><td width="156">Integer</td><td width="512">Travel time - split equally between ascent and descent</td></tr>
<tr><td width="200">FlightVelocity</td><td width="156">512</td><td width="156">3D World Range</td><td width="512">Visual ascent velocity in WRange / tick</td></tr>
<tr><td width="200">SkipAscent</td><td width="156">False</td><td width="156">Boolean</td><td width="512">Descend immediately on the target, with half the FlightDelay</td></tr>
<tr><td width="200">BeaconRemoveAdvance</td><td width="156">25</td><td width="156">Integer</td><td width="512">Amount of time before detonation to remove the beacon</td></tr>
<tr><td width="200">CameraActor</td><td width="156"></td><td width="156">String</td><td width="512">Actor to spawn before detonation</td></tr>
<tr><td width="200">CameraSpawnAdvance</td><td width="156">25</td><td width="156">Integer</td><td width="512">Amount of time before detonation to spawn the camera</td></tr>
<tr><td width="200">CameraRemoveDelay</td><td width="156">25</td><td width="156">Integer</td><td width="512">Amount of time after detonation to remove the camera</td></tr>
<tr><td width="200">ChargeTime</td><td width="156">0</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Icon</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Description</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">LongDesc</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">AllowMultiple</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">OneShot</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">BeginChargeSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">EndChargeSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">SelectTargetSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">InsufficientPowerSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">LaunchSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">IncomingSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">DisplayTimer</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">DisplayBeacon</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">BeaconDuration</td><td width="156">250</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">BeaconPalettePrefix</td><td width="156">player</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">BeaconPoster</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">BeaconPosterPalette</td><td width="156">chrome</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">DisplayRadarPing</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">OrderName</td><td width="156">NukePowerInfoOrder</td><td width="156">String</td><td width="512"></td></tr>
</table>
### ParatroopersPower
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">DropItems</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">UnitType</td><td width="156">badr</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">FlareType</td><td width="156">flare</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">FlareTime</td><td width="156">3000</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">ChargeTime</td><td width="156">0</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Icon</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Description</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">LongDesc</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">AllowMultiple</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">OneShot</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">BeginChargeSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">EndChargeSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">SelectTargetSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">InsufficientPowerSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">LaunchSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">IncomingSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">DisplayTimer</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">DisplayBeacon</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">BeaconDuration</td><td width="156">250</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">BeaconPalettePrefix</td><td width="156">player</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">BeaconPoster</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">BeaconPosterPalette</td><td width="156">chrome</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">DisplayRadarPing</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">OrderName</td><td width="156">ParatroopersPowerInfoOrder</td><td width="156">String</td><td width="512"></td></tr>
</table>
### SonarPulsePower
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">ChargeTime</td><td width="156">0</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Icon</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Description</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">LongDesc</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">AllowMultiple</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">OneShot</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">BeginChargeSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">EndChargeSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">SelectTargetSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">InsufficientPowerSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">LaunchSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">IncomingSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">DisplayTimer</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">DisplayBeacon</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">BeaconDuration</td><td width="156">250</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">BeaconPalettePrefix</td><td width="156">player</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">BeaconPoster</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">BeaconPosterPalette</td><td width="156">chrome</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">DisplayRadarPing</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">OrderName</td><td width="156">SonarPulsePowerInfoOrder</td><td width="156">String</td><td width="512"></td></tr>
</table>
### SpyPlanePower
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">RevealTime</td><td width="156">6</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">ChargeTime</td><td width="156">0</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Icon</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Description</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">LongDesc</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">AllowMultiple</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">OneShot</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">BeginChargeSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">EndChargeSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">SelectTargetSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">InsufficientPowerSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">LaunchSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">IncomingSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">DisplayTimer</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">DisplayBeacon</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">BeaconDuration</td><td width="156">250</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">BeaconPalettePrefix</td><td width="156">player</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">BeaconPoster</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">BeaconPosterPalette</td><td width="156">chrome</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">DisplayRadarPing</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">OrderName</td><td width="156">SpyPlanePowerInfoOrder</td><td width="156">String</td><td width="512"></td></tr>
</table>
### SupportPowerChargeBar
### SupportPowerManager
### TakeCover
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">ProneTime</td><td width="156">100</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">ProneDamage</td><td width="156">0.5</td><td width="156">Real Number</td><td width="512"></td></tr>
<tr><td width="200">ProneSpeed</td><td width="156">0,5</td><td width="156">Real Number</td><td width="512"></td></tr>
<tr><td width="200">ProneOffset</td><td width="156">85,0,-171</td><td width="156">3D World Vector</td><td width="512"></td></tr>
<tr><td width="200">Turret</td><td width="156">primary</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">ROT</td><td width="156">255</td><td width="156">Integer</td><td width="512">Rate of Turning</td></tr>
<tr><td width="200">InitialFacing</td><td width="156">128</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">AlignWhenIdle</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">Offset</td><td width="156">0,0,0</td><td width="156">3D World Vector</td><td width="512">Muzzle position relative to turret or body. (forward, right, up) triples</td></tr>
</table>
### RenderInfantryProne
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">MinIdleWaitTicks</td><td width="156">30</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">MaxIdleWaitTicks</td><td width="156">110</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">IdleAnimations</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">StandAnimations</td><td width="156">stand</td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">Image</td><td width="156"></td><td width="156">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="200">Palette</td><td width="156"></td><td width="156">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="200">PlayerPalette</td><td width="156">player</td><td width="156">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="200">Scale</td><td width="156">1</td><td width="156">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### TargetableBuilding
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">TargetTypes</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">RequiresForceFire</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### TargetableSubmarine
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">CloakedTargetTypes</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">TargetTypes</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">RequiresForceFire</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### TargetableUnit
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">TargetTypes</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">RequiresForceFire</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### TeslaInstantKills
### ThrowsParticle
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Anim</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Offset</td><td width="156">0,0,0</td><td width="156">3D World Vector</td><td width="512">Initial position relative to body</td></tr>
<tr><td width="200">MinThrowRange</td><td width="156">256</td><td width="156">3D World Range</td><td width="512">Minimum distance to throw the particle</td></tr>
<tr><td width="200">MaxThrowRange</td><td width="156">768</td><td width="156">3D World Range</td><td width="512">Maximum distance to throw the particle</td></tr>
<tr><td width="200">MinThrowAngle</td><td width="156">85</td><td width="156">3D World Angle</td><td width="512">Minimum angle to throw the particle</td></tr>
<tr><td width="200">MaxThrowAngle</td><td width="156">170</td><td width="156">3D World Angle</td><td width="512">Maximum angle to throw the particle</td></tr>
<tr><td width="200">Velocity</td><td width="156">75</td><td width="156">Integer</td><td width="512">Speed to throw the particle (horizontal WPos/tick)</td></tr>
<tr><td width="200">ROT</td><td width="156">15</td><td width="156">Real Number</td><td width="512">Maximum rotation rate</td></tr>
</table>
### TransformOnCapture
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">IntoActor</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">ForceHealthPercentage</td><td width="156">0</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">SkipMakeAnims</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### TransformOnPassenger
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">PassengerTypes</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">OnEnter</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">OnExit</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">SkipMakeAnims</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">BecomeNeutral</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### Transforms
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">IntoActor</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Offset</td><td width="156">0,0</td><td width="156">2D Integer</td><td width="512"></td></tr>
<tr><td width="200">Facing</td><td width="156">96</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">TransformSounds</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">NoTransformSounds</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### Turreted
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Turret</td><td width="156">primary</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">ROT</td><td width="156">255</td><td width="156">Integer</td><td width="512">Rate of Turning</td></tr>
<tr><td width="200">InitialFacing</td><td width="156">128</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">AlignWhenIdle</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">Offset</td><td width="156">0,0,0</td><td width="156">3D World Vector</td><td width="512">Muzzle position relative to turret or body. (forward, right, up) triples</td></tr>
</table>
### Valued
How much the unit is worth.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Cost</td><td width="156">0</td><td width="156">Integer</td><td width="512">Used in production, but also for bounties so remember to set it > 0 even for NPCs.</td></tr>
</table>
### WaterPaletteRotation
Palette effect used for sprinkle "animations" on terrain tiles.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">ExcludePalettes</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### ChooseBuildTabOnSelect
### ResourceClaimLayer
### PlayMusicOnMapLoad
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Music</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Loop</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### SmudgeLayer
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Type</td><td width="156">Scorch</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Sequence</td><td width="156">scorch</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">SmokePercentage</td><td width="156">25</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">SmokeType</td><td width="156">smoke_m</td><td width="156">String</td><td width="512"></td></tr>
</table>
### BaseAttackNotifier
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">NotifyInterval</td><td width="156">30</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">RadarPingColor</td><td width="156">255,255,0,0</td><td width="156">Color</td><td width="512"></td></tr>
<tr><td width="200">RadarPingDuration</td><td width="156">250</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### HarvesterAttackNotifier
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">NotifyInterval</td><td width="156">30</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">RadarPingColor</td><td width="156">255,255,0,0</td><td width="156">Color</td><td width="512"></td></tr>
<tr><td width="200">RadarPingDuration</td><td width="156">250</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### InfiltrateForExploration
### InfiltrateForCash
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Percentage</td><td width="156">50</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Minimum</td><td width="156">500</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">SoundToVictim</td><td width="156">credit1.aud</td><td width="156">String</td><td width="512"></td></tr>
</table>
### RenderShroudCircle
### CloakPaletteEffect
### Infiltratable
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Type</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
</table>
### Infiltrates
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Types</td><td width="156">Cash,SupportPower,Exploration</td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### Armament
Allows you to attach weapons to the unit (use @IdentifierSuffix for > 1)
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Name</td><td width="156">primary</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Weapon</td><td width="156"></td><td width="156">String</td><td width="512">Has to be defined here and in weapons.yaml.</td></tr>
<tr><td width="200">Turret</td><td width="156">primary</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">FireDelay</td><td width="156">0</td><td width="156">Integer</td><td width="512">Time (in frames) until the weapon can fire again.</td></tr>
<tr><td width="200">LocalOffset</td><td width="156"></td><td width="156">Multiple 3D World Range</td><td width="512">Muzzle position relative to turret or body. (forward, right, up) triples</td></tr>
<tr><td width="200">LocalYaw</td><td width="156"></td><td width="156">Multiple 3D World Angle</td><td width="512">Muzzle yaw relative to turret or body.</td></tr>
<tr><td width="200">Recoil</td><td width="156">0</td><td width="156">3D World Range</td><td width="512">Move the turret backwards when firing.</td></tr>
<tr><td width="200">RecoilRecovery</td><td width="156">9</td><td width="156">3D World Range</td><td width="512">Recoil recovery per-frame</td></tr>
<tr><td width="200">MuzzleSequence</td><td width="156"></td><td width="156">String</td><td width="512">Muzzle flash sequence to render</td></tr>
<tr><td width="200">MuzzleSplitFacings</td><td width="156">0</td><td width="156">Integer</td><td width="512">Use multiple muzzle images if non-zero</td></tr>
</table>
### RepairsBridges
### BridgeHut
### VoxelNormalsPalette
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Name</td><td width="156">normals</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Type</td><td width="156">TiberianSun</td><td width="156">NormalType</td><td width="512"></td></tr>
</table>
### DomainIndex
### MPStartUnits
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Class</td><td width="156">none</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Races</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">BaseActor</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">SupportActors</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">InnerSupportRadius</td><td width="156">2</td><td width="156">Integer</td><td width="512">Inner radius for spawning support actors</td></tr>
<tr><td width="200">OuterSupportRadius</td><td width="156">4</td><td width="156">Integer</td><td width="512">Outer radius for spawning support actors</td></tr>
</table>
### Tooltip
Shown in the build palette widget.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Description</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Name</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Icon</td><td width="156">icon</td><td width="156">String</td><td width="512">Sequence of the actor that contains the cameo.</td></tr>
</table>
### CombatDebugOverlay
### PathfinderDebugOverlay
### AttackBomber
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Bombs</td><td width="156">primary</td><td width="156">String</td><td width="512">Armament name</td></tr>
<tr><td width="200">Guns</td><td width="156">secondary</td><td width="156">String</td><td width="512">Armament name</td></tr>
<tr><td width="200">FacingTolerance</td><td width="156">2</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Armaments</td><td width="156">primary,secondary</td><td width="156">Multiple String</td><td width="512">Armament names</td></tr>
<tr><td width="200">Cursor</td><td width="156">attack</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">OutsideRangeCursor</td><td width="156">attackoutsiderange</td><td width="156">String</td><td width="512"></td></tr>
</table>
### ShroudRenderer
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Sequence</td><td width="156">shroud</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Variants</td><td width="156">shroud</td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">Index</td><td width="156">12,9,8,3,1,6,4,2,13,11,7,14</td><td width="156">Multiple Integer</td><td width="512">Bitfield of shroud directions for each frame. Lower four bits arecorners clockwise from TL; upper four are edges clockwise from top</td></tr>
<tr><td width="200">UseExtendedIndex</td><td width="156">False</td><td width="156">Boolean</td><td width="512">Use the upper four bits when calculating frame</td></tr>
<tr><td width="200">ShroudColor</td><td width="156">12</td><td width="156">Integer</td><td width="512">Palette index for synthesized unexplored tile</td></tr>
<tr><td width="200">ShroudBlend</td><td width="156">Alpha</td><td width="156">BlendMode</td><td width="512"></td></tr>
</table>
### Demolishable
Handle demolitions from C4 explosives.
### DisabledOverlay
Use together with CanPowerDown/RequiresPower on buildings or Husk for vehicles.
### Immobile
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">OccupiesSpace</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### BuildableTerrainLayer
### RemoveImmediately
### AttackFollow
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Armaments</td><td width="156">primary,secondary</td><td width="156">Multiple String</td><td width="512">Armament names</td></tr>
<tr><td width="200">Cursor</td><td width="156">attack</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">OutsideRangeCursor</td><td width="156">attackoutsiderange</td><td width="156">String</td><td width="512"></td></tr>
</table>
### AttackGarrisoned
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">PortOffsets</td><td width="156"></td><td width="156">Multiple 3D World Range</td><td width="512">Fire port offsets in local coordinates</td></tr>
<tr><td width="200">PortYaws</td><td width="156"></td><td width="156">Multiple 3D World Angle</td><td width="512">Fire port yaw angles</td></tr>
<tr><td width="200">PortCones</td><td width="156"></td><td width="156">Multiple 3D World Angle</td><td width="512">Fire port yaw cone angle</td></tr>
<tr><td width="200">Armaments</td><td width="156">primary,secondary</td><td width="156">Multiple String</td><td width="512">Armament names</td></tr>
<tr><td width="200">Cursor</td><td width="156">attack</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">OutsideRangeCursor</td><td width="156">attackoutsiderange</td><td width="156">String</td><td width="512"></td></tr>
</table>
### StartGameNotification
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Notification</td><td width="156">StartGame</td><td width="156">String</td><td width="512"></td></tr>
</table>
### PaletteFromR8
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Name</td><td width="156"></td><td width="156">String</td><td width="512">Internal palette name</td></tr>
<tr><td width="200">Filename</td><td width="156"></td><td width="156">String</td><td width="512">Filename to load</td></tr>
<tr><td width="200">Offset</td><td width="156">0</td><td width="156">Int64</td><td width="512">Palette byte offset</td></tr>
<tr><td width="200">AllowModifiers</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">InvertColor</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### FogPaletteFromR8
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Name</td><td width="156"></td><td width="156">String</td><td width="512">Internal palette name</td></tr>
<tr><td width="200">Filename</td><td width="156"></td><td width="156">String</td><td width="512">Filename to load</td></tr>
<tr><td width="200">Offset</td><td width="156">0</td><td width="156">Int64</td><td width="512">Palette byte offset</td></tr>
<tr><td width="200">AllowModifiers</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">InvertColor</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### Huntable
### HackyAI
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Name</td><td width="156">Unnamed Bot</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">SquadSize</td><td width="156">8</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">AssignRolesInterval</td><td width="156">20</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">RushInterval</td><td width="156">600</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">AttackForceInterval</td><td width="156">30</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">ExcessPowerFactor</td><td width="156">1.2</td><td width="156">Real Number</td><td width="512">By what factor should power output exceed power consumption.</td></tr>
<tr><td width="200">MinimumExcessPower</td><td width="156">50</td><td width="156">Integer</td><td width="512">By what minimum amount should power output exceed power consumption.</td></tr>
<tr><td width="200">IdleBaseUnitsMaximum</td><td width="156">12</td><td width="156">Integer</td><td width="512">Only produce units as long as there are less than this amount of units idling inside the base.</td></tr>
<tr><td width="200">RushAttackScanRadius</td><td width="156">15</td><td width="156">Integer</td><td width="512">Radius in cells around enemy BaseBuilder (Construction Yard) where AI scans for targets to rush.</td></tr>
<tr><td width="200">ProtectUnitScanRadius</td><td width="156">15</td><td width="156">Integer</td><td width="512">Radius in cells around the base that should be scanned for units to be protected.</td></tr>
<tr><td width="200">RallyPointScanRadius</td><td width="156">8</td><td width="156">Integer</td><td width="512">Radius in cells around a factory scanned for rally points by the AI.</td></tr>
<tr><td width="200">RallypointTestBuilding</td><td width="156">fact</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">UnitQueues</td><td width="156">Vehicle,Infantry,Plane,Ship,Aircraft</td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">ShouldRepairBuildings</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">UnitsToBuild</td><td width="156"></td><td width="156">Dictionary<String,Real Number></td><td width="512"></td></tr>
<tr><td width="200">BuildingFractions</td><td width="156"></td><td width="156">Dictionary<String,Real Number></td><td width="512"></td></tr>
<tr><td width="200">UnitsCommonNames</td><td width="156"></td><td width="156">Dictionary<String,Multiple String></td><td width="512"></td></tr>
<tr><td width="200">BuildingCommonNames</td><td width="156"></td><td width="156">Dictionary<String,Multiple String></td><td width="512"></td></tr>
<tr><td width="200">BuildingLimits</td><td width="156"></td><td width="156">Dictionary<String,Integer></td><td width="512"></td></tr>
</table>
### Aircraft
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">CruiseAltitude</td><td width="156">1280</td><td width="156">3D World Range</td><td width="512"></td></tr>
<tr><td width="200">RepairBuildings</td><td width="156">fix</td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">RearmBuildings</td><td width="156">hpad,afld</td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">InitialFacing</td><td width="156">128</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">ROT</td><td width="156">255</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Speed</td><td width="156">1</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">LandableTerrainTypes</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### AttackHeli
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">FacingTolerance</td><td width="156">1</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Armaments</td><td width="156">primary,secondary</td><td width="156">Multiple String</td><td width="512">Armament names</td></tr>
<tr><td width="200">Cursor</td><td width="156">attack</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">OutsideRangeCursor</td><td width="156">attackoutsiderange</td><td width="156">String</td><td width="512"></td></tr>
</table>
### AttackPlane
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">FacingTolerance</td><td width="156">1</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Armaments</td><td width="156">primary,secondary</td><td width="156">Multiple String</td><td width="512">Armament names</td></tr>
<tr><td width="200">Cursor</td><td width="156">attack</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">OutsideRangeCursor</td><td width="156">attackoutsiderange</td><td width="156">String</td><td width="512"></td></tr>
</table>
### FallsToEarth
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Explosion</td><td width="156">UnitExplode</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Spins</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">Moves</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">Velocity</td><td width="156">43</td><td width="156">3D World Range</td><td width="512"></td></tr>
</table>
### Helicopter
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">IdealSeparation</td><td width="156">1706</td><td width="156">3D World Range</td><td width="512"></td></tr>
<tr><td width="200">LandWhenIdle</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">LandAltitude</td><td width="156">0</td><td width="156">3D World Range</td><td width="512"></td></tr>
<tr><td width="200">AltitudeVelocity</td><td width="156">43</td><td width="156">3D World Range</td><td width="512"></td></tr>
<tr><td width="200">CruiseAltitude</td><td width="156">1280</td><td width="156">3D World Range</td><td width="512"></td></tr>
<tr><td width="200">RepairBuildings</td><td width="156">fix</td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">RearmBuildings</td><td width="156">hpad,afld</td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">InitialFacing</td><td width="156">128</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">ROT</td><td width="156">255</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Speed</td><td width="156">1</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">LandableTerrainTypes</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### Plane
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">MaximumPitch</td><td width="156">28</td><td width="156">3D World Angle</td><td width="512"></td></tr>
<tr><td width="200">CruiseAltitude</td><td width="156">1280</td><td width="156">3D World Range</td><td width="512"></td></tr>
<tr><td width="200">RepairBuildings</td><td width="156">fix</td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">RearmBuildings</td><td width="156">hpad,afld</td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">InitialFacing</td><td width="156">128</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">ROT</td><td width="156">255</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Speed</td><td width="156">1</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">LandableTerrainTypes</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### ReturnOnIdle
### FlyAwayOnIdle
### TargetableAircraft
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">GroundedTargetTypes</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">TargetTypes</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">RequiresForceFire</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### GivesBuildableArea
Remove this trait to limit base-walking by cheap or defensive buildings.
### Building
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Power</td><td width="156">0</td><td width="156">Integer</td><td width="512">If negative, it will drain power, if positive, it will provide power.</td></tr>
<tr><td width="200">TerrainTypes</td><td width="156"></td><td width="156">Multiple String</td><td width="512">Where you are allowed to place the building (Water, Clear, ...)</td></tr>
<tr><td width="200">Adjacent</td><td width="156">2</td><td width="156">Integer</td><td width="512">The range to the next building it can be constructed. Set it higher for walls.</td></tr>
<tr><td width="200">Footprint</td><td width="156">x</td><td width="156">String</td><td width="512">x means space it blocks, _ is a part that is passable by actors.</td></tr>
<tr><td width="200">Dimensions</td><td width="156">1,1</td><td width="156">2D Integer</td><td width="512"></td></tr>
<tr><td width="200">RequiresBaseProvider</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">AllowInvalidPlacement</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">BuildSounds</td><td width="156">placbldg.aud,build5.aud</td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">SellSounds</td><td width="156">cashturn.aud</td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### BuildingInfluence
### CanPowerDown
### CustomSellValue
Allow a non-standard sell/repair value to avoid buy-sell exploits.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Value</td><td width="156">0</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### CustomBuildTimeValue
Overrides the build time calculated by actor value.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Value</td><td width="156">0</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### LineBuild
Place the second actor in line to build more of the same at once (used for walls).
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Range</td><td width="156">5</td><td width="156">Integer</td><td width="512">The maximum allowed length of the line.</td></tr>
<tr><td width="200">NodeTypes</td><td width="156">wall</td><td width="156">Multiple String</td><td width="512">LineBuildNode 'Types' to attach to.</td></tr>
</table>
### PowerManager
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">AdviceInterval</td><td width="156">250</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### RepairableBuilding
Building can be repaired by the repair button.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">RepairPercent</td><td width="156">20</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">RepairInterval</td><td width="156">24</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">RepairStep</td><td width="156">7</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">IndicatorPalettePrefix</td><td width="156">player</td><td width="156">String</td><td width="512"></td></tr>
</table>
### RequiresPower
### ShakeOnDeath
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Intensity</td><td width="156">10</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### SoundOnDamageTransition
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">DamagedSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">DestroyedSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
</table>
### Wall
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">CrushClasses</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">CrushSound</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
</table>
### BaseProvider
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Range</td><td width="156">10</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Cooldown</td><td width="156">0</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">InitialDelay</td><td width="156">0</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### Bib
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Sequence</td><td width="156">bib</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Palette</td><td width="156">terrain</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">HasMinibib</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### LaysTerrain
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Template</td><td width="156">0</td><td width="156">UInt16</td><td width="512">The terrain template to place. If the template is PickAny, thenthe actor footprint will be filled with this tile.</td></tr>
<tr><td width="200">TerrainTypes</td><td width="156"></td><td width="156">Multiple String</td><td width="512">The terrain types that this template will be placed on</td></tr>
<tr><td width="200">Offset</td><td width="156">0,0</td><td width="156">2D Cell Vector</td><td width="512">Offset relative to the actor TopLeft. Not used if the template is PickAny</td></tr>
</table>
### LineBuildNode
LineBuild actors attach to LineBuildNodes.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Types</td><td width="156">wall</td><td width="156">Multiple String</td><td width="512">This actor is of LineBuild 'NodeType'...</td></tr>
</table>
### UnitUpgradeCrateAction
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Upgrade</td><td width="156"></td><td width="156">Nullable`1</td><td width="512"></td></tr>
<tr><td width="200">Levels</td><td width="156">1</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">SelectionShares</td><td width="156">10</td><td width="156">Integer</td><td width="512">Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td width="200">Effect</td><td width="156"></td><td width="156">String</td><td width="512">An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td width="200">Notification</td><td width="156"></td><td width="156">String</td><td width="512">Audio clip to play when the crate is collected.</td></tr>
<tr><td width="200">ExcludedActorTypes</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### CloakCrateAction
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">SelectionShares</td><td width="156">10</td><td width="156">Integer</td><td width="512">Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td width="200">Effect</td><td width="156"></td><td width="156">String</td><td width="512">An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td width="200">Notification</td><td width="156"></td><td width="156">String</td><td width="512">Audio clip to play when the crate is collected.</td></tr>
<tr><td width="200">ExcludedActorTypes</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### GiveMcvCrateAction
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">NoBaseSelectionShares</td><td width="156">1000</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Unit</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Owner</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">SelectionShares</td><td width="156">10</td><td width="156">Integer</td><td width="512">Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td width="200">Effect</td><td width="156"></td><td width="156">String</td><td width="512">An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td width="200">Notification</td><td width="156"></td><td width="156">String</td><td width="512">Audio clip to play when the crate is collected.</td></tr>
<tr><td width="200">ExcludedActorTypes</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### GiveUnitCrateAction
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Unit</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Owner</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">SelectionShares</td><td width="156">10</td><td width="156">Integer</td><td width="512">Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td width="200">Effect</td><td width="156"></td><td width="156">String</td><td width="512">An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td width="200">Notification</td><td width="156"></td><td width="156">String</td><td width="512">Audio clip to play when the crate is collected.</td></tr>
<tr><td width="200">ExcludedActorTypes</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### HealUnitsCrateAction
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">SelectionShares</td><td width="156">10</td><td width="156">Integer</td><td width="512">Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td width="200">Effect</td><td width="156"></td><td width="156">String</td><td width="512">An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td width="200">Notification</td><td width="156"></td><td width="156">String</td><td width="512">Audio clip to play when the crate is collected.</td></tr>
<tr><td width="200">ExcludedActorTypes</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### SupportPowerCrateAction
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Proxy</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">SelectionShares</td><td width="156">10</td><td width="156">Integer</td><td width="512">Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td width="200">Effect</td><td width="156"></td><td width="156">String</td><td width="512">An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td width="200">Notification</td><td width="156"></td><td width="156">String</td><td width="512">Audio clip to play when the crate is collected.</td></tr>
<tr><td width="200">ExcludedActorTypes</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### GpsDot
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">String</td><td width="156">Infantry</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">IndicatorPalettePrefix</td><td width="156">player</td><td width="156">String</td><td width="512"></td></tr>
</table>
### Mobile
Unit is able to move.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">TerrainSpeeds</td><td width="156"></td><td width="156">Dictionary<String,TerrainInfo></td><td width="512">Set Water: 0 for ground units and lower the value on rough terrain.</td></tr>
<tr><td width="200">Crushes</td><td width="156"></td><td width="156">Multiple String</td><td width="512">e.g. crate, wall, infantry</td></tr>
<tr><td width="200">WaitAverage</td><td width="156">5</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">WaitSpread</td><td width="156">2</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">InitialFacing</td><td width="156">128</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">ROT</td><td width="156">255</td><td width="156">Integer</td><td width="512">Rate of Turning</td></tr>
<tr><td width="200">Speed</td><td width="156">1</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">OnRails</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">SharesCell</td><td width="156">False</td><td width="156">Boolean</td><td width="512">Allow multiple (infantry) units in one cell.</td></tr>
</table>
### PathFinder
### RenderBuilding
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">HasMakeAnimation</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">PauseOnLowPower</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">Image</td><td width="156"></td><td width="156">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="200">Palette</td><td width="156"></td><td width="156">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="200">PlayerPalette</td><td width="156">player</td><td width="156">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="200">Scale</td><td width="156">1</td><td width="156">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### RenderBuildingCharge
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">ChargeAudio</td><td width="156"></td><td width="156">String</td><td width="512">Sound to play when building charges.</td></tr>
<tr><td width="200">ChargeSequence</td><td width="156">active</td><td width="156">String</td><td width="512">Sequence to use for building charge animation.</td></tr>
<tr><td width="200">HasMakeAnimation</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">PauseOnLowPower</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">Image</td><td width="156"></td><td width="156">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="200">Palette</td><td width="156"></td><td width="156">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="200">PlayerPalette</td><td width="156">player</td><td width="156">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="200">Scale</td><td width="156">1</td><td width="156">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### RenderBuildingSilo
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">HasMakeAnimation</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">PauseOnLowPower</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">Image</td><td width="156"></td><td width="156">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="200">Palette</td><td width="156"></td><td width="156">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="200">PlayerPalette</td><td width="156">player</td><td width="156">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="200">Scale</td><td width="156">1</td><td width="156">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### RenderBuildingTurreted
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">HasMakeAnimation</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">PauseOnLowPower</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">Image</td><td width="156"></td><td width="156">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="200">Palette</td><td width="156"></td><td width="156">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="200">PlayerPalette</td><td width="156">player</td><td width="156">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="200">Scale</td><td width="156">1</td><td width="156">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### RenderBuildingWall
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Type</td><td width="156">wall</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Sequence</td><td width="156">idle</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">HasMakeAnimation</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">PauseOnLowPower</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">Image</td><td width="156"></td><td width="156">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="200">Palette</td><td width="156"></td><td width="156">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="200">PlayerPalette</td><td width="156">player</td><td width="156">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="200">Scale</td><td width="156">1</td><td width="156">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### RenderBuildingWarFactory
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">HasMakeAnimation</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">PauseOnLowPower</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">Image</td><td width="156"></td><td width="156">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="200">Palette</td><td width="156"></td><td width="156">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="200">PlayerPalette</td><td width="156">player</td><td width="156">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="200">Scale</td><td width="156">1</td><td width="156">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### RenderEditorOnly
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Image</td><td width="156"></td><td width="156">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="200">Palette</td><td width="156"></td><td width="156">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="200">PlayerPalette</td><td width="156">player</td><td width="156">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="200">Scale</td><td width="156">1</td><td width="156">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### RenderFlare
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Image</td><td width="156"></td><td width="156">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="200">Palette</td><td width="156"></td><td width="156">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="200">PlayerPalette</td><td width="156">player</td><td width="156">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="200">Scale</td><td width="156">1</td><td width="156">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### RenderHarvester
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">ImagesByFullness</td><td width="156">harv</td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">Image</td><td width="156"></td><td width="156">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="200">Palette</td><td width="156"></td><td width="156">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="200">PlayerPalette</td><td width="156">player</td><td width="156">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="200">Scale</td><td width="156">1</td><td width="156">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### RenderInfantry
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">MinIdleWaitTicks</td><td width="156">30</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">MaxIdleWaitTicks</td><td width="156">110</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">IdleAnimations</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">StandAnimations</td><td width="156">stand</td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">Image</td><td width="156"></td><td width="156">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="200">Palette</td><td width="156"></td><td width="156">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="200">PlayerPalette</td><td width="156">player</td><td width="156">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="200">Scale</td><td width="156">1</td><td width="156">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### RenderInfantryPanic
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">MinIdleWaitTicks</td><td width="156">30</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">MaxIdleWaitTicks</td><td width="156">110</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">IdleAnimations</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">StandAnimations</td><td width="156">stand</td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">Image</td><td width="156"></td><td width="156">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="200">Palette</td><td width="156"></td><td width="156">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="200">PlayerPalette</td><td width="156">player</td><td width="156">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="200">Scale</td><td width="156">1</td><td width="156">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### RenderDisguise
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">MinIdleWaitTicks</td><td width="156">30</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">MaxIdleWaitTicks</td><td width="156">110</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">IdleAnimations</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">StandAnimations</td><td width="156">stand</td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">Image</td><td width="156"></td><td width="156">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="200">Palette</td><td width="156"></td><td width="156">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="200">PlayerPalette</td><td width="156">player</td><td width="156">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="200">Scale</td><td width="156">1</td><td width="156">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### RenderLandingCraft
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">OpenTerrainTypes</td><td width="156">Clear</td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">OpenAnim</td><td width="156">open</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">UnloadAnim</td><td width="156">unload</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Image</td><td width="156"></td><td width="156">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="200">Palette</td><td width="156"></td><td width="156">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="200">PlayerPalette</td><td width="156">player</td><td width="156">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="200">Scale</td><td width="156">1</td><td width="156">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### RenderUnit
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Image</td><td width="156"></td><td width="156">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="200">Palette</td><td width="156"></td><td width="156">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="200">PlayerPalette</td><td width="156">player</td><td width="156">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="200">Scale</td><td width="156">1</td><td width="156">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### RenderUnitReload
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Armament</td><td width="156">primary</td><td width="156">String</td><td width="512">Armament name</td></tr>
<tr><td width="200">Image</td><td width="156"></td><td width="156">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="200">Palette</td><td width="156"></td><td width="156">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="200">PlayerPalette</td><td width="156">player</td><td width="156">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="200">Scale</td><td width="156">1</td><td width="156">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### WithBuildingExplosion
### WithMuzzleFlash
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">IgnoreOffset</td><td width="156">False</td><td width="156">Boolean</td><td width="512">Ignore the weapon position, and always draw relative to the center of the actor</td></tr>
</table>
### RenderNameTag
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">MaxLength</td><td width="156">10</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### WithRotor
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Sequence</td><td width="156">rotor</td><td width="156">String</td><td width="512">Sequence name to use when flying</td></tr>
<tr><td width="200">GroundSequence</td><td width="156">slow-rotor</td><td width="156">String</td><td width="512">Sequence name to use when landed</td></tr>
<tr><td width="200">Offset</td><td width="156">0,0,0</td><td width="156">3D World Vector</td><td width="512">Position relative to body</td></tr>
<tr><td width="200">Id</td><td width="156">rotor</td><td width="156">String</td><td width="512"></td></tr>
</table>
### WithShadow
### WithSmoke
### WithTurret
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Sequence</td><td width="156">turret</td><td width="156">String</td><td width="512">Sequence name to use</td></tr>
<tr><td width="200">AimSequence</td><td width="156"></td><td width="156">String</td><td width="512">Sequence name to use when prepared to fire</td></tr>
<tr><td width="200">Turret</td><td width="156">primary</td><td width="156">String</td><td width="512">Turreted 'Turret' key to display</td></tr>
<tr><td width="200">Recoils</td><td width="156">True</td><td width="156">Boolean</td><td width="512">Render recoil</td></tr>
</table>
### RenderVoxels
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Image</td><td width="156"></td><td width="156">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="200">Palette</td><td width="156"></td><td width="156">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="200">PlayerPalette</td><td width="156">player</td><td width="156">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="200">NormalsPalette</td><td width="156">normals</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Scale</td><td width="156">10</td><td width="156">Real Number</td><td width="512">Change the image size.</td></tr>
<tr><td width="200">LightPitch</td><td width="156">142</td><td width="156">3D World Angle</td><td width="512"></td></tr>
<tr><td width="200">LightYaw</td><td width="156">682</td><td width="156">3D World Angle</td><td width="512"></td></tr>
<tr><td width="200">LightAmbientColor</td><td width="156">0,6,0,6,0,6</td><td width="156">Multiple Real Number</td><td width="512"></td></tr>
<tr><td width="200">LightDiffuseColor</td><td width="156">0,4,0,4,0,4</td><td width="156">Multiple Real Number</td><td width="512"></td></tr>
</table>
### WithVoxelTurret
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Sequence</td><td width="156">turret</td><td width="156">String</td><td width="512">Voxel sequence name to use</td></tr>
<tr><td width="200">Turret</td><td width="156">primary</td><td width="156">String</td><td width="512">Turreted 'Turret' key to display</td></tr>
</table>
### WithVoxelBody
### WithVoxelBarrel
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Sequence</td><td width="156">barrel</td><td width="156">String</td><td width="512">Voxel sequence name to use</td></tr>
<tr><td width="200">Armament</td><td width="156">primary</td><td width="156">String</td><td width="512">Armament to use for recoil</td></tr>
<tr><td width="200">LocalOffset</td><td width="156">0,0,0</td><td width="156">3D World Vector</td><td width="512">Visual offset</td></tr>
</table>
### WithVoxelWalkerBody
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">TickRate</td><td width="156">5</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### WithResources
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Sequence</td><td width="156">resources</td><td width="156">String</td><td width="512">Sequence name to use</td></tr>
</table>
### WithHarvestAnimation
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Sequence</td><td width="156">harvest</td><td width="156">String</td><td width="512">Sequence name to use</td></tr>
<tr><td width="200">Offset</td><td width="156">0,0,0</td><td width="156">3D World Vector</td><td width="512">Position relative to body</td></tr>
</table>
### WithIdleOverlay
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Sequence</td><td width="156">idle-overlay</td><td width="156">String</td><td width="512">Sequence name to use</td></tr>
<tr><td width="200">Offset</td><td width="156">0,0,0</td><td width="156">3D World Vector</td><td width="512">Position relative to body</td></tr>
<tr><td width="200">PauseOnLowPower</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### WithCrateBody
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Images</td><td width="156">crate</td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">XmasImages</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### WithBuildingPlacedAnimation
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Sequence</td><td width="156">build</td><td width="156">String</td><td width="512">Sequence name to use</td></tr>
</table>
### RenderGunboat
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Turret</td><td width="156">primary</td><td width="156">String</td><td width="512">Turreted 'Turret' key to display</td></tr>
<tr><td width="200">Image</td><td width="156"></td><td width="156">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="200">Palette</td><td width="156"></td><td width="156">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="200">PlayerPalette</td><td width="156">player</td><td width="156">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="200">Scale</td><td width="156">1</td><td width="156">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### WithCrumbleOverlay
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Sequence</td><td width="156">crumble-overlay</td><td width="156">String</td><td width="512">Sequence name to use</td></tr>
</table>
### WithBuildingPlacedOverlay
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Sequence</td><td width="156">crane-overlay</td><td width="156">String</td><td width="512">Sequence name to use</td></tr>
<tr><td width="200">Offset</td><td width="156">0,0,0</td><td width="156">3D World Vector</td><td width="512">Position relative to body</td></tr>
</table>
### WithProductionOverlay
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Sequence</td><td width="156">production-overlay</td><td width="156">String</td><td width="512">Sequence name to use</td></tr>
<tr><td width="200">Offset</td><td width="156">0,0,0</td><td width="156">3D World Vector</td><td width="512">Position relative to body</td></tr>
</table>
### LuaScriptEvents
### LuaScriptInterface
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">LuaScripts</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### Armor
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Type</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
</table>
### CreatesShroud
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Range</td><td width="156">0</td><td width="156">3D World Range</td><td width="512"></td></tr>
</table>
### DrawLineToTarget
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Ticks</td><td width="156">60</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### EditorAppearance
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">RelativeToTopLeft</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">UseTerrainPalette</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### EditorTilesetFilter
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">RequireTilesets</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">ExcludeTilesets</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### Health
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">HP</td><td width="156">0</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Radius</td><td width="156">426</td><td width="156">3D World Range</td><td width="512">Physical size of the unit used for damage calculations.  Impacts within this radius apply full damage</td></tr>
</table>
### RejectsOrders
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Except</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
</table>
### DeveloperMode
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Cash</td><td width="156">20000</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">ResourceGrowth</td><td width="156">100</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">FastBuild</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">FastCharge</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">DisableShroud</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">PathDebug</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">UnlimitedPower</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">BuildAnywhere</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">ShowCombatGeometry</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">ShowDebugGeometry</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### PlayerResources
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">SelectableCash</td><td width="156">2500,5000,10000,20000</td><td width="156">Multiple Integer</td><td width="512"></td></tr>
<tr><td width="200">DefaultCash</td><td width="156">5000</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">AdviceInterval</td><td width="156">250</td><td width="156">Integer</td><td width="512"></td></tr>
</table>
### RenderSimple
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Image</td><td width="156"></td><td width="156">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="200">Palette</td><td width="156"></td><td width="156">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="200">PlayerPalette</td><td width="156">player</td><td width="156">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="200">Scale</td><td width="156">1</td><td width="156">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### RevealsShroud
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Range</td><td width="156">0</td><td width="156">3D World Range</td><td width="512"></td></tr>
</table>
### Selectable
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Selectable</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">Priority</td><td width="156">10</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Bounds</td><td width="156"></td><td width="156">Multiple Integer</td><td width="512"></td></tr>
<tr><td width="200">Voice</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
</table>
### SelectionDecorations
### ValidateOrder
### Country
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Name</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Race</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Selectable</td><td width="156">True</td><td width="156">Boolean</td><td width="512"></td></tr>
</table>
### ResourceLayer
### ResourceType
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">EditorSprite</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">Variants</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">Palette</td><td width="156">terrain</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">ResourceType</td><td width="156">1</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">ValuePerUnit</td><td width="156">0</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">MaxDensity</td><td width="156">10</td><td width="156">Integer</td><td width="512"></td></tr>
<tr><td width="200">Name</td><td width="156"></td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">TerrainType</td><td width="156">Ore</td><td width="156">String</td><td width="512"></td></tr>
<tr><td width="200">AllowedTerrainTypes</td><td width="156"></td><td width="156">Multiple String</td><td width="512"></td></tr>
<tr><td width="200">AllowUnderActors</td><td width="156">False</td><td width="156">Boolean</td><td width="512"></td></tr>
<tr><td width="200">PipColor</td><td width="156">Yellow</td><td width="156">PipType</td><td width="512"></td></tr>
</table>
### ScreenShaker
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">MinMultiplier</td><td width="156">(-3,-3)</td><td width="156">2D Real Number</td><td width="512"></td></tr>
<tr><td width="200">MaxMultiplier</td><td width="156">(3,3)</td><td width="156">2D Real Number</td><td width="512"></td></tr>
</table>
### Shroud
### DebugPauseState
### RenderSprites
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">Image</td><td width="156"></td><td width="156">String</td><td width="512">Defaults to the actor name.</td></tr>
<tr><td width="200">Palette</td><td width="156"></td><td width="156">String</td><td width="512">Custom palette name</td></tr>
<tr><td width="200">PlayerPalette</td><td width="156">player</td><td width="156">String</td><td width="512">Custom PlayerColorPalette: BaseName</td></tr>
<tr><td width="200">Scale</td><td width="156">1</td><td width="156">Real Number</td><td width="512">Change the sprite image size.</td></tr>
</table>
### BodyOrientation
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">QuantizedFacings</td><td width="156">-1</td><td width="156">Integer</td><td width="512">Number of facings for gameplay calculations. -1 indiciates auto-detection from sequence</td></tr>
<tr><td width="200">CameraPitch</td><td width="156">113</td><td width="156">3D World Angle</td><td width="512">Camera pitch for rotation calculations</td></tr>
</table>
### FrozenActorLayer
### PlayerColorPalette
Add this to the Player actor definition.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">BasePalette</td><td width="156"></td><td width="156">String</td><td width="512">The name of the palette to base off.</td></tr>
<tr><td width="200">BaseName</td><td width="156">player</td><td width="156">String</td><td width="512">The prefix for the resulting player palettes</td></tr>
<tr><td width="200">RemapIndex</td><td width="156"></td><td width="156">Multiple Integer</td><td width="512">Remap these indices to player colors.</td></tr>
<tr><td width="200">Ramp</td><td width="156">0.05</td><td width="156">Real Number</td><td width="512">Luminosity range to span.</td></tr>
<tr><td width="200">AllowModifiers</td><td width="156">True</td><td width="156">Boolean</td><td width="512">Allow palette modifiers to change the palette.</td></tr>
</table>
### PlayerHighlightPalette
Add this to the Player actor definition.
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">BaseName</td><td width="156">highlight</td><td width="156">String</td><td width="512">The prefix for the resulting player palettes</td></tr>
</table>
### ScreenMap
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">BinSize</td><td width="156">250</td><td width="156">Integer</td><td width="512">Size of partition bins (world pixels)</td></tr>
</table>
### ActorMap
<table align="center" width="1024">
<tr><th width="200">Property</th><th width="156">Default Value</th><th width="156">Type</th><th width="512">Description</th></tr>
<tr><td width="200">BinSize</td><td width="156">10</td><td width="156">Integer</td><td width="512">Size of partition bins (cells)</td></tr>
</table>
### D2kResourceLayer
