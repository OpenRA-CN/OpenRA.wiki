This documentation is aimed at modders. It displays all traits with default values and developer commentary. Please do not edit it directly, but add new `[Desc("String")]` tags to the source code. This file has been automatically generated for version {DEV_VERSION} of OpenRA.

* [DeadBuildingState](#deadbuildingstate)
* [WithFire](#withfire)
* [IonCannonPower](#ioncannonpower)
* [WithRoof](#withroof)
* [TiberiumRefinery](#tiberiumrefinery)
* [SpawnViceroid](#spawnviceroid)
* [ProductionAirdrop](#productionairdrop)
* [WithCargo](#withcargo)
* [PoisonedByTiberium](#poisonedbytiberium)
* [DamagedWithoutFoundation](#damagedwithoutfoundation)
* [ProductionQueueFromSelection](#productionqueuefromselection)
* [ThrowsShrapnel](#throwsshrapnel)
* [PaletteFromScaledPalette](#palettefromscaledpalette)
* [RepairsUnits](#repairsunits)
* [Armament](#armament)
* [RenderRangeCircle](#renderrangecircle)
* [DeathSounds](#deathsounds)
* [ParachuteAttachment](#parachuteattachment)
* [Harvester](#harvester)
* [AnnounceOnBuild](#announceonbuild)
* [Chronoshiftable](#chronoshiftable)
* [ShroudRenderer](#shroudrenderer)
* [JamsMissiles](#jamsmissiles)
* [GivesBounty](#givesbounty)
* [CreateMPPlayers](#creatempplayers)
* [OreRefinery](#orerefinery)
* [ScaredyCat](#scaredycat)
* [Bridge](#bridge)
* [ActorLostNotification](#actorlostnotification)
* [MPStartUnits](#mpstartunits)
* [Tooltip](#tooltip)
* [ParaDrop](#paradrop)
* [BridgeHut](#bridgehut)
* [RenderJammerCircle](#renderjammercircle)
* [ProductionBar](#productionbar)
* [EjectOnDeath](#ejectondeath)
* [PortableChrono](#portablechrono)
* [SelfHealing](#selfhealing)
* [SelfHealingTech](#selfhealingtech)
* [Reloads](#reloads)
* [CrushableInfantry](#crushableinfantry)
* [AnnounceOnKill](#announceonkill)
* [Burns](#burns)
* [Husk](#husk)
* [DisabledOverlay](#disabledoverlay)
* [FrozenUnderFog](#frozenunderfog)
* [HiddenUnderFog](#hiddenunderfog)
* [AutoHeal](#autoheal)
* [DemoTruck](#demotruck)
* [Invulnerable](#invulnerable)
* [Infiltratable](#infiltratable)
* [Infiltrates](#infiltrates)
* [PaletteFromRGBA](#palettefromrgba)
* [Capturable](#capturable)
* [Mine](#mine)
* [MineImmune](#mineimmune)
* [TargetableUnit](#targetableunit)
* [Valued](#valued)
* [ProximityCapturable](#proximitycapturable)
* [SeedsResource](#seedsresource)
* [RepairableNear](#repairablenear)
* [TargetableBuilding](#targetablebuilding)
* [ExternalCaptures](#externalcaptures)
* [ShroudPalette](#shroudpalette)
* [NukePaletteEffect](#nukepaletteeffect)
* [GpsWatcher](#gpswatcher)
* [GpsPower](#gpspower)
* [ChronoshiftPower](#chronoshiftpower)
* [NukePower](#nukepower)
* [SupportPowerManager](#supportpowermanager)
* [SpyPlanePower](#spyplanepower)
* [ParatroopersPower](#paratrooperspower)
* [AirstrikePower](#airstrikepower)
* [IronCurtainPower](#ironcurtainpower)
* [SupportPowerChargeBar](#supportpowerchargebar)
* [SonarPulsePower](#sonarpulsepower)
* [GivesExperience](#givesexperience)
* [CrateSpawner](#cratespawner)
* [HarvesterHuskModifier](#harvesterhuskmodifier)
* [Cargo](#cargo)
* [AppearsOnRadar](#appearsonradar)
* [Explodes](#explodes)
* [ConquestVictoryConditions](#conquestvictoryconditions)
* [MustBeDestroyed](#mustbedestroyed)
* [ConquestObjectivesPanel](#conquestobjectivespanel)
* [ScriptInvulnerable](#scriptinvulnerable)
* [LightPaletteRotator](#lightpaletterotator)
* [GainsExperience](#gainsexperience)
* [MPStartLocations](#mpstartlocations)
* [SmudgeLayer](#smudgelayer)
* [PathfinderDebugOverlay](#pathfinderdebugoverlay)
* [DomainIndex](#domainindex)
* [BuildableTerrainLayer](#buildableterrainlayer)
* [ChooseBuildTabOnSelect](#choosebuildtabonselect)
* [PlayMusicOnMapLoad](#playmusiconmapload)
* [ResourceClaimLayer](#resourceclaimlayer)
* [RadarPings](#radarpings)
* [RadarColorFromTerrain](#radarcolorfromterrain)
* [EngineerRepair](#engineerrepair)
* [EngineerRepairable](#engineerrepairable)
* [Minelayer](#minelayer)
* [AutoTarget](#autotarget)
* [AutoTargetIgnore](#autotargetignore)
* [Buildable](#buildable)
* [MadTank](#madtank)
* [RenderShroudCircle](#rendershroudcircle)
* [Sellable](#sellable)
* [CloakPaletteEffect](#cloakpaletteeffect)
* [Guard](#guard)
* [Guardable](#guardable)
* [InfiltrateForExploration](#infiltrateforexploration)
* [RenderDetectionCircle](#renderdetectioncircle)
* [MenuPaletteEffect](#menupaletteeffect)
* [Immobile](#immobile)
* [InfiltrateForCash](#infiltrateforcash)
* [StrategicPoint](#strategicpoint)
* [StrategicVictoryConditions](#strategicvictoryconditions)
* [EmitInfantryOnSell](#emitinfantryonsell)
* [GainsUnitUpgrades](#gainsunitupgrades)
* [Fake](#fake)
* [DisguiseToolTip](#disguisetooltip)
* [Disguise](#disguise)
* [IgnoresDisguise](#ignoresdisguise)
* [ChronoshiftPaletteEffect](#chronoshiftpaletteeffect)
* [C4Demolition](#c4demolition)
* [PaletteFromFile](#palettefromfile)
* [Passenger](#passenger)
* [CrateAction](#crateaction)
* [LeavesHusk](#leaveshusk)
* [BridgeLayer](#bridgelayer)
* [StartGameNotification](#startgamenotification)
* [Production](#production)
* [Exit](#exit)
* [ExternalCapturableBar](#externalcapturablebar)
* [SpawnMapActors](#spawnmapactors)
* [StoresOre](#storesore)
* [FreeActor](#freeactor)
* [Demolishable](#demolishable)
* [TransformOnCapture](#transformoncapture)
* [PrimaryBuilding](#primarybuilding)
* [Reservable](#reservable)
* [Crate](#crate)
* [RepairsBridges](#repairsbridges)
* [TakeCover](#takecover)
* [RenderInfantryProne](#renderinfantryprone)
* [DetectCloaked](#detectcloaked)
* [SupplyTruck](#supplytruck)
* [ProximityCaptor](#proximitycaptor)
* [CashTrickler](#cashtrickler)
* [RemoveImmediately](#removeimmediately)
* [PaletteFromCurrentTileset](#palettefromcurrenttileset)
* [LoadWidgetAtGameStart](#loadwidgetatgamestart)
* [TransformOnPassenger](#transformonpassenger)
* [ProvidesRadar](#providesradar)
* [JamsRadar](#jamsradar)
* [PlayerCommands](#playercommands)
* [ChatCommands](#chatcommands)
* [DevCommands](#devcommands)
* [HelpCommand](#helpcommand)
* [Transforms](#transforms)
* [VoxelNormalsPalette](#voxelnormalspalette)
* [LimitedAmmo](#limitedammo)
* [SmokeTrailWhenDamaged](#smoketrailwhendamaged)
* [TargetableSubmarine](#targetablesubmarine)
* [InfiltrateForSupportPower](#infiltrateforsupportpower)
* [Turreted](#turreted)
* [Cloak](#cloak)
* [BaseBuilding](#basebuilding)
* [RevealMapCrateAction](#revealmapcrateaction)
* [ExplodeCrateAction](#explodecrateaction)
* [LevelUpCrateAction](#levelupcrateaction)
* [HideMapCrateAction](#hidemapcrateaction)
* [GiveCashCrateAction](#givecashcrateaction)
* [ContainsCrate](#containscrate)
* [Captures](#captures)
* [ThrowsParticle](#throwsparticle)
* [CaptureNotification](#capturenotification)
* [CombatDebugOverlay](#combatdebugoverlay)
* [AcceptsSupplies](#acceptssupplies)
* [ProvidesTechPrerequisite](#providestechprerequisite)
* [BaseAttackNotifier](#baseattacknotifier)
* [TechTree](#techtree)
* [ProvidesCustomPrerequisite](#providescustomprerequisite)
* [PlaceBeacon](#placebeacon)
* [PlayerStatistics](#playerstatistics)
* [UpdatesPlayerStatistics](#updatesplayerstatistics)
* [ProductionQueue](#productionqueue)
* [HarvesterAttackNotifier](#harvesterattacknotifier)
* [PlaceBuilding](#placebuilding)
* [ClassicProductionQueue](#classicproductionqueue)
* [AllyRepair](#allyrepair)
* [ActorGroupProxy](#actorgroupproxy)
* [AttackMove](#attackmove)
* [SpawnMPUnits](#spawnmpunits)
* [AttackWander](#attackwander)
* [AttackMedic](#attackmedic)
* [AttackOmni](#attackomni)
* [AttackPopupTurreted](#attackpopupturreted)
* [AttackLeap](#attackleap)
* [AttackGarrisoned](#attackgarrisoned)
* [AttackLoyalty](#attackloyalty)
* [AttackTurreted](#attackturreted)
* [AttackCharge](#attackcharge)
* [AttackFrontal](#attackfrontal)
* [AttackFollow](#attackfollow)
* [IronCurtainable](#ironcurtainable)
* [RallyPoint](#rallypoint)
* [WaterPaletteRotation](#waterpaletterotation)
* [Contrail](#contrail)
* [BelowUnits](#belowunits)
* [Repairable](#repairable)
* [EmitCargoOnSell](#emitcargoonsell)
* [PlayerPaletteFromCurrentTileset](#playerpalettefromcurrenttileset)
* [AttackBomber](#attackbomber)
* [ExternalCapturable](#externalcapturable)
* [FogPaletteFromR8](#fogpalettefromr8)
* [PaletteFromR8](#palettefromr8)
* [Huntable](#huntable)
* [HackyAI](#hackyai)
* [FallsToEarth](#fallstoearth)
* [ReturnOnIdle](#returnonidle)
* [FlyAwayOnIdle](#flyawayonidle)
* [Plane](#plane)
* [TargetableAircraft](#targetableaircraft)
* [Aircraft](#aircraft)
* [AttackHeli](#attackheli)
* [AttackPlane](#attackplane)
* [Helicopter](#helicopter)
* [CanPowerDown](#canpowerdown)
* [LaysTerrain](#laysterrain)
* [Bib](#bib)
* [PowerManager](#powermanager)
* [ShakeOnDeath](#shakeondeath)
* [LineBuildNode](#linebuildnode)
* [CustomBuildTimeValue](#custombuildtimevalue)
* [SoundOnDamageTransition](#soundondamagetransition)
* [LineBuild](#linebuild)
* [GivesBuildableArea](#givesbuildablearea)
* [Building](#building)
* [RepairableBuilding](#repairablebuilding)
* [BaseProvider](#baseprovider)
* [CustomSellValue](#customsellvalue)
* [Wall](#wall)
* [BuildingInfluence](#buildinginfluence)
* [RequiresPower](#requirespower)
* [GiveMcvCrateAction](#givemcvcrateaction)
* [CloakCrateAction](#cloakcrateaction)
* [UnitUpgradeCrateAction](#unitupgradecrateaction)
* [SupportPowerCrateAction](#supportpowercrateaction)
* [HealUnitsCrateAction](#healunitscrateaction)
* [GiveUnitCrateAction](#giveunitcrateaction)
* [GpsDot](#gpsdot)
* [Mobile](#mobile)
* [PathFinder](#pathfinder)
* [WithSmoke](#withsmoke)
* [WithVoxelWalkerBody](#withvoxelwalkerbody)
* [RenderUnitReload](#renderunitreload)
* [WithRepairAnimation](#withrepairanimation)
* [RenderInfantry](#renderinfantry)
* [WithBuildingPlacedAnimation](#withbuildingplacedanimation)
* [WithResources](#withresources)
* [WithBuildingExplosion](#withbuildingexplosion)
* [RenderFlare](#renderflare)
* [RenderHarvester](#renderharvester)
* [WithHarvestAnimation](#withharvestanimation)
* [RenderVoxels](#rendervoxels)
* [WithCrateBody](#withcratebody)
* [WithIdleOverlay](#withidleoverlay)
* [RenderBuildingWarFactory](#renderbuildingwarfactory)
* [WithVoxelTurret](#withvoxelturret)
* [RenderLandingCraft](#renderlandingcraft)
* [WithRepairOverlay](#withrepairoverlay)
* [RenderBuildingCharge](#renderbuildingcharge)
* [RenderEditorOnly](#rendereditoronly)
* [WithTurret](#withturret)
* [WithVoxelBody](#withvoxelbody)
* [WithRotor](#withrotor)
* [RenderBuildingTurreted](#renderbuildingturreted)
* [RenderNameTag](#rendernametag)
* [WithVoxelBarrel](#withvoxelbarrel)
* [RenderInfantryPanic](#renderinfantrypanic)
* [WithMuzzleFlash](#withmuzzleflash)
* [WithShadow](#withshadow)
* [RenderBuildingSilo](#renderbuildingsilo)
* [RenderUnit](#renderunit)
* [RenderBuilding](#renderbuilding)
* [RenderBuildingWall](#renderbuildingwall)
* [RenderDisguise](#renderdisguise)
* [WithDeliveryAnimation](#withdeliveryanimation)
* [RenderGunboat](#rendergunboat)
* [WithProductionOverlay](#withproductionoverlay)
* [WithCrumbleOverlay](#withcrumbleoverlay)
* [WithDockingOverlay](#withdockingoverlay)
* [WithDeliveryOverlay](#withdeliveryoverlay)
* [WithBuildingPlacedOverlay](#withbuildingplacedoverlay)
* [ScriptTriggers](#scripttriggers)
* [LuaScriptEvents](#luascriptevents)
* [LuaScript](#luascript)
* [LuaScriptInterface](#luascriptinterface)
* [RenderSprites](#rendersprites)
* [RenderSimple](#rendersimple)
* [RejectsOrders](#rejectsorders)
* [ScreenShaker](#screenshaker)
* [ResourceLayer](#resourcelayer)
* [ScreenMap](#screenmap)
* [Country](#country)
* [ActorMap](#actormap)
* [Shroud](#shroud)
* [ResourceType](#resourcetype)
* [CreatesShroud](#createsshroud)
* [DebugPauseState](#debugpausestate)
* [Selectable](#selectable)
* [BodyOrientation](#bodyorientation)
* [ValidateOrder](#validateorder)
* [SelectionDecorations](#selectiondecorations)
* [EditorTilesetFilter](#editortilesetfilter)
* [RevealsShroud](#revealsshroud)
* [Armor](#armor)
* [EditorAppearance](#editorappearance)
* [Health](#health)
* [PlayerHighlightPalette](#playerhighlightpalette)
* [FixedColorPalette](#fixedcolorpalette)
* [FrozenActorLayer](#frozenactorlayer)
* [PlayerColorPalette](#playercolorpalette)
* [DeveloperMode](#developermode)
* [PlayerResources](#playerresources)
* [DrawLineToTarget](#drawlinetotarget)
* [D2kResourceLayer](#d2kresourcelayer)

### DeadBuildingState
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>LingerTime</td><td>20</td><td>Integer</td><td></td></tr>
</table>

### WithFire

### IonCannonPower
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>CameraActor</td><td></td><td>String</td><td>Actor to spawn when the attack starts</td></tr>
<tr><td>CameraRemoveDelay</td><td>25</td><td>Integer</td><td>Amount of time to keep the camera alive</td></tr>
<tr><td>Effect</td><td>ionsfx</td><td>String</td><td>Effect sequence to display</td></tr>
<tr><td>EffectPalette</td><td>effect</td><td>String</td><td></td></tr>
<tr><td>Weapon</td><td>IonCannon</td><td>String</td><td>Which weapon to fire</td></tr>
<tr><td>ChargeTime</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>Icon</td><td></td><td>String</td><td></td></tr>
<tr><td>Description</td><td></td><td>String</td><td></td></tr>
<tr><td>LongDesc</td><td></td><td>String</td><td></td></tr>
<tr><td>AllowMultiple</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>OneShot</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>BeginChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSound</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSound</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSound</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSound</td><td></td><td>String</td><td></td></tr>
<tr><td>DisplayTimer</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>DisplayBeacon</td><td>False</td><td>Boolean</td><td>Beacons are only supported on the Airstrike and Nuke powers</td></tr>
<tr><td>BeaconPalettePrefix</td><td>player</td><td>String</td><td></td></tr>
<tr><td>BeaconPoster</td><td></td><td>String</td><td></td></tr>
<tr><td>BeaconPosterPalette</td><td>chrome</td><td>String</td><td></td></tr>
<tr><td>DisplayRadarPing</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>RadarPingDuration</td><td>125</td><td>Integer</td><td></td></tr>
<tr><td>OrderName</td><td>IonCannonPowerInfoOrder</td><td>String</td><td></td></tr>
</table>

### WithRoof

### TiberiumRefinery
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>DockOffset</td><td>1,2</td><td>2D Integer</td><td></td></tr>
<tr><td>ShowTicks</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>TickLifetime</td><td>30</td><td>Integer</td><td></td></tr>
<tr><td>TickVelocity</td><td>2</td><td>Integer</td><td></td></tr>
<tr><td>TickRate</td><td>10</td><td>Integer</td><td></td></tr>
<tr><td>DockAngle</td><td>64</td><td>Integer</td><td></td></tr>
</table>

### SpawnViceroid
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ViceroidActor</td><td>vice</td><td>String</td><td></td></tr>
<tr><td>Probability</td><td>10</td><td>Integer</td><td></td></tr>
<tr><td>Owner</td><td>Creeps</td><td>String</td><td></td></tr>
<tr><td>InfDeath</td><td>6</td><td>String</td><td></td></tr>
</table>

### ProductionAirdrop
Deliver the unit in production via skylift.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ReadyAudio</td><td>Reinforce</td><td>String</td><td></td></tr>
<tr><td>ActorType</td><td>c17</td><td>String</td><td>Cargo aircraft used.</td></tr>
<tr><td>Produces</td><td></td><td>Multiple String</td><td>e.g. Infantry, Vehicles, Aircraft, Buildings</td></tr>
</table>

### WithCargo
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>LocalOffset</td><td></td><td>Multiple 1D World Range</td><td>Cargo position relative to turret or body. (forward, right, up) triples</td></tr>
<tr><td>DisplayTypes</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### PoisonedByTiberium
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Weapon</td><td>Tiberium</td><td>String</td><td></td></tr>
<tr><td>Resources</td><td>Tiberium,BlueTiberium</td><td>Multiple String</td><td></td></tr>
</table>

### DamagedWithoutFoundation
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Weapon</td><td>weathering</td><td>String</td><td></td></tr>
<tr><td>SafeTerrain</td><td>Concrete</td><td>Multiple String</td><td></td></tr>
<tr><td>DamageThreshold</td><td>50</td><td>Integer</td><td></td></tr>
</table>

### ProductionQueueFromSelection
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ProductionTabsWidget</td><td></td><td>String</td><td></td></tr>
</table>

### ThrowsShrapnel
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Weapons</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>Pieces</td><td>3,10</td><td>Multiple Integer</td><td></td></tr>
<tr><td>Range</td><td>2048,5120</td><td>Multiple 1D World Range</td><td></td></tr>
</table>

### PaletteFromScaledPalette
Create a palette by applying a scale and offset to the colors in another palette.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td></td><td>String</td><td>Internal palette name</td></tr>
<tr><td>BasePalette</td><td></td><td>String</td><td>The name of the palette to base off.</td></tr>
<tr><td>AllowModifiers</td><td>True</td><td>Boolean</td><td>Allow palette modifiers to change the palette.</td></tr>
<tr><td>Scale</td><td>1</td><td>Real Number</td><td>Amount to scale the base palette colors by.</td></tr>
<tr><td>Offset</td><td>0</td><td>Integer</td><td>Amount to offset the base palette colors by.</td></tr>
</table>

### RepairsUnits
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ValuePercentage</td><td>20</td><td>Integer</td><td></td></tr>
<tr><td>HpPerStep</td><td>10</td><td>Integer</td><td></td></tr>
<tr><td>Interval</td><td>24</td><td>Integer</td><td></td></tr>
</table>

### Armament
Allows you to attach weapons to the unit (use @IdentifierSuffix for > 1)
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td>primary</td><td>String</td><td></td></tr>
<tr><td>Weapon</td><td></td><td>String</td><td>Has to be defined here and in weapons.yaml.</td></tr>
<tr><td>Turret</td><td>primary</td><td>String</td><td></td></tr>
<tr><td>FireDelay</td><td>0</td><td>Integer</td><td>Time (in frames) until the weapon can fire again.</td></tr>
<tr><td>LocalOffset</td><td></td><td>Multiple 1D World Range</td><td>Muzzle position relative to turret or body. (forward, right, up) triples</td></tr>
<tr><td>LocalYaw</td><td></td><td>Multiple 1D World Angle</td><td>Muzzle yaw relative to turret or body.</td></tr>
<tr><td>Recoil</td><td>0</td><td>1D World Range</td><td>Move the turret backwards when firing.</td></tr>
<tr><td>RecoilRecovery</td><td>9</td><td>1D World Range</td><td>Recoil recovery per-frame</td></tr>
<tr><td>MuzzleSequence</td><td></td><td>String</td><td>Muzzle flash sequence to render</td></tr>
<tr><td>MuzzlePalette</td><td>effect</td><td>String</td><td>Palette to render Muzzle flash sequence in</td></tr>
<tr><td>MuzzleSplitFacings</td><td>0</td><td>Integer</td><td>Use multiple muzzle images if non-zero</td></tr>
</table>

### RenderRangeCircle
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>RangeCircleType</td><td></td><td>String</td><td></td></tr>
<tr><td>FallbackRange</td><td>0</td><td>1D World Range</td><td>Range to draw if no armaments are available</td></tr>
</table>

### DeathSounds
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>DeathSound</td><td>Die</td><td>String</td><td>Death notification voice.</td></tr>
<tr><td>VolumeMultiplier</td><td>1</td><td>Real Number</td><td>Multiply volume with this factor.</td></tr>
<tr><td>InfDeaths</td><td></td><td>Multiple String</td><td>InfDeaths that this should be used for. If empty, this will be used as the default sound.</td></tr>
</table>

### ParachuteAttachment
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ParachuteSprite</td><td>parach</td><td>String</td><td></td></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td></td></tr>
</table>

### Harvester
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>DeliveryBuildings</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>Capacity</td><td>28</td><td>Integer</td><td>How much resources it can carry.</td></tr>
<tr><td>LoadTicksPerBale</td><td>4</td><td>Integer</td><td></td></tr>
<tr><td>UnloadTicksPerBale</td><td>4</td><td>Integer</td><td>How fast it can dump it's carryage.</td></tr>
<tr><td>PipCount</td><td>7</td><td>Integer</td><td>How many squares to show the fill level.</td></tr>
<tr><td>HarvestFacings</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>Resources</td><td></td><td>Multiple String</td><td>Which resources it can harvest.</td></tr>
<tr><td>FullyLoadedSpeed</td><td>0.85</td><td>Real Number</td><td>How much it is slowed down when returning to the refinery.</td></tr>
<tr><td>SearchFromProcRadius</td><td>24</td><td>Integer</td><td>Initial search radius (in cells) from the refinery that created us.</td></tr>
<tr><td>SearchFromOrderRadius</td><td>12</td><td>Integer</td><td>Search radius (in cells) from the last harvest order location to find more resources.</td></tr>
</table>

### AnnounceOnBuild

### Chronoshiftable
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ExplodeInstead</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>ChronoshiftSound</td><td>chrono2.aud</td><td>String</td><td></td></tr>
</table>

### ShroudRenderer
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>shroud</td><td>String</td><td></td></tr>
<tr><td>Variants</td><td>shroud</td><td>Multiple String</td><td></td></tr>
<tr><td>Index</td><td>12,9,8,3,1,6,4,2,13,11,7,14</td><td>Multiple Integer</td><td>Bitfield of shroud directions for each frame. Lower four bits arecorners clockwise from TL; upper four are edges clockwise from top</td></tr>
<tr><td>UseExtendedIndex</td><td>False</td><td>Boolean</td><td>Use the upper four bits when calculating frame</td></tr>
<tr><td>ShroudColor</td><td>12</td><td>Integer</td><td>Palette index for synthesized unexplored tile</td></tr>
<tr><td>ShroudBlend</td><td>Alpha</td><td>BlendMode</td><td></td></tr>
</table>

### JamsMissiles
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Range</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>AlliedMissiles</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>Chance</td><td>100</td><td>Integer</td><td></td></tr>
</table>

### GivesBounty
You get money for playing this actor.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Percentage</td><td>10</td><td>Integer</td><td>Calculated by Cost or CustomSellValue so they have to be set to avoid crashes.</td></tr>
<tr><td>LevelMod</td><td>125</td><td>Integer</td><td>Higher ranked units give higher bounties.</td></tr>
<tr><td>Stances</td><td>Neutral,Enemy</td><td>Multiple Stance</td><td>Destroying creeps and enemies is rewarded.</td></tr>
</table>

### CreateMPPlayers

### OreRefinery
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>DockOffset</td><td>1,2</td><td>2D Integer</td><td></td></tr>
<tr><td>ShowTicks</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>TickLifetime</td><td>30</td><td>Integer</td><td></td></tr>
<tr><td>TickVelocity</td><td>2</td><td>Integer</td><td></td></tr>
<tr><td>TickRate</td><td>10</td><td>Integer</td><td></td></tr>
<tr><td>DockAngle</td><td>64</td><td>Integer</td><td></td></tr>
</table>

### ScaredyCat
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>PanicLength</td><td>250</td><td>Integer</td><td></td></tr>
<tr><td>PanicSpeedModifier</td><td>2</td><td>Real Number</td><td></td></tr>
<tr><td>AttackPanicChance</td><td>20</td><td>Integer</td><td></td></tr>
</table>

### Bridge
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Long</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>RepairPropagationDelay</td><td>20</td><td>Integer</td><td>Delay (in ticks) between repairing adjacent spans in long bridges</td></tr>
<tr><td>Template</td><td>0</td><td>UInt16</td><td></td></tr>
<tr><td>DamagedTemplate</td><td>0</td><td>UInt16</td><td></td></tr>
<tr><td>DestroyedTemplate</td><td>0</td><td>UInt16</td><td></td></tr>
<tr><td>DestroyedPlusNorthTemplate</td><td>0</td><td>UInt16</td><td></td></tr>
<tr><td>DestroyedPlusSouthTemplate</td><td>0</td><td>UInt16</td><td></td></tr>
<tr><td>DestroyedPlusBothTemplate</td><td>0</td><td>UInt16</td><td></td></tr>
<tr><td>ShorePieces</td><td>br1,br2</td><td>Multiple String</td><td></td></tr>
<tr><td>NorthOffset</td><td></td><td>Multiple Integer</td><td></td></tr>
<tr><td>SouthOffset</td><td></td><td>Multiple Integer</td><td></td></tr>
</table>

### ActorLostNotification
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Notification</td><td>UnitLost</td><td>String</td><td></td></tr>
<tr><td>NotifyAll</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### MPStartUnits
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Class</td><td>none</td><td>String</td><td></td></tr>
<tr><td>Races</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>BaseActor</td><td></td><td>String</td><td></td></tr>
<tr><td>SupportActors</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>InnerSupportRadius</td><td>2</td><td>Integer</td><td>Inner radius for spawning support actors</td></tr>
<tr><td>OuterSupportRadius</td><td>4</td><td>Integer</td><td>Outer radius for spawning support actors</td></tr>
</table>

### Tooltip
Shown in the build palette widget.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Description</td><td></td><td>String</td><td></td></tr>
<tr><td>Name</td><td></td><td>String</td><td></td></tr>
<tr><td>Icon</td><td>icon</td><td>String</td><td>Sequence of the actor that contains the cameo.</td></tr>
</table>

### ParaDrop
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>LZRange</td><td>4</td><td>Integer</td><td></td></tr>
<tr><td>ChuteSound</td><td>chute1.aud</td><td>String</td><td></td></tr>
</table>

### BridgeHut

### RenderJammerCircle

### ProductionBar
Visualizes the remaining build time of actor produced here.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ProductionType</td><td></td><td>String</td><td>Production queue type, for actors with multiple queues.</td></tr>
</table>

### EjectOnDeath
Eject a ground soldier or a paratrooper while in the air.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>PilotActor</td><td>E1</td><td>String</td><td></td></tr>
<tr><td>SuccessRate</td><td>50</td><td>Integer</td><td></td></tr>
<tr><td>ChuteSound</td><td>chute1.aud</td><td>String</td><td></td></tr>
<tr><td>EjectInAir</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>EjectOnGround</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### PortableChrono
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ChargeTime</td><td>20</td><td>Integer</td><td>Cooldown in seconds until the unit can teleport.</td></tr>
<tr><td>HasDistanceLimit</td><td>True</td><td>Boolean</td><td>Can the unit teleport only a certain distance?</td></tr>
<tr><td>MaxDistance</td><td>12</td><td>Integer</td><td>The maximum distance in cells this unit can teleport (only used if HasDistanceLimit = true).</td></tr>
<tr><td>ChronoshiftSound</td><td>chrotnk1.aud</td><td>String</td><td>Sound to play when teleporting.</td></tr>
</table>

### SelfHealing
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Step</td><td>5</td><td>Integer</td><td></td></tr>
<tr><td>Ticks</td><td>5</td><td>Integer</td><td></td></tr>
<tr><td>HealIfBelow</td><td>0.5</td><td>Real Number</td><td></td></tr>
<tr><td>DamageCooldown</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>RequiresTech</td><td></td><td>String</td><td></td></tr>
</table>

### SelfHealingTech
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Type</td><td></td><td>String</td><td></td></tr>
</table>

### Reloads
Unit will reload its limited ammo itself.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Count</td><td>0</td><td>Integer</td><td>How much ammo is reloaded after a certain period.</td></tr>
<tr><td>Period</td><td>50</td><td>Integer</td><td>How long it takes to do so.</td></tr>
<tr><td>ResetOnFire</td><td>False</td><td>Boolean</td><td>Whether or not reload counter should be reset when ammo has been fired.</td></tr>
</table>

### CrushableInfantry
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>CrushSound</td><td>squish2.aud</td><td>String</td><td></td></tr>
<tr><td>CorpseSequence</td><td>die-crushed</td><td>String</td><td></td></tr>
<tr><td>CrushClasses</td><td>infantry</td><td>Multiple String</td><td></td></tr>
<tr><td>WarnProbability</td><td>75</td><td>Integer</td><td></td></tr>
</table>

### AnnounceOnKill

### Burns
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Anim</td><td>1</td><td>String</td><td></td></tr>
<tr><td>Damage</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>Interval</td><td>8</td><td>Integer</td><td></td></tr>
</table>

### Husk
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>AllowedTerrain</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### DisabledOverlay
Use together with CanPowerDown/RequiresPower on buildings or Husk for vehicles.

### FrozenUnderFog
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>StartsRevealed</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### HiddenUnderFog

### AutoHeal
Used together with AttackMedic: to make the healer do it's job automatically to nearby units.

### DemoTruck

### Invulnerable

### Infiltratable
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Type</td><td></td><td>String</td><td></td></tr>
</table>

### Infiltrates
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Types</td><td>Cash,SupportPower,Exploration</td><td>Multiple String</td><td></td></tr>
</table>

### PaletteFromRGBA
Creates a single color palette without any base palette file.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td></td><td>String</td><td>internal palette name</td></tr>
<tr><td>Tileset</td><td></td><td>String</td><td>If defined, load the palette only for this tileset.</td></tr>
<tr><td>R</td><td>0</td><td>Integer</td><td>red color component</td></tr>
<tr><td>G</td><td>0</td><td>Integer</td><td>green color component</td></tr>
<tr><td>B</td><td>0</td><td>Integer</td><td>blue color component</td></tr>
<tr><td>A</td><td>255</td><td>Integer</td><td>alpha channel (transparency)</td></tr>
<tr><td>AllowModifiers</td><td>True</td><td>Boolean</td><td></td></tr>
</table>

### Capturable
This actor can be captured by a unit with Captures: trait.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Type</td><td>building</td><td>String</td><td>Type of actor (the Captures: trait defines what Types it can capture).</td></tr>
<tr><td>AllowAllies</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>AllowNeutral</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>AllowEnemies</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>CaptureThreshold</td><td>0.5</td><td>Real Number</td><td>Health percentage the target must be at (or below) before it can be captured.</td></tr>
<tr><td>CancelActivity</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### Mine
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>CrushClasses</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>AvoidFriendly</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>DetonateClasses</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### MineImmune

### TargetableUnit
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>TargetTypes</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>RequiresForceFire</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### Valued
How much the unit is worth.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Cost</td><td>0</td><td>Integer</td><td>Used in production, but also for bounties so remember to set it > 0 even for NPCs.</td></tr>
</table>

### ProximityCapturable
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Permanent</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>Range</td><td>5</td><td>Integer</td><td></td></tr>
<tr><td>MustBeClear</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>CaptorTypes</td><td>Vehicle,Tank,Infantry</td><td>Multiple String</td><td></td></tr>
</table>

### SeedsResource
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Interval</td><td>75</td><td>Integer</td><td></td></tr>
<tr><td>ResourceType</td><td>Ore</td><td>String</td><td></td></tr>
<tr><td>MaxRange</td><td>100</td><td>Integer</td><td></td></tr>
<tr><td>AnimationInterval</td><td>750</td><td>Integer</td><td></td></tr>
</table>

### RepairableNear
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Buildings</td><td>spen,syrd</td><td>Multiple String</td><td></td></tr>
<tr><td>CloseEnough</td><td>4</td><td>Integer</td><td></td></tr>
</table>

### TargetableBuilding
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>TargetTypes</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>RequiresForceFire</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### ExternalCaptures
This actor can capture other actors which have the ExternalCapturable: trait.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>CaptureTypes</td><td>building</td><td>Multiple String</td><td>Types of actors that it can capture, as long as the type also exists in the ExternalCapturable Type: trait.</td></tr>
<tr><td>ConsumeActor</td><td>False</td><td>Boolean</td><td>Destroy the unit after capturing.</td></tr>
</table>

### ShroudPalette
Adds the hard-coded shroud palette to the game
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td>shroud</td><td>String</td><td>Internal palette name</td></tr>
<tr><td>Fog</td><td>False</td><td>Boolean</td><td>Palette type</td></tr>
</table>

### NukePaletteEffect

### GpsWatcher

### GpsPower
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>RevealDelay</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>ChargeTime</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>Icon</td><td></td><td>String</td><td></td></tr>
<tr><td>Description</td><td></td><td>String</td><td></td></tr>
<tr><td>LongDesc</td><td></td><td>String</td><td></td></tr>
<tr><td>AllowMultiple</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>OneShot</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>BeginChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSound</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSound</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSound</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSound</td><td></td><td>String</td><td></td></tr>
<tr><td>DisplayTimer</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>DisplayBeacon</td><td>False</td><td>Boolean</td><td>Beacons are only supported on the Airstrike and Nuke powers</td></tr>
<tr><td>BeaconPalettePrefix</td><td>player</td><td>String</td><td></td></tr>
<tr><td>BeaconPoster</td><td></td><td>String</td><td></td></tr>
<tr><td>BeaconPosterPalette</td><td>chrome</td><td>String</td><td></td></tr>
<tr><td>DisplayRadarPing</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>RadarPingDuration</td><td>125</td><td>Integer</td><td></td></tr>
<tr><td>OrderName</td><td>GpsPowerInfoOrder</td><td>String</td><td></td></tr>
</table>

### ChronoshiftPower
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Range</td><td>1</td><td>Integer</td><td>Cells</td></tr>
<tr><td>Duration</td><td>30</td><td>Integer</td><td>Seconds</td></tr>
<tr><td>KillCargo</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>ChargeTime</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>Icon</td><td></td><td>String</td><td></td></tr>
<tr><td>Description</td><td></td><td>String</td><td></td></tr>
<tr><td>LongDesc</td><td></td><td>String</td><td></td></tr>
<tr><td>AllowMultiple</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>OneShot</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>BeginChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSound</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSound</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSound</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSound</td><td></td><td>String</td><td></td></tr>
<tr><td>DisplayTimer</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>DisplayBeacon</td><td>False</td><td>Boolean</td><td>Beacons are only supported on the Airstrike and Nuke powers</td></tr>
<tr><td>BeaconPalettePrefix</td><td>player</td><td>String</td><td></td></tr>
<tr><td>BeaconPoster</td><td></td><td>String</td><td></td></tr>
<tr><td>BeaconPosterPalette</td><td>chrome</td><td>String</td><td></td></tr>
<tr><td>DisplayRadarPing</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>RadarPingDuration</td><td>125</td><td>Integer</td><td></td></tr>
<tr><td>OrderName</td><td>ChronoshiftPowerInfoOrder</td><td>String</td><td></td></tr>
</table>

### NukePower
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>MissileWeapon</td><td></td><td>String</td><td></td></tr>
<tr><td>SpawnOffset</td><td>0,0,0</td><td>3D World Vector</td><td></td></tr>
<tr><td>FlightDelay</td><td>400</td><td>Integer</td><td>Travel time - split equally between ascent and descent</td></tr>
<tr><td>FlightVelocity</td><td>512</td><td>1D World Range</td><td>Visual ascent velocity in WRange / tick</td></tr>
<tr><td>SkipAscent</td><td>False</td><td>Boolean</td><td>Descend immediately on the target, with half the FlightDelay</td></tr>
<tr><td>BeaconRemoveAdvance</td><td>25</td><td>Integer</td><td>Amount of time before detonation to remove the beacon</td></tr>
<tr><td>CameraActor</td><td></td><td>String</td><td>Actor to spawn before detonation</td></tr>
<tr><td>CameraSpawnAdvance</td><td>25</td><td>Integer</td><td>Amount of time before detonation to spawn the camera</td></tr>
<tr><td>CameraRemoveDelay</td><td>25</td><td>Integer</td><td>Amount of time after detonation to remove the camera</td></tr>
<tr><td>ChargeTime</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>Icon</td><td></td><td>String</td><td></td></tr>
<tr><td>Description</td><td></td><td>String</td><td></td></tr>
<tr><td>LongDesc</td><td></td><td>String</td><td></td></tr>
<tr><td>AllowMultiple</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>OneShot</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>BeginChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSound</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSound</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSound</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSound</td><td></td><td>String</td><td></td></tr>
<tr><td>DisplayTimer</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>DisplayBeacon</td><td>False</td><td>Boolean</td><td>Beacons are only supported on the Airstrike and Nuke powers</td></tr>
<tr><td>BeaconPalettePrefix</td><td>player</td><td>String</td><td></td></tr>
<tr><td>BeaconPoster</td><td></td><td>String</td><td></td></tr>
<tr><td>BeaconPosterPalette</td><td>chrome</td><td>String</td><td></td></tr>
<tr><td>DisplayRadarPing</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>RadarPingDuration</td><td>125</td><td>Integer</td><td></td></tr>
<tr><td>OrderName</td><td>NukePowerInfoOrder</td><td>String</td><td></td></tr>
</table>

### SupportPowerManager

### SpyPlanePower
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>RevealTime</td><td>6</td><td>Integer</td><td></td></tr>
<tr><td>ChargeTime</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>Icon</td><td></td><td>String</td><td></td></tr>
<tr><td>Description</td><td></td><td>String</td><td></td></tr>
<tr><td>LongDesc</td><td></td><td>String</td><td></td></tr>
<tr><td>AllowMultiple</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>OneShot</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>BeginChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSound</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSound</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSound</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSound</td><td></td><td>String</td><td></td></tr>
<tr><td>DisplayTimer</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>DisplayBeacon</td><td>False</td><td>Boolean</td><td>Beacons are only supported on the Airstrike and Nuke powers</td></tr>
<tr><td>BeaconPalettePrefix</td><td>player</td><td>String</td><td></td></tr>
<tr><td>BeaconPoster</td><td></td><td>String</td><td></td></tr>
<tr><td>BeaconPosterPalette</td><td>chrome</td><td>String</td><td></td></tr>
<tr><td>DisplayRadarPing</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>RadarPingDuration</td><td>125</td><td>Integer</td><td></td></tr>
<tr><td>OrderName</td><td>SpyPlanePowerInfoOrder</td><td>String</td><td></td></tr>
</table>

### ParatroopersPower
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>DropItems</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>UnitType</td><td>badr</td><td>String</td><td></td></tr>
<tr><td>FlareType</td><td>flare</td><td>String</td><td></td></tr>
<tr><td>FlareTime</td><td>3000</td><td>Integer</td><td></td></tr>
<tr><td>ChargeTime</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>Icon</td><td></td><td>String</td><td></td></tr>
<tr><td>Description</td><td></td><td>String</td><td></td></tr>
<tr><td>LongDesc</td><td></td><td>String</td><td></td></tr>
<tr><td>AllowMultiple</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>OneShot</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>BeginChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSound</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSound</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSound</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSound</td><td></td><td>String</td><td></td></tr>
<tr><td>DisplayTimer</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>DisplayBeacon</td><td>False</td><td>Boolean</td><td>Beacons are only supported on the Airstrike and Nuke powers</td></tr>
<tr><td>BeaconPalettePrefix</td><td>player</td><td>String</td><td></td></tr>
<tr><td>BeaconPoster</td><td></td><td>String</td><td></td></tr>
<tr><td>BeaconPosterPalette</td><td>chrome</td><td>String</td><td></td></tr>
<tr><td>DisplayRadarPing</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>RadarPingDuration</td><td>125</td><td>Integer</td><td></td></tr>
<tr><td>OrderName</td><td>ParatroopersPowerInfoOrder</td><td>String</td><td></td></tr>
</table>

### AirstrikePower
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>UnitType</td><td>badr.bomber</td><td>String</td><td></td></tr>
<tr><td>SquadSize</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>SquadOffset</td><td>-1536,1536,0</td><td>3D World Vector</td><td></td></tr>
<tr><td>QuantizedFacings</td><td>32</td><td>Integer</td><td></td></tr>
<tr><td>Cordon</td><td>5120</td><td>1D World Range</td><td></td></tr>
<tr><td>FlareActor</td><td></td><td>String</td><td>Actor to spawn when the aircraft first enter the map</td></tr>
<tr><td>FlareRemoveDelay</td><td>25</td><td>Integer</td><td>Amount of time to keep the flare alive after the aircraft have finished attacking</td></tr>
<tr><td>CameraActor</td><td></td><td>String</td><td>Actor to spawn when the aircraft start attacking</td></tr>
<tr><td>CameraRemoveDelay</td><td>25</td><td>Integer</td><td>Amount of time to keep the camera alive after the aircraft have finished attacking</td></tr>
<tr><td>BeaconDistanceOffset</td><td>6144</td><td>1D World Range</td><td>Weapon range offset to apply during the beacon clock calculation</td></tr>
<tr><td>ChargeTime</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>Icon</td><td></td><td>String</td><td></td></tr>
<tr><td>Description</td><td></td><td>String</td><td></td></tr>
<tr><td>LongDesc</td><td></td><td>String</td><td></td></tr>
<tr><td>AllowMultiple</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>OneShot</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>BeginChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSound</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSound</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSound</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSound</td><td></td><td>String</td><td></td></tr>
<tr><td>DisplayTimer</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>DisplayBeacon</td><td>False</td><td>Boolean</td><td>Beacons are only supported on the Airstrike and Nuke powers</td></tr>
<tr><td>BeaconPalettePrefix</td><td>player</td><td>String</td><td></td></tr>
<tr><td>BeaconPoster</td><td></td><td>String</td><td></td></tr>
<tr><td>BeaconPosterPalette</td><td>chrome</td><td>String</td><td></td></tr>
<tr><td>DisplayRadarPing</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>RadarPingDuration</td><td>125</td><td>Integer</td><td></td></tr>
<tr><td>OrderName</td><td>AirstrikePowerInfoOrder</td><td>String</td><td></td></tr>
</table>

### IronCurtainPower
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Duration</td><td>10</td><td>Integer</td><td>Seconds</td></tr>
<tr><td>Range</td><td>1</td><td>Integer</td><td>Cells</td></tr>
<tr><td>IronCurtainSound</td><td>ironcur9.aud</td><td>String</td><td></td></tr>
<tr><td>ChargeTime</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>Icon</td><td></td><td>String</td><td></td></tr>
<tr><td>Description</td><td></td><td>String</td><td></td></tr>
<tr><td>LongDesc</td><td></td><td>String</td><td></td></tr>
<tr><td>AllowMultiple</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>OneShot</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>BeginChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSound</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSound</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSound</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSound</td><td></td><td>String</td><td></td></tr>
<tr><td>DisplayTimer</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>DisplayBeacon</td><td>False</td><td>Boolean</td><td>Beacons are only supported on the Airstrike and Nuke powers</td></tr>
<tr><td>BeaconPalettePrefix</td><td>player</td><td>String</td><td></td></tr>
<tr><td>BeaconPoster</td><td></td><td>String</td><td></td></tr>
<tr><td>BeaconPosterPalette</td><td>chrome</td><td>String</td><td></td></tr>
<tr><td>DisplayRadarPing</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>RadarPingDuration</td><td>125</td><td>Integer</td><td></td></tr>
<tr><td>OrderName</td><td>IronCurtainPowerInfoOrder</td><td>String</td><td></td></tr>
</table>

### SupportPowerChargeBar

### SonarPulsePower
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ChargeTime</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>Icon</td><td></td><td>String</td><td></td></tr>
<tr><td>Description</td><td></td><td>String</td><td></td></tr>
<tr><td>LongDesc</td><td></td><td>String</td><td></td></tr>
<tr><td>AllowMultiple</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>OneShot</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>BeginChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSound</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSound</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSound</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSound</td><td></td><td>String</td><td></td></tr>
<tr><td>DisplayTimer</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>DisplayBeacon</td><td>False</td><td>Boolean</td><td>Beacons are only supported on the Airstrike and Nuke powers</td></tr>
<tr><td>BeaconPalettePrefix</td><td>player</td><td>String</td><td></td></tr>
<tr><td>BeaconPoster</td><td></td><td>String</td><td></td></tr>
<tr><td>BeaconPosterPalette</td><td>chrome</td><td>String</td><td></td></tr>
<tr><td>DisplayRadarPing</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>RadarPingDuration</td><td>125</td><td>Integer</td><td></td></tr>
<tr><td>OrderName</td><td>SonarPulsePowerInfoOrder</td><td>String</td><td></td></tr>
</table>

### GivesExperience
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Experience</td><td>-1</td><td>Integer</td><td>If -1, use the value of the unit cost.</td></tr>
</table>

### CrateSpawner
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Minimum</td><td>1</td><td>Integer</td><td>Minimum number of crates</td></tr>
<tr><td>Maximum</td><td>255</td><td>Integer</td><td>Maximum number of crates</td></tr>
<tr><td>SpawnInterval</td><td>180</td><td>Integer</td><td>Average time (seconds) between crate spawn</td></tr>
<tr><td>ValidGround</td><td>Clear,Rough,Road,Ore,Beach</td><td>Multiple String</td><td>Which terrain types can we drop on?</td></tr>
<tr><td>ValidWater</td><td>Water</td><td>Multiple String</td><td>Which terrain types count as water?</td></tr>
<tr><td>WaterChance</td><td>0.2</td><td>Real Number</td><td>Chance of generating a water crate instead of a land crate</td></tr>
<tr><td>DeliveryAircraft</td><td></td><td>String</td><td>If a DeliveryAircraft: is specified, then this actor will deliver crates</td></tr>
<tr><td>CrateActors</td><td>crate</td><td>Multiple String</td><td>Crate actors to drop</td></tr>
<tr><td>CrateActorShares</td><td>10</td><td>Multiple Integer</td><td>Chance of each crate actor spawning</td></tr>
</table>

### HarvesterHuskModifier
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>FullHuskActor</td><td></td><td>String</td><td></td></tr>
<tr><td>FullnessThreshold</td><td>50</td><td>Integer</td><td></td></tr>
</table>

### Cargo
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>MaxWeight</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>PipCount</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>Types</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>InitialUnits</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### AppearsOnRadar
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>UseLocation</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### Explodes
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Weapon</td><td>UnitExplode</td><td>String</td><td></td></tr>
<tr><td>EmptyWeapon</td><td>UnitExplode</td><td>String</td><td></td></tr>
<tr><td>Chance</td><td>100</td><td>Integer</td><td></td></tr>
<tr><td>InfDeath</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### ConquestVictoryConditions
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>NotificationDelay</td><td>1500</td><td>Integer</td><td>Milliseconds</td></tr>
</table>

### MustBeDestroyed
Tag trait for things that must be destroyed for a short game to end.

### ConquestObjectivesPanel
Provides game mode information for players/observers.
Goes on WorldActor - observers don't have a player it can live on.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ObjectivesPanel</td><td></td><td>String</td><td></td></tr>
</table>

### ScriptInvulnerable
Allows map scripts to make this actor invulnerable via actor.Invulnerable = true.

### LightPaletteRotator
Palette effect used for blinking "animations" on actors.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ExcludePalettes</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### GainsExperience
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>CostThreshold</td><td>2,4,8,16</td><td>Multiple Real Number</td><td>XP requirements for each level, as multiples of our own cost.</td></tr>
<tr><td>FirepowerModifier</td><td>1.1,1.15,1.2,1.5</td><td>Multiple Real Number</td><td></td></tr>
<tr><td>ArmorModifier</td><td>1.1,1.2,1.3,1.5</td><td>Multiple Real Number</td><td></td></tr>
<tr><td>SpeedModifier</td><td>1.1,1.15,1.2,1.5</td><td>Multiple Real Number</td><td></td></tr>
<tr><td>ChevronPalette</td><td>effect</td><td>String</td><td></td></tr>
<tr><td>LevelUpPalette</td><td>effect</td><td>String</td><td></td></tr>
</table>

### MPStartLocations
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>InitialExploreRange</td><td>5120</td><td>1D World Range</td><td></td></tr>
</table>

### SmudgeLayer
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Type</td><td>Scorch</td><td>String</td><td></td></tr>
<tr><td>Sequence</td><td>scorch</td><td>String</td><td></td></tr>
<tr><td>SmokePercentage</td><td>25</td><td>Integer</td><td></td></tr>
<tr><td>SmokeType</td><td>smoke_m</td><td>String</td><td></td></tr>
</table>

### PathfinderDebugOverlay

### DomainIndex

### BuildableTerrainLayer

### ChooseBuildTabOnSelect

### PlayMusicOnMapLoad
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Music</td><td></td><td>String</td><td></td></tr>
<tr><td>Loop</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### ResourceClaimLayer

### RadarPings
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>FromRadius</td><td>200</td><td>Integer</td><td></td></tr>
<tr><td>ToRadius</td><td>15</td><td>Integer</td><td></td></tr>
<tr><td>ShrinkSpeed</td><td>4</td><td>Integer</td><td></td></tr>
<tr><td>RotationSpeed</td><td>0.12</td><td>Real Number</td><td></td></tr>
</table>

### RadarColorFromTerrain
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Terrain</td><td></td><td>String</td><td></td></tr>
</table>

### EngineerRepair

### EngineerRepairable

### Minelayer
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Mine</td><td>minv</td><td>String</td><td></td></tr>
<tr><td>RearmBuildings</td><td>fix</td><td>Multiple String</td><td></td></tr>
<tr><td>MinefieldDepth</td><td>1.5</td><td>Real Number</td><td></td></tr>
</table>

### AutoTarget
The actor will automatically engage the enemy when it is in range.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>AllowMovement</td><td>True</td><td>Boolean</td><td>It will try to hunt down the enemy if it is not set to defend.</td></tr>
<tr><td>ScanRadius</td><td>-1</td><td>Integer</td><td>Set to a value >1 to override weapons maximum range for this.</td></tr>
<tr><td>InitialStance</td><td>AttackAnything</td><td>UnitStance</td><td></td></tr>
<tr><td>MinimumScanTimeInterval</td><td>3</td><td>Integer</td><td>Ticks to wait until next AutoTarget: attempt.</td></tr>
<tr><td>MaximumScanTimeInterval</td><td>8</td><td>Integer</td><td>Ticks to wait until next AutoTarget: attempt.</td></tr>
<tr><td>TargetWhenIdle</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>TargetWhenDamaged</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>EnableStances</td><td>True</td><td>Boolean</td><td></td></tr>
</table>

### AutoTargetIgnore
Will not get automatically targeted by enemy (like walls)

### Buildable
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Prerequisites</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>Owner</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>Queue</td><td></td><td>String</td><td></td></tr>
<tr><td>BuildLimit</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>BuildPaletteOrder</td><td>9999</td><td>Integer</td><td></td></tr>
<tr><td>Hotkey</td><td>UNKNOWN None</td><td>Hotkey</td><td></td></tr>
</table>

### MadTank
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ThumpSequence</td><td>piston</td><td>String</td><td></td></tr>
<tr><td>ThumpInterval</td><td>8</td><td>Integer</td><td></td></tr>
<tr><td>ThumpDamageWeapon</td><td>MADTankThump</td><td>String</td><td></td></tr>
<tr><td>ThumpShakeIntensity</td><td>3</td><td>Integer</td><td></td></tr>
<tr><td>ThumpShakeMultiplier</td><td>1,0</td><td>2D Real Number</td><td></td></tr>
<tr><td>ThumpShakeTime</td><td>10</td><td>Integer</td><td></td></tr>
<tr><td>ChargeDelay</td><td>96</td><td>Integer</td><td></td></tr>
<tr><td>ChargeSound</td><td>madchrg2.aud</td><td>String</td><td></td></tr>
<tr><td>DetonationDelay</td><td>42</td><td>Integer</td><td></td></tr>
<tr><td>DetonationSound</td><td>madexplo.aud</td><td>String</td><td></td></tr>
<tr><td>DetonationWeapon</td><td>MADTankDetonate</td><td>String</td><td></td></tr>
<tr><td>DriverActor</td><td>e1</td><td>String</td><td></td></tr>
</table>

### RenderShroudCircle

### Sellable
Building can be sold
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>RefundPercent</td><td>50</td><td>Integer</td><td></td></tr>
</table>

### CloakPaletteEffect

### Guard

### Guardable
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Range</td><td>2</td><td>Integer</td><td></td></tr>
</table>

### InfiltrateForExploration

### RenderDetectionCircle

### MenuPaletteEffect
Fades the world from/to black at the start/end of the game, and can (optionally) desaturate the world
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>FadeLength</td><td>10</td><td>Integer</td><td>Time (in ticks) to fade between states</td></tr>
<tr><td>Effect</td><td>None</td><td>EffectType</td><td>Effect style to fade to. Accepts values of None or Desaturated</td></tr>
</table>

### Immobile
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>OccupiesSpace</td><td>True</td><td>Boolean</td><td></td></tr>
</table>

### InfiltrateForCash
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Percentage</td><td>50</td><td>Integer</td><td></td></tr>
<tr><td>Minimum</td><td>500</td><td>Integer</td><td></td></tr>
<tr><td>SoundToVictim</td><td>credit1.aud</td><td>String</td><td></td></tr>
</table>

### StrategicPoint

### StrategicVictoryConditions
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>TicksToHold</td><td>7500</td><td>Integer</td><td></td></tr>
<tr><td>ResetOnHoldLost</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>RatioRequired</td><td>0.5</td><td>Real Number</td><td></td></tr>
</table>

### EmitInfantryOnSell
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ValuePercent</td><td>40</td><td>Real Number</td><td></td></tr>
<tr><td>MinHpPercent</td><td>30</td><td>Real Number</td><td></td></tr>
<tr><td>ActorTypes</td><td>e1</td><td>Multiple String</td><td></td></tr>
</table>

### GainsUnitUpgrades
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>FirepowerMaxLevel</td><td>15</td><td>Integer</td><td></td></tr>
<tr><td>FirepowerModifier</td><td>0.2</td><td>Real Number</td><td></td></tr>
<tr><td>ArmorMaxLevel</td><td>15</td><td>Integer</td><td></td></tr>
<tr><td>ArmorModifier</td><td>0.2</td><td>Real Number</td><td></td></tr>
<tr><td>SpeedMaxLevel</td><td>15</td><td>Integer</td><td></td></tr>
<tr><td>SpeedModifier</td><td>0.2</td><td>Real Number</td><td></td></tr>
</table>

### Fake

### DisguiseToolTip
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Description</td><td></td><td>String</td><td></td></tr>
<tr><td>Name</td><td></td><td>String</td><td></td></tr>
<tr><td>Icon</td><td>icon</td><td>String</td><td>Sequence of the actor that contains the cameo.</td></tr>
</table>

### Disguise

### IgnoresDisguise

### ChronoshiftPaletteEffect

### C4Demolition
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>C4Delay</td><td>45</td><td>Integer</td><td></td></tr>
</table>

### PaletteFromFile
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td></td><td>String</td><td>internal palette name</td></tr>
<tr><td>Tileset</td><td></td><td>String</td><td>If defined, load the palette only for this tileset.</td></tr>
<tr><td>Filename</td><td></td><td>String</td><td>filename to load</td></tr>
<tr><td>ShadowIndex</td><td></td><td>Multiple Integer</td><td>Map listed indices to shadow. Ignores previous color.</td></tr>
<tr><td>AllowModifiers</td><td>True</td><td>Boolean</td><td></td></tr>
</table>

### Passenger
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>CargoType</td><td></td><td>String</td><td></td></tr>
<tr><td>PipType</td><td>Green</td><td>PipType</td><td></td></tr>
<tr><td>Weight</td><td>1</td><td>Integer</td><td></td></tr>
</table>

### CrateAction
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>SelectionShares</td><td>10</td><td>Integer</td><td>Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td>Effect</td><td></td><td>String</td><td>An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td>Palette to draw the animation in.</td></tr>
<tr><td>Notification</td><td></td><td>String</td><td>Audio clip to play when the crate is collected.</td></tr>
<tr><td>ExcludedActorTypes</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### LeavesHusk
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>HuskActor</td><td></td><td>String</td><td></td></tr>
</table>

### BridgeLayer
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Bridges</td><td>bridge1,bridge2</td><td>Multiple String</td><td></td></tr>
</table>

### StartGameNotification
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Notification</td><td>StartGame</td><td>String</td><td></td></tr>
</table>

### Production
This unit has access to build queues.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Produces</td><td></td><td>Multiple String</td><td>e.g. Infantry, Vehicles, Aircraft, Buildings</td></tr>
</table>

### Exit
Where the unit should leave the building. Multiples are allowed if IDs are added: Exit@2, ...
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>SpawnOffset</td><td>0,0,0</td><td>3D World Vector</td><td>Offset at which that the exiting actor is spawned</td></tr>
<tr><td>ExitCell</td><td>0,0</td><td>2D Cell Vector</td><td>Cell offset where the exiting actor enters the ActorMap</td></tr>
<tr><td>Facing</td><td>-1</td><td>Integer</td><td></td></tr>
<tr><td>MoveIntoWorld</td><td>True</td><td>Boolean</td><td></td></tr>
</table>

### ExternalCapturableBar
Visualize the remaining CaptureCompleteTime from ExternalCapturable: trait.

### SpawnMapActors

### StoresOre
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>PipCount</td><td>0</td><td>Integer</td><td>Number of little squares used to display how filled unit is.</td></tr>
<tr><td>PipColor</td><td>Yellow</td><td>PipType</td><td></td></tr>
<tr><td>Capacity</td><td>0</td><td>Integer</td><td></td></tr>
</table>

### FreeActor
Player recives a unit for free once the building is placed. This also works for structures.
If you want more than one unit to appear copy this section and assign IDs like FreeActor@2, ...
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Actor</td><td></td><td>String</td><td>Name of actor (use HARV if this trait is for refineries)</td></tr>
<tr><td>InitialActivity</td><td></td><td>String</td><td>What the unit should start doing. Warning: If this is not a harvesterit will break if you use FindResources.</td></tr>
<tr><td>SpawnOffset</td><td>0,0</td><td>2D Integer</td><td>Offset relative to structure-center in 2D (e.g. 1, 2)</td></tr>
<tr><td>Facing</td><td>0</td><td>Integer</td><td>Which direction the unit should face.</td></tr>
</table>

### Demolishable
Handle demolitions from C4 explosives.

### TransformOnCapture
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>IntoActor</td><td></td><td>String</td><td></td></tr>
<tr><td>ForceHealthPercentage</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>SkipMakeAnims</td><td>True</td><td>Boolean</td><td></td></tr>
</table>

### PrimaryBuilding
Used together with ClassicProductionQueue.

### Reservable

### Crate
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Lifetime</td><td>5</td><td>Integer</td><td></td></tr>
<tr><td>TerrainTypes</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### RepairsBridges

### TakeCover
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ProneTime</td><td>100</td><td>Integer</td><td></td></tr>
<tr><td>ProneDamage</td><td>0.5</td><td>Real Number</td><td></td></tr>
<tr><td>ProneSpeed</td><td>0.5</td><td>Real Number</td><td></td></tr>
<tr><td>ProneOffset</td><td>85,0,-171</td><td>3D World Vector</td><td></td></tr>
<tr><td>Turret</td><td>primary</td><td>String</td><td></td></tr>
<tr><td>ROT</td><td>255</td><td>Integer</td><td>Rate of Turning</td></tr>
<tr><td>InitialFacing</td><td>128</td><td>Integer</td><td></td></tr>
<tr><td>AlignWhenIdle</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td>Muzzle position relative to turret or body. (forward, right, up) triples</td></tr>
</table>

### RenderInfantryProne
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>MinIdleWaitTicks</td><td>30</td><td>Integer</td><td></td></tr>
<tr><td>MaxIdleWaitTicks</td><td>110</td><td>Integer</td><td></td></tr>
<tr><td>SpawnsCorpse</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>IdleAnimations</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>StandAnimations</td><td>stand</td><td>Multiple String</td><td></td></tr>
<tr><td>Image</td><td></td><td>String</td><td>Defaults to the actor name.</td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name</td></tr>
<tr><td>PlayerPalette</td><td>player</td><td>String</td><td>Custom PlayerColorPalette: BaseName</td></tr>
<tr><td>Scale</td><td>1</td><td>Real Number</td><td>Change the sprite image size.</td></tr>
</table>

### DetectCloaked
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>CloakTypes</td><td>Cloak</td><td>Multiple String</td><td></td></tr>
<tr><td>Range</td><td>5</td><td>Integer</td><td></td></tr>
</table>

### SupplyTruck
Donate money to building if it has the AcceptSupplies: trait.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Payload</td><td>500</td><td>Integer</td><td>The amount of cash the owner of the building recieves.</td></tr>
</table>

### ProximityCaptor
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Types</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### CashTrickler
Lets the actor generate cash in a set periodic time.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Period</td><td>50</td><td>Integer</td><td>Number of ticks to wait between giving money.</td></tr>
<tr><td>Amount</td><td>15</td><td>Integer</td><td>Amount of money to give each time.</td></tr>
<tr><td>ShowTicks</td><td>True</td><td>Boolean</td><td>Whether to show the cash tick indicators (+$15 rising from actor).</td></tr>
<tr><td>CaptureAmount</td><td>0</td><td>Integer</td><td>Amount of money awarded for capturing the actor.</td></tr>
</table>

### RemoveImmediately

### PaletteFromCurrentTileset
Loads the palette specified in the tileset definition
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td></td><td>String</td><td>internal palette name</td></tr>
<tr><td>ShadowIndex</td><td></td><td>Multiple Integer</td><td>Map listed indices to shadow. Ignores previous color.</td></tr>
<tr><td>AllowModifiers</td><td>True</td><td>Boolean</td><td></td></tr>
</table>

### LoadWidgetAtGameStart
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Widget</td><td></td><td>String</td><td></td></tr>
<tr><td>ClearRoot</td><td>True</td><td>Boolean</td><td></td></tr>
</table>

### TransformOnPassenger
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>PassengerTypes</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>OnEnter</td><td></td><td>String</td><td></td></tr>
<tr><td>OnExit</td><td></td><td>String</td><td></td></tr>
<tr><td>SkipMakeAnims</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>BecomeNeutral</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### ProvidesRadar

### JamsRadar
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Range</td><td>0</td><td>Integer</td><td></td></tr>
</table>

### PlayerCommands

### ChatCommands

### DevCommands

### HelpCommand

### Transforms
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>IntoActor</td><td></td><td>String</td><td></td></tr>
<tr><td>Offset</td><td>0,0</td><td>2D Integer</td><td></td></tr>
<tr><td>Facing</td><td>96</td><td>Integer</td><td></td></tr>
<tr><td>TransformSounds</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>NoTransformSounds</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### VoxelNormalsPalette
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td>normals</td><td>String</td><td></td></tr>
<tr><td>Type</td><td>TiberianSun</td><td>NormalType</td><td></td></tr>
</table>

### LimitedAmmo
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Ammo</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>PipCount</td><td>0</td><td>Integer</td><td>Defaults to value in Ammo.</td></tr>
<tr><td>PipType</td><td>Green</td><td>PipType</td><td></td></tr>
<tr><td>PipTypeEmpty</td><td>Transparent</td><td>PipType</td><td></td></tr>
<tr><td>ReloadTicks</td><td>50</td><td>Integer</td><td>Time to reload measured in ticks.</td></tr>
</table>

### SmokeTrailWhenDamaged
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td>Position relative to body</td></tr>
<tr><td>Interval</td><td>3</td><td>Integer</td><td></td></tr>
<tr><td>Sprite</td><td>smokey</td><td>String</td><td></td></tr>
<tr><td>MinDamage</td><td>Heavy</td><td>DamageState</td><td></td></tr>
</table>

### TargetableSubmarine
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>CloakedTargetTypes</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>TargetTypes</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>RequiresForceFire</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### InfiltrateForSupportPower
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Proxy</td><td></td><td>String</td><td></td></tr>
</table>

### Turreted
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Turret</td><td>primary</td><td>String</td><td></td></tr>
<tr><td>ROT</td><td>255</td><td>Integer</td><td>Rate of Turning</td></tr>
<tr><td>InitialFacing</td><td>128</td><td>Integer</td><td></td></tr>
<tr><td>AlignWhenIdle</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td>Muzzle position relative to turret or body. (forward, right, up) triples</td></tr>
</table>

### Cloak
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>InitialDelay</td><td>10</td><td>Integer</td><td></td></tr>
<tr><td>CloakDelay</td><td>30</td><td>Integer</td><td></td></tr>
<tr><td>UncloakOnAttack</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>UncloakOnMove</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>UncloakOnUnload</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>RequiresCrate</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>CloakSound</td><td></td><td>String</td><td></td></tr>
<tr><td>UncloakSound</td><td></td><td>String</td><td></td></tr>
<tr><td>Palette</td><td>cloak</td><td>String</td><td></td></tr>
<tr><td>CloakTypes</td><td>Cloak</td><td>Multiple String</td><td></td></tr>
</table>

### BaseBuilding
Tag trait for construction yard and MCVs. Used by the cycle bases hotkey to identify actors.

### RevealMapCrateAction
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>IncludeAllies</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>SelectionShares</td><td>10</td><td>Integer</td><td>Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td>Effect</td><td></td><td>String</td><td>An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td>Palette to draw the animation in.</td></tr>
<tr><td>Notification</td><td></td><td>String</td><td>Audio clip to play when the crate is collected.</td></tr>
<tr><td>ExcludedActorTypes</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### ExplodeCrateAction
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Weapon</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectionShares</td><td>10</td><td>Integer</td><td>Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td>Effect</td><td></td><td>String</td><td>An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td>Palette to draw the animation in.</td></tr>
<tr><td>Notification</td><td></td><td>String</td><td>Audio clip to play when the crate is collected.</td></tr>
<tr><td>ExcludedActorTypes</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### LevelUpCrateAction
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Levels</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>SelectionShares</td><td>10</td><td>Integer</td><td>Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td>Effect</td><td></td><td>String</td><td>An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td>Palette to draw the animation in.</td></tr>
<tr><td>Notification</td><td></td><td>String</td><td>Audio clip to play when the crate is collected.</td></tr>
<tr><td>ExcludedActorTypes</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### HideMapCrateAction
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>SelectionShares</td><td>10</td><td>Integer</td><td>Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td>Effect</td><td></td><td>String</td><td>An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td>Palette to draw the animation in.</td></tr>
<tr><td>Notification</td><td></td><td>String</td><td>Audio clip to play when the crate is collected.</td></tr>
<tr><td>ExcludedActorTypes</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### GiveCashCrateAction
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Amount</td><td>2000</td><td>Integer</td><td></td></tr>
<tr><td>UseCashTick</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>SelectionShares</td><td>10</td><td>Integer</td><td>Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td>Effect</td><td></td><td>String</td><td>An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td>Palette to draw the animation in.</td></tr>
<tr><td>Notification</td><td></td><td>String</td><td>Audio clip to play when the crate is collected.</td></tr>
<tr><td>ExcludedActorTypes</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### ContainsCrate

### Captures
This actor can capture other actors which have the Capturable: trait.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>CaptureTypes</td><td>building</td><td>Multiple String</td><td>Types of actors that it can capture, as long as the type also exists in the Capturable Type: trait.</td></tr>
<tr><td>Sabotage</td><td>True</td><td>Boolean</td><td>Unit will do damage to the actor instead of capturing it. Unit is destroyed when sabotaging.</td></tr>
<tr><td>SabotageHPRemoval</td><td>0.5</td><td>Real Number</td><td>Only used if Sabotage=true. Sabotage damage expressed as a percentage of enemy health removed.</td></tr>
</table>

### ThrowsParticle
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Anim</td><td></td><td>String</td><td></td></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td>Initial position relative to body</td></tr>
<tr><td>MinThrowRange</td><td>256</td><td>1D World Range</td><td>Minimum distance to throw the particle</td></tr>
<tr><td>MaxThrowRange</td><td>768</td><td>1D World Range</td><td>Maximum distance to throw the particle</td></tr>
<tr><td>MinThrowAngle</td><td>85</td><td>1D World Angle</td><td>Minimum angle to throw the particle</td></tr>
<tr><td>MaxThrowAngle</td><td>170</td><td>1D World Angle</td><td>Maximum angle to throw the particle</td></tr>
<tr><td>Velocity</td><td>75</td><td>Integer</td><td>Speed to throw the particle (horizontal WPos/tick)</td></tr>
<tr><td>ROT</td><td>15</td><td>Real Number</td><td>Maximum rotation rate</td></tr>
</table>

### CaptureNotification
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Notification</td><td>BuildingCaptured</td><td>String</td><td></td></tr>
<tr><td>NewOwnerVoice</td><td>True</td><td>Boolean</td><td></td></tr>
</table>

### CombatDebugOverlay

### AcceptsSupplies
Tag trait for SupplyTruck: actors.

### ProvidesTechPrerequisite
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td></td><td>String</td><td></td></tr>
<tr><td>Prerequisites</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### BaseAttackNotifier
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>NotifyInterval</td><td>30</td><td>Integer</td><td></td></tr>
<tr><td>RadarPingColor</td><td>255,255,0,0</td><td>Color</td><td></td></tr>
<tr><td>RadarPingDuration</td><td>250</td><td>Integer</td><td></td></tr>
</table>

### TechTree

### ProvidesCustomPrerequisite
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Prerequisite</td><td></td><td>String</td><td></td></tr>
</table>

### PlaceBeacon
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Duration</td><td>750</td><td>Integer</td><td></td></tr>
<tr><td>NotificationType</td><td>Sounds</td><td>String</td><td></td></tr>
<tr><td>Notification</td><td>Beacon</td><td>String</td><td></td></tr>
<tr><td>PalettePrefix</td><td>player</td><td>String</td><td></td></tr>
</table>

### PlayerStatistics

### UpdatesPlayerStatistics

### ProductionQueue
Attach this to an actor (usually a building) to let it produce units or construct buildings.
If one builds another actor of this type, he will get a separate queue to create two actors
at the same time. Will only work together with the Production: trait.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Type</td><td></td><td>String</td><td>What kind of production will be added (e.g. Building, Infantry, Vehicle, ...)</td></tr>
<tr><td>Group</td><td></td><td>String</td><td>Group queues from separate buildings together into the same tab.</td></tr>
<tr><td>BuildSpeed</td><td>0.4</td><td>Real Number</td><td>This value is used to translate the unit cost into build time.</td></tr>
<tr><td>LowPowerSlowdown</td><td>3</td><td>Integer</td><td>The build time is multiplied with this value on low power.</td></tr>
<tr><td>ReadyAudio</td><td>UnitReady</td><td>String</td><td>Notification played when production is complete.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
<tr><td>BlockedAudio</td><td>NoBuild</td><td>String</td><td>Notification played when you can't train another unitwhen the build limit exceeded or the exit is jammed.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
<tr><td>QueuedAudio</td><td>Training</td><td>String</td><td>Notification played when user clicks on the build palette icon.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
<tr><td>OnHoldAudio</td><td>OnHold</td><td>String</td><td>Notification played when player right-clicks on the build palette icon.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
<tr><td>CancelledAudio</td><td>Cancelled</td><td>String</td><td>Notification played when player right-clicks on a build palette icon that is already on hold.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
</table>

### HarvesterAttackNotifier
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>NotifyInterval</td><td>30</td><td>Integer</td><td></td></tr>
<tr><td>RadarPingColor</td><td>255,255,0,0</td><td>Color</td><td></td></tr>
<tr><td>RadarPingDuration</td><td>250</td><td>Integer</td><td></td></tr>
</table>

### PlaceBuilding

### ClassicProductionQueue
Attach this to the world actor (not a building!) to define a new shared build queue.
Will only work together with the Production: trait on the actor that actually does the production.
You will also want to add PrimaryBuildings: to let the user choose where new units should exit.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>SpeedUp</td><td>False</td><td>Boolean</td><td>If you build more actors of the same type,the same queue will get its build time lowered for every actor produced there.</td></tr>
<tr><td>BuildTimeSpeedReduction</td><td>100,85,75,65,60,55,50</td><td>Multiple Integer</td><td>Every time another production building of the same queue iscontructed, the build times of all actors in the queuedecreased by a percentage of the original time.</td></tr>
<tr><td>Type</td><td></td><td>String</td><td>What kind of production will be added (e.g. Building, Infantry, Vehicle, ...)</td></tr>
<tr><td>Group</td><td></td><td>String</td><td>Group queues from separate buildings together into the same tab.</td></tr>
<tr><td>BuildSpeed</td><td>0.4</td><td>Real Number</td><td>This value is used to translate the unit cost into build time.</td></tr>
<tr><td>LowPowerSlowdown</td><td>3</td><td>Integer</td><td>The build time is multiplied with this value on low power.</td></tr>
<tr><td>ReadyAudio</td><td>UnitReady</td><td>String</td><td>Notification played when production is complete.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
<tr><td>BlockedAudio</td><td>NoBuild</td><td>String</td><td>Notification played when you can't train another unitwhen the build limit exceeded or the exit is jammed.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
<tr><td>QueuedAudio</td><td>Training</td><td>String</td><td>Notification played when user clicks on the build palette icon.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
<tr><td>OnHoldAudio</td><td>OnHold</td><td>String</td><td>Notification played when player right-clicks on the build palette icon.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
<tr><td>CancelledAudio</td><td>Cancelled</td><td>String</td><td>Notification played when player right-clicks on a build palette icon that is already on hold.The filename of the audio is defined per faction in notifications.yaml.</td></tr>
</table>

### AllyRepair

### ActorGroupProxy

### AttackMove

### SpawnMPUnits

### AttackWander
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>MoveRadius</td><td>4</td><td>Integer</td><td></td></tr>
</table>

### AttackMedic
Give the unit a "heal-weapon" that attacks friendly targets if they are damaged.
It conflicts with any other weapon or Attack*: trait because it will hurt friendlies during the
heal process then. It also won't work with buildings (use RepairsUnits: for them)
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>FacingTolerance</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>Armaments</td><td>primary,secondary</td><td>Multiple String</td><td>Armament names</td></tr>
<tr><td>Cursor</td><td>attack</td><td>String</td><td></td></tr>
<tr><td>OutsideRangeCursor</td><td>attackoutsiderange</td><td>String</td><td></td></tr>
</table>

### AttackOmni
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Armaments</td><td>primary,secondary</td><td>Multiple String</td><td>Armament names</td></tr>
<tr><td>Cursor</td><td>attack</td><td>String</td><td></td></tr>
<tr><td>OutsideRangeCursor</td><td>attackoutsiderange</td><td>String</td><td></td></tr>
</table>

### AttackPopupTurreted
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>CloseDelay</td><td>125</td><td>Integer</td><td></td></tr>
<tr><td>DefaultFacing</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>ClosedDamageMultiplier</td><td>0.5</td><td>Real Number</td><td></td></tr>
<tr><td>Armaments</td><td>primary,secondary</td><td>Multiple String</td><td>Armament names</td></tr>
<tr><td>Cursor</td><td>attack</td><td>String</td><td></td></tr>
<tr><td>OutsideRangeCursor</td><td>attackoutsiderange</td><td>String</td><td></td></tr>
</table>

### AttackLeap
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Speed</td><td>426</td><td>1D World Range</td><td>Leap speed (in units/tick).</td></tr>
<tr><td>Angle</td><td>56</td><td>1D World Angle</td><td></td></tr>
<tr><td>FacingTolerance</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>Armaments</td><td>primary,secondary</td><td>Multiple String</td><td>Armament names</td></tr>
<tr><td>Cursor</td><td>attack</td><td>String</td><td></td></tr>
<tr><td>OutsideRangeCursor</td><td>attackoutsiderange</td><td>String</td><td></td></tr>
</table>

### AttackGarrisoned
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>PortOffsets</td><td></td><td>Multiple 1D World Range</td><td>Fire port offsets in local coordinates</td></tr>
<tr><td>PortYaws</td><td></td><td>Multiple 1D World Angle</td><td>Fire port yaw angles</td></tr>
<tr><td>PortCones</td><td></td><td>Multiple 1D World Angle</td><td>Fire port yaw cone angle</td></tr>
<tr><td>MuzzlePalette</td><td>effect</td><td>String</td><td></td></tr>
<tr><td>Armaments</td><td>primary,secondary</td><td>Multiple String</td><td>Armament names</td></tr>
<tr><td>Cursor</td><td>attack</td><td>String</td><td></td></tr>
<tr><td>OutsideRangeCursor</td><td>attackoutsiderange</td><td>String</td><td></td></tr>
</table>

### AttackLoyalty
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>FacingTolerance</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>Armaments</td><td>primary,secondary</td><td>Multiple String</td><td>Armament names</td></tr>
<tr><td>Cursor</td><td>attack</td><td>String</td><td></td></tr>
<tr><td>OutsideRangeCursor</td><td>attackoutsiderange</td><td>String</td><td></td></tr>
</table>

### AttackTurreted
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Armaments</td><td>primary,secondary</td><td>Multiple String</td><td>Armament names</td></tr>
<tr><td>Cursor</td><td>attack</td><td>String</td><td></td></tr>
<tr><td>OutsideRangeCursor</td><td>attackoutsiderange</td><td>String</td><td></td></tr>
</table>

### AttackCharge
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>MaxCharges</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>ReloadTime</td><td>120</td><td>Integer</td><td>Reload time (for all charges).</td></tr>
<tr><td>InitialChargeDelay</td><td>22</td><td>Integer</td><td>Delay for first charge. Needs to match FireDelay for Obelisk.</td></tr>
<tr><td>ChargeDelay</td><td>3</td><td>Integer</td><td>Delay for additional charges if MaxCharge is larger than 1.</td></tr>
<tr><td>Armaments</td><td>primary,secondary</td><td>Multiple String</td><td>Armament names</td></tr>
<tr><td>Cursor</td><td>attack</td><td>String</td><td></td></tr>
<tr><td>OutsideRangeCursor</td><td>attackoutsiderange</td><td>String</td><td></td></tr>
</table>

### AttackFrontal
Unit got to face the target
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>FacingTolerance</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>Armaments</td><td>primary,secondary</td><td>Multiple String</td><td>Armament names</td></tr>
<tr><td>Cursor</td><td>attack</td><td>String</td><td></td></tr>
<tr><td>OutsideRangeCursor</td><td>attackoutsiderange</td><td>String</td><td></td></tr>
</table>

### AttackFollow
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Armaments</td><td>primary,secondary</td><td>Multiple String</td><td>Armament names</td></tr>
<tr><td>Cursor</td><td>attack</td><td>String</td><td></td></tr>
<tr><td>OutsideRangeCursor</td><td>attackoutsiderange</td><td>String</td><td></td></tr>
</table>

### IronCurtainable

### RallyPoint
Used to waypoint units after production or repair is finished.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>RallyPoint</td><td>1,3</td><td>Multiple Integer</td><td></td></tr>
<tr><td>IndicatorPalettePrefix</td><td>player</td><td>String</td><td></td></tr>
</table>

### WaterPaletteRotation
Palette effect used for sprinkle "animations" on terrain tiles.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ExcludePalettes</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### Contrail
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td>Position relative to body</td></tr>
<tr><td>TrailLength</td><td>25</td><td>Integer</td><td></td></tr>
<tr><td>Color</td><td>255,255,255,255</td><td>Color</td><td></td></tr>
<tr><td>UsePlayerColor</td><td>True</td><td>Boolean</td><td></td></tr>
</table>

### BelowUnits

### Repairable
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>RepairBuildings</td><td>fix</td><td>Multiple String</td><td></td></tr>
</table>

### EmitCargoOnSell

### PlayerPaletteFromCurrentTileset
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td></td><td>String</td><td>internal palette name</td></tr>
<tr><td>ShadowIndex</td><td></td><td>Multiple Integer</td><td>Map listed indices to shadow.</td></tr>
<tr><td>AllowModifiers</td><td>True</td><td>Boolean</td><td>Apply palette rotatotors or not.</td></tr>
</table>

### AttackBomber
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Bombs</td><td>primary</td><td>String</td><td>Armament name</td></tr>
<tr><td>Guns</td><td>secondary</td><td>String</td><td>Armament name</td></tr>
<tr><td>FacingTolerance</td><td>2</td><td>Integer</td><td></td></tr>
<tr><td>Armaments</td><td>primary,secondary</td><td>Multiple String</td><td>Armament names</td></tr>
<tr><td>Cursor</td><td>attack</td><td>String</td><td></td></tr>
<tr><td>OutsideRangeCursor</td><td>attackoutsiderange</td><td>String</td><td></td></tr>
</table>

### ExternalCapturable
This actor can be captured by a unit with ExternalCaptures: trait.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Type</td><td>building</td><td>String</td><td>Type of actor (the ExternalCaptures: trait defines what Types it can capture).</td></tr>
<tr><td>AllowAllies</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>AllowNeutral</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>AllowEnemies</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>CaptureCompleteTime</td><td>15</td><td>Integer</td><td>Seconds it takes to change the owner.You might want to add a ExternalCapturableBar: trait, too.</td></tr>
</table>

### FogPaletteFromR8
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td></td><td>String</td><td>Internal palette name</td></tr>
<tr><td>Filename</td><td></td><td>String</td><td>Filename to load</td></tr>
<tr><td>Offset</td><td>0</td><td>Int64</td><td>Palette byte offset</td></tr>
<tr><td>AllowModifiers</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>InvertColor</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### PaletteFromR8
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td></td><td>String</td><td>Internal palette name</td></tr>
<tr><td>Filename</td><td></td><td>String</td><td>Filename to load</td></tr>
<tr><td>Offset</td><td>0</td><td>Int64</td><td>Palette byte offset</td></tr>
<tr><td>AllowModifiers</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>InvertColor</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### Huntable

### HackyAI
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td>Unnamed Bot</td><td>String</td><td></td></tr>
<tr><td>SquadSize</td><td>8</td><td>Integer</td><td></td></tr>
<tr><td>AssignRolesInterval</td><td>20</td><td>Integer</td><td></td></tr>
<tr><td>RushInterval</td><td>600</td><td>Integer</td><td></td></tr>
<tr><td>AttackForceInterval</td><td>30</td><td>Integer</td><td></td></tr>
<tr><td>ExcessPowerFactor</td><td>1.2</td><td>Real Number</td><td>By what factor should power output exceed power consumption.</td></tr>
<tr><td>MinimumExcessPower</td><td>50</td><td>Integer</td><td>By what minimum amount should power output exceed power consumption.</td></tr>
<tr><td>IdleBaseUnitsMaximum</td><td>12</td><td>Integer</td><td>Only produce units as long as there are less than this amount of units idling inside the base.</td></tr>
<tr><td>RushAttackScanRadius</td><td>15</td><td>Integer</td><td>Radius in cells around enemy BaseBuilder (Construction Yard) where AI scans for targets to rush.</td></tr>
<tr><td>ProtectUnitScanRadius</td><td>15</td><td>Integer</td><td>Radius in cells around the base that should be scanned for units to be protected.</td></tr>
<tr><td>RallyPointScanRadius</td><td>8</td><td>Integer</td><td>Radius in cells around a factory scanned for rally points by the AI.</td></tr>
<tr><td>RallypointTestBuilding</td><td>fact</td><td>String</td><td></td></tr>
<tr><td>UnitQueues</td><td>Vehicle,Infantry,Plane,Ship,Aircraft</td><td>Multiple String</td><td></td></tr>
<tr><td>ShouldRepairBuildings</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>UnitsToBuild</td><td></td><td>Dictionary<String,Real Number></td><td></td></tr>
<tr><td>BuildingFractions</td><td></td><td>Dictionary<String,Real Number></td><td></td></tr>
<tr><td>UnitsCommonNames</td><td></td><td>Dictionary<String,Multiple String></td><td></td></tr>
<tr><td>BuildingCommonNames</td><td></td><td>Dictionary<String,Multiple String></td><td></td></tr>
<tr><td>BuildingLimits</td><td></td><td>Dictionary<String,Integer></td><td></td></tr>
</table>

### FallsToEarth
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Explosion</td><td>UnitExplode</td><td>String</td><td></td></tr>
<tr><td>Spins</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>Moves</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>Velocity</td><td>43</td><td>1D World Range</td><td></td></tr>
</table>

### ReturnOnIdle

### FlyAwayOnIdle

### Plane
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>MaximumPitch</td><td>28</td><td>1D World Angle</td><td></td></tr>
<tr><td>CruiseAltitude</td><td>1280</td><td>1D World Range</td><td></td></tr>
<tr><td>RepairBuildings</td><td>fix</td><td>Multiple String</td><td></td></tr>
<tr><td>RearmBuildings</td><td>hpad,afld</td><td>Multiple String</td><td></td></tr>
<tr><td>InitialFacing</td><td>128</td><td>Integer</td><td></td></tr>
<tr><td>ROT</td><td>255</td><td>Integer</td><td></td></tr>
<tr><td>Speed</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>LandableTerrainTypes</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### TargetableAircraft
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>GroundedTargetTypes</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>TargetTypes</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>RequiresForceFire</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### Aircraft
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>CruiseAltitude</td><td>1280</td><td>1D World Range</td><td></td></tr>
<tr><td>RepairBuildings</td><td>fix</td><td>Multiple String</td><td></td></tr>
<tr><td>RearmBuildings</td><td>hpad,afld</td><td>Multiple String</td><td></td></tr>
<tr><td>InitialFacing</td><td>128</td><td>Integer</td><td></td></tr>
<tr><td>ROT</td><td>255</td><td>Integer</td><td></td></tr>
<tr><td>Speed</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>LandableTerrainTypes</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### AttackHeli
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>FacingTolerance</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>Armaments</td><td>primary,secondary</td><td>Multiple String</td><td>Armament names</td></tr>
<tr><td>Cursor</td><td>attack</td><td>String</td><td></td></tr>
<tr><td>OutsideRangeCursor</td><td>attackoutsiderange</td><td>String</td><td></td></tr>
</table>

### AttackPlane
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>FacingTolerance</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>Armaments</td><td>primary,secondary</td><td>Multiple String</td><td>Armament names</td></tr>
<tr><td>Cursor</td><td>attack</td><td>String</td><td></td></tr>
<tr><td>OutsideRangeCursor</td><td>attackoutsiderange</td><td>String</td><td></td></tr>
</table>

### Helicopter
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>IdealSeparation</td><td>1706</td><td>1D World Range</td><td></td></tr>
<tr><td>LandWhenIdle</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>LandAltitude</td><td>0</td><td>1D World Range</td><td></td></tr>
<tr><td>AltitudeVelocity</td><td>43</td><td>1D World Range</td><td></td></tr>
<tr><td>CruiseAltitude</td><td>1280</td><td>1D World Range</td><td></td></tr>
<tr><td>RepairBuildings</td><td>fix</td><td>Multiple String</td><td></td></tr>
<tr><td>RearmBuildings</td><td>hpad,afld</td><td>Multiple String</td><td></td></tr>
<tr><td>InitialFacing</td><td>128</td><td>Integer</td><td></td></tr>
<tr><td>ROT</td><td>255</td><td>Integer</td><td></td></tr>
<tr><td>Speed</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>LandableTerrainTypes</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### CanPowerDown

### LaysTerrain
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Template</td><td>0</td><td>UInt16</td><td>The terrain template to place. If the template is PickAny, thenthe actor footprint will be filled with this tile.</td></tr>
<tr><td>TerrainTypes</td><td></td><td>Multiple String</td><td>The terrain types that this template will be placed on</td></tr>
<tr><td>Offset</td><td>0,0</td><td>2D Cell Vector</td><td>Offset relative to the actor TopLeft. Not used if the template is PickAny</td></tr>
</table>

### Bib
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>bib</td><td>String</td><td></td></tr>
<tr><td>Palette</td><td>terrain</td><td>String</td><td></td></tr>
<tr><td>HasMinibib</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### PowerManager
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>AdviceInterval</td><td>250</td><td>Integer</td><td></td></tr>
</table>

### ShakeOnDeath
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Intensity</td><td>10</td><td>Integer</td><td></td></tr>
</table>

### LineBuildNode
LineBuild actors attach to LineBuildNodes.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Types</td><td>wall</td><td>Multiple String</td><td>This actor is of LineBuild 'NodeType'...</td></tr>
</table>

### CustomBuildTimeValue
Overrides the build time calculated by actor value.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Value</td><td>0</td><td>Integer</td><td></td></tr>
</table>

### SoundOnDamageTransition
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>DamagedSound</td><td></td><td>String</td><td></td></tr>
<tr><td>DestroyedSound</td><td></td><td>String</td><td></td></tr>
</table>

### LineBuild
Place the second actor in line to build more of the same at once (used for walls).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Range</td><td>5</td><td>Integer</td><td>The maximum allowed length of the line.</td></tr>
<tr><td>NodeTypes</td><td>wall</td><td>Multiple String</td><td>LineBuildNode 'Types' to attach to.</td></tr>
</table>

### GivesBuildableArea
Remove this trait to limit base-walking by cheap or defensive buildings.

### Building
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Power</td><td>0</td><td>Integer</td><td>If negative, it will drain power, if positive, it will provide power.</td></tr>
<tr><td>TerrainTypes</td><td></td><td>Multiple String</td><td>Where you are allowed to place the building (Water, Clear, ...)</td></tr>
<tr><td>Adjacent</td><td>2</td><td>Integer</td><td>The range to the next building it can be constructed. Set it higher for walls.</td></tr>
<tr><td>Footprint</td><td>x</td><td>String</td><td>x means space it blocks, _ is a part that is passable by actors.</td></tr>
<tr><td>Dimensions</td><td>1,1</td><td>2D Integer</td><td></td></tr>
<tr><td>RequiresBaseProvider</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>AllowInvalidPlacement</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>BuildSounds</td><td>placbldg.aud,build5.aud</td><td>Multiple String</td><td></td></tr>
<tr><td>SellSounds</td><td>cashturn.aud</td><td>Multiple String</td><td></td></tr>
</table>

### RepairableBuilding
Building can be repaired by the repair button.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>RepairPercent</td><td>20</td><td>Integer</td><td></td></tr>
<tr><td>RepairInterval</td><td>24</td><td>Integer</td><td></td></tr>
<tr><td>RepairStep</td><td>7</td><td>Integer</td><td></td></tr>
<tr><td>IndicatorPalettePrefix</td><td>player</td><td>String</td><td></td></tr>
</table>

### BaseProvider
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Range</td><td>10</td><td>Integer</td><td></td></tr>
<tr><td>Cooldown</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>InitialDelay</td><td>0</td><td>Integer</td><td></td></tr>
</table>

### CustomSellValue
Allow a non-standard sell/repair value to avoid buy-sell exploits.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Value</td><td>0</td><td>Integer</td><td></td></tr>
</table>

### Wall
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>CrushClasses</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>CrushSound</td><td></td><td>String</td><td></td></tr>
</table>

### BuildingInfluence

### RequiresPower

### GiveMcvCrateAction
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>NoBaseSelectionShares</td><td>1000</td><td>Integer</td><td></td></tr>
<tr><td>Unit</td><td></td><td>String</td><td></td></tr>
<tr><td>Owner</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectionShares</td><td>10</td><td>Integer</td><td>Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td>Effect</td><td></td><td>String</td><td>An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td>Palette to draw the animation in.</td></tr>
<tr><td>Notification</td><td></td><td>String</td><td>Audio clip to play when the crate is collected.</td></tr>
<tr><td>ExcludedActorTypes</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### CloakCrateAction
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>SelectionShares</td><td>10</td><td>Integer</td><td>Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td>Effect</td><td></td><td>String</td><td>An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td>Palette to draw the animation in.</td></tr>
<tr><td>Notification</td><td></td><td>String</td><td>Audio clip to play when the crate is collected.</td></tr>
<tr><td>ExcludedActorTypes</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### UnitUpgradeCrateAction
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Upgrade</td><td></td><td>Nullable`1</td><td></td></tr>
<tr><td>Levels</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>SelectionShares</td><td>10</td><td>Integer</td><td>Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td>Effect</td><td></td><td>String</td><td>An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td>Palette to draw the animation in.</td></tr>
<tr><td>Notification</td><td></td><td>String</td><td>Audio clip to play when the crate is collected.</td></tr>
<tr><td>ExcludedActorTypes</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### SupportPowerCrateAction
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Proxy</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectionShares</td><td>10</td><td>Integer</td><td>Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td>Effect</td><td></td><td>String</td><td>An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td>Palette to draw the animation in.</td></tr>
<tr><td>Notification</td><td></td><td>String</td><td>Audio clip to play when the crate is collected.</td></tr>
<tr><td>ExcludedActorTypes</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### HealUnitsCrateAction
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>SelectionShares</td><td>10</td><td>Integer</td><td>Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td>Effect</td><td></td><td>String</td><td>An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td>Palette to draw the animation in.</td></tr>
<tr><td>Notification</td><td></td><td>String</td><td>Audio clip to play when the crate is collected.</td></tr>
<tr><td>ExcludedActorTypes</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### GiveUnitCrateAction
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Unit</td><td></td><td>String</td><td></td></tr>
<tr><td>Owner</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectionShares</td><td>10</td><td>Integer</td><td>Chance of getting this crate, assuming the collector is compatible.</td></tr>
<tr><td>Effect</td><td></td><td>String</td><td>An animation defined in sequence yaml(s) to draw.</td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td>Palette to draw the animation in.</td></tr>
<tr><td>Notification</td><td></td><td>String</td><td>Audio clip to play when the crate is collected.</td></tr>
<tr><td>ExcludedActorTypes</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### GpsDot
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>String</td><td>Infantry</td><td>String</td><td></td></tr>
<tr><td>IndicatorPalettePrefix</td><td>player</td><td>String</td><td></td></tr>
</table>

### Mobile
Unit is able to move.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>TerrainSpeeds</td><td></td><td>Dictionary<String,TerrainInfo></td><td>Set Water: 0 for ground units and lower the value on rough terrain.</td></tr>
<tr><td>Crushes</td><td></td><td>Multiple String</td><td>e.g. crate, wall, infantry</td></tr>
<tr><td>WaitAverage</td><td>5</td><td>Integer</td><td></td></tr>
<tr><td>WaitSpread</td><td>2</td><td>Integer</td><td></td></tr>
<tr><td>InitialFacing</td><td>128</td><td>Integer</td><td></td></tr>
<tr><td>ROT</td><td>255</td><td>Integer</td><td>Rate of Turning</td></tr>
<tr><td>Speed</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>OnRails</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>SharesCell</td><td>False</td><td>Boolean</td><td>Allow multiple (infantry) units in one cell.</td></tr>
</table>

### PathFinder

### WithSmoke

### WithVoxelWalkerBody
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>TickRate</td><td>5</td><td>Integer</td><td></td></tr>
</table>

### RenderUnitReload
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Armament</td><td>primary</td><td>String</td><td>Armament name</td></tr>
<tr><td>Image</td><td></td><td>String</td><td>Defaults to the actor name.</td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name</td></tr>
<tr><td>PlayerPalette</td><td>player</td><td>String</td><td>Custom PlayerColorPalette: BaseName</td></tr>
<tr><td>Scale</td><td>1</td><td>Real Number</td><td>Change the sprite image size.</td></tr>
</table>

### WithRepairAnimation
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>active</td><td>String</td><td>Sequence name to use</td></tr>
<tr><td>PauseOnLowPower</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### RenderInfantry
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>MinIdleWaitTicks</td><td>30</td><td>Integer</td><td></td></tr>
<tr><td>MaxIdleWaitTicks</td><td>110</td><td>Integer</td><td></td></tr>
<tr><td>SpawnsCorpse</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>IdleAnimations</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>StandAnimations</td><td>stand</td><td>Multiple String</td><td></td></tr>
<tr><td>Image</td><td></td><td>String</td><td>Defaults to the actor name.</td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name</td></tr>
<tr><td>PlayerPalette</td><td>player</td><td>String</td><td>Custom PlayerColorPalette: BaseName</td></tr>
<tr><td>Scale</td><td>1</td><td>Real Number</td><td>Change the sprite image size.</td></tr>
</table>

### WithBuildingPlacedAnimation
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>build</td><td>String</td><td>Sequence name to use</td></tr>
</table>

### WithResources
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>resources</td><td>String</td><td>Sequence name to use</td></tr>
</table>

### WithBuildingExplosion

### RenderFlare
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Image</td><td></td><td>String</td><td>Defaults to the actor name.</td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name</td></tr>
<tr><td>PlayerPalette</td><td>player</td><td>String</td><td>Custom PlayerColorPalette: BaseName</td></tr>
<tr><td>Scale</td><td>1</td><td>Real Number</td><td>Change the sprite image size.</td></tr>
</table>

### RenderHarvester
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ImagesByFullness</td><td>harv</td><td>Multiple String</td><td></td></tr>
<tr><td>Image</td><td></td><td>String</td><td>Defaults to the actor name.</td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name</td></tr>
<tr><td>PlayerPalette</td><td>player</td><td>String</td><td>Custom PlayerColorPalette: BaseName</td></tr>
<tr><td>Scale</td><td>1</td><td>Real Number</td><td>Change the sprite image size.</td></tr>
</table>

### WithHarvestAnimation
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>harvest</td><td>String</td><td>Sequence name to use</td></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td>Position relative to body</td></tr>
</table>

### RenderVoxels
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Image</td><td></td><td>String</td><td>Defaults to the actor name.</td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name</td></tr>
<tr><td>PlayerPalette</td><td>player</td><td>String</td><td>Custom PlayerColorPalette: BaseName</td></tr>
<tr><td>NormalsPalette</td><td>normals</td><td>String</td><td></td></tr>
<tr><td>Scale</td><td>10</td><td>Real Number</td><td>Change the image size.</td></tr>
<tr><td>LightPitch</td><td>142</td><td>1D World Angle</td><td></td></tr>
<tr><td>LightYaw</td><td>682</td><td>1D World Angle</td><td></td></tr>
<tr><td>LightAmbientColor</td><td>0.6,0.6,0.6</td><td>Multiple Real Number</td><td></td></tr>
<tr><td>LightDiffuseColor</td><td>0.4,0.4,0.4</td><td>Multiple Real Number</td><td></td></tr>
</table>

### WithCrateBody
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Images</td><td>crate</td><td>Multiple String</td><td></td></tr>
<tr><td>XmasImages</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### WithIdleOverlay
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>idle-overlay</td><td>String</td><td>Sequence name to use</td></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td>Position relative to body</td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name</td></tr>
<tr><td>IsPlayerPalette</td><td>False</td><td>Boolean</td><td>Custom palette is a player palette BaseName</td></tr>
<tr><td>PauseOnLowPower</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### RenderBuildingWarFactory
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>HasMakeAnimation</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>PauseOnLowPower</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>Image</td><td></td><td>String</td><td>Defaults to the actor name.</td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name</td></tr>
<tr><td>PlayerPalette</td><td>player</td><td>String</td><td>Custom PlayerColorPalette: BaseName</td></tr>
<tr><td>Scale</td><td>1</td><td>Real Number</td><td>Change the sprite image size.</td></tr>
</table>

### WithVoxelTurret
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>turret</td><td>String</td><td>Voxel sequence name to use</td></tr>
<tr><td>Turret</td><td>primary</td><td>String</td><td>Turreted 'Turret' key to display</td></tr>
</table>

### RenderLandingCraft
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>OpenTerrainTypes</td><td>Clear</td><td>Multiple String</td><td></td></tr>
<tr><td>OpenAnim</td><td>open</td><td>String</td><td></td></tr>
<tr><td>UnloadAnim</td><td>unload</td><td>String</td><td></td></tr>
<tr><td>Image</td><td></td><td>String</td><td>Defaults to the actor name.</td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name</td></tr>
<tr><td>PlayerPalette</td><td>player</td><td>String</td><td>Custom PlayerColorPalette: BaseName</td></tr>
<tr><td>Scale</td><td>1</td><td>Real Number</td><td>Change the sprite image size.</td></tr>
</table>

### WithRepairOverlay
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>active</td><td>String</td><td>Sequence name to use</td></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td>Position relative to body</td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name</td></tr>
<tr><td>IsPlayerPalette</td><td>False</td><td>Boolean</td><td>Custom palette is a player palette BaseName</td></tr>
<tr><td>PauseOnLowPower</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### RenderBuildingCharge
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ChargeAudio</td><td></td><td>String</td><td>Sound to play when building charges.</td></tr>
<tr><td>ChargeSequence</td><td>active</td><td>String</td><td>Sequence to use for building charge animation.</td></tr>
<tr><td>HasMakeAnimation</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>PauseOnLowPower</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>Image</td><td></td><td>String</td><td>Defaults to the actor name.</td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name</td></tr>
<tr><td>PlayerPalette</td><td>player</td><td>String</td><td>Custom PlayerColorPalette: BaseName</td></tr>
<tr><td>Scale</td><td>1</td><td>Real Number</td><td>Change the sprite image size.</td></tr>
</table>

### RenderEditorOnly
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Image</td><td></td><td>String</td><td>Defaults to the actor name.</td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name</td></tr>
<tr><td>PlayerPalette</td><td>player</td><td>String</td><td>Custom PlayerColorPalette: BaseName</td></tr>
<tr><td>Scale</td><td>1</td><td>Real Number</td><td>Change the sprite image size.</td></tr>
</table>

### WithTurret
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>turret</td><td>String</td><td>Sequence name to use</td></tr>
<tr><td>AimSequence</td><td></td><td>String</td><td>Sequence name to use when prepared to fire</td></tr>
<tr><td>Turret</td><td>primary</td><td>String</td><td>Turreted 'Turret' key to display</td></tr>
<tr><td>Recoils</td><td>True</td><td>Boolean</td><td>Render recoil</td></tr>
</table>

### WithVoxelBody

### WithRotor
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>rotor</td><td>String</td><td>Sequence name to use when flying</td></tr>
<tr><td>GroundSequence</td><td>slow-rotor</td><td>String</td><td>Sequence name to use when landed</td></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td>Position relative to body</td></tr>
<tr><td>Id</td><td>rotor</td><td>String</td><td></td></tr>
</table>

### RenderBuildingTurreted
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>HasMakeAnimation</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>PauseOnLowPower</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>Image</td><td></td><td>String</td><td>Defaults to the actor name.</td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name</td></tr>
<tr><td>PlayerPalette</td><td>player</td><td>String</td><td>Custom PlayerColorPalette: BaseName</td></tr>
<tr><td>Scale</td><td>1</td><td>Real Number</td><td>Change the sprite image size.</td></tr>
</table>

### RenderNameTag
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>MaxLength</td><td>10</td><td>Integer</td><td></td></tr>
</table>

### WithVoxelBarrel
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>barrel</td><td>String</td><td>Voxel sequence name to use</td></tr>
<tr><td>Armament</td><td>primary</td><td>String</td><td>Armament to use for recoil</td></tr>
<tr><td>LocalOffset</td><td>0,0,0</td><td>3D World Vector</td><td>Visual offset</td></tr>
</table>

### RenderInfantryPanic
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>MinIdleWaitTicks</td><td>30</td><td>Integer</td><td></td></tr>
<tr><td>MaxIdleWaitTicks</td><td>110</td><td>Integer</td><td></td></tr>
<tr><td>SpawnsCorpse</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>IdleAnimations</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>StandAnimations</td><td>stand</td><td>Multiple String</td><td></td></tr>
<tr><td>Image</td><td></td><td>String</td><td>Defaults to the actor name.</td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name</td></tr>
<tr><td>PlayerPalette</td><td>player</td><td>String</td><td>Custom PlayerColorPalette: BaseName</td></tr>
<tr><td>Scale</td><td>1</td><td>Real Number</td><td>Change the sprite image size.</td></tr>
</table>

### WithMuzzleFlash
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>IgnoreOffset</td><td>False</td><td>Boolean</td><td>Ignore the weapon position, and always draw relative to the center of the actor</td></tr>
</table>

### WithShadow

### RenderBuildingSilo
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>HasMakeAnimation</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>PauseOnLowPower</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>Image</td><td></td><td>String</td><td>Defaults to the actor name.</td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name</td></tr>
<tr><td>PlayerPalette</td><td>player</td><td>String</td><td>Custom PlayerColorPalette: BaseName</td></tr>
<tr><td>Scale</td><td>1</td><td>Real Number</td><td>Change the sprite image size.</td></tr>
</table>

### RenderUnit
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Image</td><td></td><td>String</td><td>Defaults to the actor name.</td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name</td></tr>
<tr><td>PlayerPalette</td><td>player</td><td>String</td><td>Custom PlayerColorPalette: BaseName</td></tr>
<tr><td>Scale</td><td>1</td><td>Real Number</td><td>Change the sprite image size.</td></tr>
</table>

### RenderBuilding
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>HasMakeAnimation</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>PauseOnLowPower</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>Image</td><td></td><td>String</td><td>Defaults to the actor name.</td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name</td></tr>
<tr><td>PlayerPalette</td><td>player</td><td>String</td><td>Custom PlayerColorPalette: BaseName</td></tr>
<tr><td>Scale</td><td>1</td><td>Real Number</td><td>Change the sprite image size.</td></tr>
</table>

### RenderBuildingWall
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Type</td><td>wall</td><td>String</td><td></td></tr>
<tr><td>Sequence</td><td>idle</td><td>String</td><td></td></tr>
<tr><td>HasMakeAnimation</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>PauseOnLowPower</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>Image</td><td></td><td>String</td><td>Defaults to the actor name.</td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name</td></tr>
<tr><td>PlayerPalette</td><td>player</td><td>String</td><td>Custom PlayerColorPalette: BaseName</td></tr>
<tr><td>Scale</td><td>1</td><td>Real Number</td><td>Change the sprite image size.</td></tr>
</table>

### RenderDisguise
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>MinIdleWaitTicks</td><td>30</td><td>Integer</td><td></td></tr>
<tr><td>MaxIdleWaitTicks</td><td>110</td><td>Integer</td><td></td></tr>
<tr><td>SpawnsCorpse</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>IdleAnimations</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>StandAnimations</td><td>stand</td><td>Multiple String</td><td></td></tr>
<tr><td>Image</td><td></td><td>String</td><td>Defaults to the actor name.</td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name</td></tr>
<tr><td>PlayerPalette</td><td>player</td><td>String</td><td>Custom PlayerColorPalette: BaseName</td></tr>
<tr><td>Scale</td><td>1</td><td>Real Number</td><td>Change the sprite image size.</td></tr>
</table>

### WithDeliveryAnimation
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ActiveSequence</td><td>active</td><td>String</td><td></td></tr>
<tr><td>IdleSequence</td><td>idle</td><td>String</td><td></td></tr>
</table>

### RenderGunboat
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Turret</td><td>primary</td><td>String</td><td>Turreted 'Turret' key to display</td></tr>
<tr><td>Image</td><td></td><td>String</td><td>Defaults to the actor name.</td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name</td></tr>
<tr><td>PlayerPalette</td><td>player</td><td>String</td><td>Custom PlayerColorPalette: BaseName</td></tr>
<tr><td>Scale</td><td>1</td><td>Real Number</td><td>Change the sprite image size.</td></tr>
</table>

### WithProductionOverlay
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>production-overlay</td><td>String</td><td>Sequence name to use</td></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td>Position relative to body</td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name</td></tr>
<tr><td>IsPlayerPalette</td><td>False</td><td>Boolean</td><td>Custom palette is a player palette BaseName</td></tr>
</table>

### WithCrumbleOverlay
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>crumble-overlay</td><td>String</td><td>Sequence name to use</td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name</td></tr>
<tr><td>IsPlayerPalette</td><td>False</td><td>Boolean</td><td>Custom palette is a player palette BaseName</td></tr>
</table>

### WithDockingOverlay
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>docking-overlay</td><td>String</td><td>Sequence name to use</td></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td>Position relative to body</td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name</td></tr>
<tr><td>IsPlayerPalette</td><td>False</td><td>Boolean</td><td>Custom palette is a player palette BaseName</td></tr>
</table>

### WithDeliveryOverlay
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>active</td><td>String</td><td>Sequence name to use</td></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td>Position relative to body</td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name</td></tr>
<tr><td>IsPlayerPalette</td><td>False</td><td>Boolean</td><td>Custom palette is a player palette BaseName</td></tr>
</table>

### WithBuildingPlacedOverlay
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>crane-overlay</td><td>String</td><td>Sequence name to use</td></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td>Position relative to body</td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name</td></tr>
<tr><td>IsPlayerPalette</td><td>False</td><td>Boolean</td><td>Custom palette is a player palette BaseName</td></tr>
</table>

### ScriptTriggers
Allows map scripts to attach triggers to this actor via the Triggers global.

### LuaScriptEvents

### LuaScript
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Scripts</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### LuaScriptInterface
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>LuaScripts</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### RenderSprites
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Image</td><td></td><td>String</td><td>Defaults to the actor name.</td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name</td></tr>
<tr><td>PlayerPalette</td><td>player</td><td>String</td><td>Custom PlayerColorPalette: BaseName</td></tr>
<tr><td>Scale</td><td>1</td><td>Real Number</td><td>Change the sprite image size.</td></tr>
</table>

### RenderSimple
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Image</td><td></td><td>String</td><td>Defaults to the actor name.</td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name</td></tr>
<tr><td>PlayerPalette</td><td>player</td><td>String</td><td>Custom PlayerColorPalette: BaseName</td></tr>
<tr><td>Scale</td><td>1</td><td>Real Number</td><td>Change the sprite image size.</td></tr>
</table>

### RejectsOrders
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Except</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### ScreenShaker
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>MinMultiplier</td><td>-3,-3</td><td>2D Real Number</td><td></td></tr>
<tr><td>MaxMultiplier</td><td>3,3</td><td>2D Real Number</td><td></td></tr>
</table>

### ResourceLayer

### ScreenMap
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>BinSize</td><td>250</td><td>Integer</td><td>Size of partition bins (world pixels)</td></tr>
</table>

### Country
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td></td><td>String</td><td></td></tr>
<tr><td>Race</td><td></td><td>String</td><td></td></tr>
<tr><td>Selectable</td><td>True</td><td>Boolean</td><td></td></tr>
</table>

### ActorMap
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>BinSize</td><td>10</td><td>Integer</td><td>Size of partition bins (cells)</td></tr>
</table>

### Shroud

### ResourceType
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>EditorSprite</td><td></td><td>String</td><td></td></tr>
<tr><td>Variants</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>Palette</td><td>terrain</td><td>String</td><td></td></tr>
<tr><td>ResourceType</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>ValuePerUnit</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>MaxDensity</td><td>10</td><td>Integer</td><td></td></tr>
<tr><td>Name</td><td></td><td>String</td><td></td></tr>
<tr><td>TerrainType</td><td>Ore</td><td>String</td><td></td></tr>
<tr><td>AllowedTerrainTypes</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>AllowUnderActors</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>PipColor</td><td>Yellow</td><td>PipType</td><td></td></tr>
</table>

### CreatesShroud
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Range</td><td>0</td><td>1D World Range</td><td></td></tr>
</table>

### DebugPauseState

### Selectable
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Selectable</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>Priority</td><td>10</td><td>Integer</td><td></td></tr>
<tr><td>Bounds</td><td></td><td>Multiple Integer</td><td></td></tr>
<tr><td>Voice</td><td></td><td>String</td><td></td></tr>
</table>

### BodyOrientation
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>QuantizedFacings</td><td>-1</td><td>Integer</td><td>Number of facings for gameplay calculations. -1 indiciates auto-detection from sequence</td></tr>
<tr><td>CameraPitch</td><td>113</td><td>1D World Angle</td><td>Camera pitch for rotation calculations</td></tr>
</table>

### ValidateOrder

### SelectionDecorations
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Palette</td><td>chrome</td><td>String</td><td></td></tr>
</table>

### EditorTilesetFilter
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>RequireTilesets</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>ExcludeTilesets</td><td></td><td>Multiple String</td><td></td></tr>
</table>

### RevealsShroud
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Range</td><td>0</td><td>1D World Range</td><td></td></tr>
</table>

### Armor
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Type</td><td></td><td>String</td><td></td></tr>
</table>

### EditorAppearance
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>RelativeToTopLeft</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>UseTerrainPalette</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### Health
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>HP</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>Radius</td><td>426</td><td>1D World Range</td><td>Physical size of the unit used for damage calculations.  Impacts within this radius apply full damage</td></tr>
</table>

### PlayerHighlightPalette
Add this to the Player actor definition.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>BaseName</td><td>highlight</td><td>String</td><td>The prefix for the resulting player palettes</td></tr>
</table>

### FixedColorPalette
Add this to the World actor definition.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Base</td><td>terrain</td><td>String</td><td>The name of the palette to base off.</td></tr>
<tr><td>Name</td><td>resources</td><td>String</td><td>The name of the resulting palette</td></tr>
<tr><td>RemapIndex</td><td></td><td>Multiple Integer</td><td>Remap these indices to pre-defined colors.</td></tr>
<tr><td>Color</td><td>0,0,0</td><td>HSLColor</td><td>The fixed color to remap.</td></tr>
<tr><td>Ramp</td><td>0.05</td><td>Real Number</td><td>Luminosity range to span.</td></tr>
<tr><td>AllowModifiers</td><td>True</td><td>Boolean</td><td>Allow palette modifiers to change the palette.</td></tr>
</table>

### FrozenActorLayer

### PlayerColorPalette
Add this to the Player actor definition.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>BasePalette</td><td></td><td>String</td><td>The name of the palette to base off.</td></tr>
<tr><td>BaseName</td><td>player</td><td>String</td><td>The prefix for the resulting player palettes</td></tr>
<tr><td>RemapIndex</td><td></td><td>Multiple Integer</td><td>Remap these indices to player colors.</td></tr>
<tr><td>Ramp</td><td>0.05</td><td>Real Number</td><td>Luminosity range to span.</td></tr>
<tr><td>AllowModifiers</td><td>True</td><td>Boolean</td><td>Allow palette modifiers to change the palette.</td></tr>
</table>

### DeveloperMode
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Cash</td><td>20000</td><td>Integer</td><td></td></tr>
<tr><td>ResourceGrowth</td><td>100</td><td>Integer</td><td></td></tr>
<tr><td>FastBuild</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>FastCharge</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>DisableShroud</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>PathDebug</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>UnlimitedPower</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>BuildAnywhere</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>ShowCombatGeometry</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>ShowDebugGeometry</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### PlayerResources
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>SelectableCash</td><td>2500,5000,10000,20000</td><td>Multiple Integer</td><td></td></tr>
<tr><td>DefaultCash</td><td>5000</td><td>Integer</td><td></td></tr>
<tr><td>AdviceInterval</td><td>250</td><td>Integer</td><td></td></tr>
</table>

### DrawLineToTarget
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Ticks</td><td>60</td><td>Integer</td><td></td></tr>
</table>

### D2kResourceLayer
