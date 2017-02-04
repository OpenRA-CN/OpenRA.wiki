This documentation is aimed at modders. It displays all traits with default values and developer commentary. Please do not edit it directly, but add new `[Desc("String")]` tags to the source code. This file has been automatically generated for version release-20161019 of OpenRA.

* [OpenRA.Mods.Cnc.Traits](#openramodscnctraits)
 * [AttackPopupTurreted](#attackpopupturreted)
 * [ProductionAirdrop](#productionairdrop)
 * [IonCannonPower](#ioncannonpower)
* [OpenRA.Mods.Cnc.Traits.Render](#openramodscnctraitsrender)
 * [WithCargo](#withcargo)
 * [WithDeliveryAnimation](#withdeliveryanimation)
 * [WithGunboatBody](#withgunboatbody)
 * [WithReloadingSpriteTurret](#withreloadingspriteturret)
 * [WithRoof](#withroof)
* [OpenRA.Mods.Common.AI](#openramodscommonai)
 * [DummyAI](#dummyai)
 * [HackyAI](#hackyai)
* [OpenRA.Mods.Common.Commands](#openramodscommoncommands)
 * [ChatCommands](#chatcommands)
 * [DevCommands](#devcommands)
 * [HelpCommand](#helpcommand)
 * [PlayerCommands](#playercommands)
* [OpenRA.Mods.Common.Effects](#openramodscommoneffects)
 * [Contrail](#contrail)
* [OpenRA.Mods.Common.Scripting](#openramodscommonscripting)
 * [LuaScript](#luascript)
 * [ScriptTriggers](#scripttriggers)
 * [ScriptUpgradesCache](#scriptupgradescache)
* [OpenRA.Mods.Common.Traits](#openramodscommontraits)
 * [AcceptsSupplies](#acceptssupplies)
 * [Aircraft](#aircraft)
 * [AttackBomber](#attackbomber)
 * [AttackHeli](#attackheli)
 * [AttackPlane](#attackplane)
 * [FallsToEarth](#fallstoearth)
 * [FlyAwayOnIdle](#flyawayonidle)
 * [ReturnOnIdle](#returnonidle)
 * [AmmoPool](#ammopool)
 * [Armament](#armament)
 * [Armor](#armor)
 * [AttackCharge](#attackcharge)
 * [AttackFollow](#attackfollow)
 * [AttackFrontal](#attackfrontal)
 * [AttackGarrisoned](#attackgarrisoned)
 * [AttackOmni](#attackomni)
 * [AttackSuicides](#attacksuicides)
 * [AttackTurreted](#attackturreted)
 * [AttackMove](#attackmove)
 * [AttackWander](#attackwander)
 * [AutoCarryable](#autocarryable)
 * [AutoCarryall](#autocarryall)
 * [AutoTarget](#autotarget)
 * [AutoTargetIgnore](#autotargetignore)
 * [BlocksProjectiles](#blocksprojectiles)
 * [BodyOrientation](#bodyorientation)
 * [Buildable](#buildable)
 * [BaseBuilding](#basebuilding)
 * [BaseProvider](#baseprovider)
 * [Bib](#bib)
 * [Bridge](#bridge)
 * [BridgeHut](#bridgehut)
 * [GivesBuildableArea](#givesbuildablearea)
 * [Building](#building)
 * [BuildingInfluence](#buildinginfluence)
 * [Exit](#exit)
 * [FreeActor](#freeactor)
 * [FreeActorWithDelivery](#freeactorwithdelivery)
 * [Gate](#gate)
 * [LineBuild](#linebuild)
 * [LineBuildNode](#linebuildnode)
 * [PrimaryBuilding](#primarybuilding)
 * [RallyPoint](#rallypoint)
 * [Refinery](#refinery)
 * [RepairableBuilding](#repairablebuilding)
 * [RepairsUnits](#repairsunits)
 * [Reservable](#reservable)
 * [Burns](#burns)
 * [Capturable](#capturable)
 * [Captures](#captures)
 * [Cargo](#cargo)
 * [Carryable](#carryable)
 * [Carryall](#carryall)
 * [CashTrickler](#cashtrickler)
 * [Cloak](#cloak)
 * [CombatDebugOverlay](#combatdebugoverlay)
 * [Crate](#crate)
 * [CrateAction](#crateaction)
 * [DuplicateUnitCrateAction](#duplicateunitcrateaction)
 * [ExplodeCrateAction](#explodecrateaction)
 * [GiveCashCrateAction](#givecashcrateaction)
 * [GiveMcvCrateAction](#givemcvcrateaction)
 * [GiveUnitCrateAction](#giveunitcrateaction)
 * [GrantUpgradeCrateAction](#grantupgradecrateaction)
 * [HealUnitsCrateAction](#healunitscrateaction)
 * [HideMapCrateAction](#hidemapcrateaction)
 * [LevelUpCrateAction](#levelupcrateaction)
 * [RevealMapCrateAction](#revealmapcrateaction)
 * [SupportPowerCrateAction](#supportpowercrateaction)
 * [CreatesShroud](#createsshroud)
 * [Crushable](#crushable)
 * [CustomSelectionSize](#customselectionsize)
 * [CustomSellValue](#customsellvalue)
 * [DamagedByTerrain](#damagedbyterrain)
 * [Demolishable](#demolishable)
 * [Demolition](#demolition)
 * [DetectCloaked](#detectcloaked)
 * [EditorTilesetFilter](#editortilesetfilter)
 * [EjectOnDeath](#ejectondeath)
 * [EmitInfantryOnSell](#emitinfantryonsell)
 * [EngineerRepair](#engineerrepair)
 * [EngineerRepairable](#engineerrepairable)
 * [ExitsDebugOverlay](#exitsdebugoverlay)
 * [Explodes](#explodes)
 * [ExplosionOnDamageTransition](#explosionondamagetransition)
 * [ExternalCapturable](#externalcapturable)
 * [ExternalCapturableBar](#externalcapturablebar)
 * [ExternalCaptures](#externalcaptures)
 * [GainsExperience](#gainsexperience)
 * [GivesBounty](#givesbounty)
 * [GivesExperience](#givesexperience)
 * [GlobalUpgradable](#globalupgradable)
 * [Guard](#guard)
 * [Guardable](#guardable)
 * [Harvester](#harvester)
 * [Health](#health)
 * [Huntable](#huntable)
 * [Husk](#husk)
 * [IgnoresCloak](#ignorescloak)
 * [IgnoresDisguise](#ignoresdisguise)
 * [Immobile](#immobile)
 * [ScaredyCat](#scaredycat)
 * [TakeCover](#takecover)
 * [TerrainModifiesDamage](#terrainmodifiesdamage)
 * [JamsMissiles](#jamsmissiles)
 * [KillsSelf](#killsself)
 * [Mobile](#mobile)
 * [AlwaysVisible](#alwaysvisible)
 * [DisabledOverlay](#disabledoverlay)
 * [FrozenUnderFog](#frozenunderfog)
 * [HiddenUnderFog](#hiddenunderfog)
 * [HiddenUnderShroud](#hiddenundershroud)
 * [WithColoredOverlay](#WithColoredOverlay)
 * [DamageMultiplier](#damagemultiplier)
 * [FirepowerMultiplier](#firepowermultiplier)
 * [InaccuracyMultiplier](#inaccuracymultiplier)
 * [PowerMultiplier](#powermultiplier)
 * [RangeMultiplier](#rangemultiplier)
 * [ReloadDelayMultiplier](#reloaddelaymultiplier)
 * [SpeedMultiplier](#speedmultiplier)
 * [MustBeDestroyed](#mustbedestroyed)
 * [CloakPaletteEffect](#cloakpaletteeffect)
 * [FlashPaletteEffect](#flashpaletteeffect)
 * [GlobalLightingPaletteEffect](#globallightingpaletteeffect)
 * [MenuPaletteEffect](#menupaletteeffect)
 * [RotationPaletteEffect](#rotationpaletteeffect)
 * [ParaDrop](#paradrop)
 * [Parachutable](#parachutable)
 * [Passenger](#passenger)
 * [ActorGroupProxy](#actorgroupproxy)
 * [AllyRepair](#allyrepair)
 * [BaseAttackNotifier](#baseattacknotifier)
 * [ClassicProductionQueue](#classicproductionqueue)
 * [ConquestVictoryConditions](#conquestvictoryconditions)
 * [EnemyWatcher](#enemywatcher)
 * [GlobalUpgradeManager](#globalupgrademanager)
 * [HarvesterAttackNotifier](#harvesterattacknotifier)
 * [MissionObjectives](#missionobjectives)
 * [ObjectivesPanel](#objectivespanel)
 * [PlaceBeacon](#placebeacon)
 * [PlaceBuilding](#placebuilding)
 * [PlayerExperience](#playerexperience)
 * [PlayerStatistics](#playerstatistics)
 * [UpdatesPlayerStatistics](#updatesplayerstatistics)
 * [ProductionQueue](#productionqueue)
 * [ProvidesPrerequisite](#providesprerequisite)
 * [ProvidesTechPrerequisite](#providestechprerequisite)
 * [ResourceStorageWarning](#resourcestoragewarning)
 * [StrategicPoint](#strategicpoint)
 * [StrategicVictoryConditions](#strategicvictoryconditions)
 * [TechTree](#techtree)
 * [Plug](#plug)
 * [Pluggable](#pluggable)
 * [AffectedByPowerOutage](#affectedbypoweroutage)
 * [CanPowerDown](#canpowerdown)
 * [PowerManager](#powermanager)
 * [Power](#power)
 * [RequiresPower](#requirespower)
 * [ScalePowerWithHealth](#scalepowerwithhealth)
 * [PowerTooltip](#powertooltip)
 * [ProducibleWithLevel](#produciblewithlevel)
 * [Production](#production)
 * [ProductionFromMapEdge](#productionfrommapedge)
 * [ProductionParadrop](#productionparadrop)
 * [ProductionQueueFromSelection](#productionqueuefromselection)
 * [ProximityCaptor](#proximitycaptor)
 * [ProximityCapturable](#proximitycapturable)
 * [QuantizeFacingsFromSequence](#quantizefacingsfromsequence)
 * [RejectsOrders](#rejectsorders)
 * [CustomTerrainDebugOverlay](#customterraindebugoverlay)
 * [DrawLineToTarget](#drawlinetotarget)
 * [Repairable](#repairable)
 * [RepairableNear](#repairablenear)
 * [RepairsBridges](#repairsbridges)
 * [RevealsShroud](#revealsshroud)
 * [ScriptTags](#scripttags)
 * [SeedsResource](#seedsresource)
 * [SelfHealing](#selfhealing)
 * [Sellable](#sellable)
 * [ShakeOnDeath](#shakeondeath)
 * [SmokeTrailWhenDamaged](#smoketrailwhendamaged)
 * [SpawnActorOnDeath](#spawnactorondeath)
 * [StoresResources](#storesresources)
 * [SupplyTruck](#supplytruck)
 * [AirstrikePower](#airstrikepower)
 * [GrantUpgradePower](#grantupgradepower)
 * [NukePower](#nukepower)
 * [ProduceActorPower](#produceactorpower)
 * [SpawnActorPower](#spawnactorpower)
 * [SupportPowerManager](#supportpowermanager)
 * [Targetable](#targetable)
 * [ThrowsParticle](#throwsparticle)
 * [ThrowsShrapnel](#throwsshrapnel)
 * [EditorOnlyTooltip](#editoronlytooltip)
 * [Tooltip](#tooltip)
 * [TransformOnCapture](#transformoncapture)
 * [Transforms](#transforms)
 * [Turreted](#turreted)
 * [DeployToUpgrade](#deploytoupgrade)
 * [DisableOnUpgrade](#disableonupgrade)
 * [UpgradeActorsNear](#upgradeactorsnear)
 * [UpgradeManager](#upgrademanager)
 * [UpgradeOnDamageState](#upgradeondamagestate)
 * [UpgradeOnTerrain](#upgradeonterrain)
 * [Valued](#valued)
 * [Voiced](#voiced)
 * [Wanders](#wanders)
 * [BridgeLayer](#bridgelayer)
 * [CrateSpawner](#cratespawner)
 * [CreateMPPlayers](#creatempplayers)
 * [DomainIndex](#domainindex)
 * [EditorActorLayer](#editoractorlayer)
 * [EditorResourceLayer](#editorresourcelayer)
 * [EditorSelectionLayer](#editorselectionlayer)
 * [ExitsDebugOverlayManager](#exitsdebugoverlaymanager)
 * [LoadWidgetAtGameStart](#loadwidgetatgamestart)
 * [MPStartLocations](#mpstartlocations)
 * [MPStartUnits](#mpstartunits)
 * [MapBuildRadius](#mapbuildradius)
 * [MapCreeps](#mapcreeps)
 * [MapOptions](#mapoptions)
 * [MissionData](#missiondata)
 * [MusicPlaylist](#musicplaylist)
 * [PaletteFromCurrentTileset](#palettefromcurrenttileset)
 * [PaletteFromFile](#palettefromfile)
 * [PaletteFromPaletteWithAlpha](#palettefrompalettewithalpha)
 * [PaletteFromPlayerPaletteWithAlpha](#palettefromplayerpalettewithalpha)
 * [PaletteFromRGBA](#palettefromrgba)
 * [PathFinder](#pathfinder)
 * [PlayerPaletteFromCurrentTileset](#playerpalettefromcurrenttileset)
 * [RadarPings](#radarpings)
 * [ResourceClaimLayer](#resourceclaimlayer)
 * [ResourceLayer](#resourcelayer)
 * [ScriptLobbyDropdown](#scriptlobbydropdown)
 * [ShroudPalette](#shroudpalette)
 * [ShroudRenderer](#shroudrenderer)
 * [SmudgeLayer](#smudgelayer)
 * [SpawnMPUnits](#spawnmpunits)
 * [SpawnMapActors](#spawnmapactors)
 * [StartGameNotification](#startgamenotification)
 * [TerrainGeometryOverlay](#terraingeometryoverlay)
 * [ValidateOrder](#validateorder)
 * [VoxelNormalsPalette](#voxelnormalspalette)
 * [WarheadDebugOverlay](#warheaddebugoverlay)
 * [WeatherOverlay](#weatheroverlay)
* [OpenRA.Mods.Common.Traits.Radar](#openramodscommontraitsradar)
 * [AppearsOnRadar](#appearsonradar)
 * [JamsRadar](#jamsradar)
 * [ProvidesRadar](#providesradar)
 * [RadarColorFromTerrain](#radarcolorfromterrain)
* [OpenRA.Mods.Common.Traits.Render](#openramodscommontraitsrender)
 * [AutoSelectionSize](#autoselectionsize)
 * [Hovers](#hovers)
 * [LeavesTrails](#leavestrails)
 * [ProductionBar](#productionbar)
 * [RenderDebugState](#renderdebugstate)
 * [RenderDetectionCircle](#renderdetectioncircle)
 * [RenderNameTag](#rendernametag)
 * [RenderRangeCircle](#renderrangecircle)
 * [RenderSprites](#rendersprites)
 * [RenderSpritesEditorOnly](#renderspriteseditoronly)
 * [RenderVoxels](#rendervoxels)
 * [SelectionDecorations](#selectiondecorations)
 * [SupportPowerChargeBar](#supportpowerchargebar)
 * [TimedUpgradeBar](#timedupgradebar)
 * [VeteranProductionIconOverlay](#veteranproductioniconoverlay)
 * [WithAttackAnimation](#withattackanimation)
 * [WithAttackOverlay](#withattackoverlay)
 * [WithBuildingExplosion](#withbuildingexplosion)
 * [WithBuildingPlacedAnimation](#withbuildingplacedanimation)
 * [WithBuildingPlacedOverlay](#withbuildingplacedoverlay)
 * [WithChargeAnimation](#withchargeanimation)
 * [WithChargeOverlay](#withchargeoverlay)
 * [WithCrateBody](#withcratebody)
 * [WithDamageOverlay](#withdamageoverlay)
 * [WithDeathAnimation](#withdeathanimation)
 * [WithDecoration](#withdecoration)
 * [WithDockedOverlay](#withdockedoverlay)
 * [WithDockingAnimation](#withdockinganimation)
 * [WithFacingSpriteBody](#withfacingspritebody)
 * [WithGateSpriteBody](#withgatespritebody)
 * [WithHarvestAnimation](#withharvestanimation)
 * [WithHarvestOverlay](#withharvestoverlay)
 * [WithIdleAnimation](#withidleanimation)
 * [WithIdleOverlay](#withidleoverlay)
 * [WithInfantryBody](#withinfantrybody)
 * [WithMakeAnimation](#withmakeanimation)
 * [WithMoveAnimation](#withmoveanimation)
 * [WithMuzzleOverlay](#withmuzzleoverlay)
 * [WithParachute](#withparachute)
 * [WithProductionDoorOverlay](#withproductiondooroverlay)
 * [WithProductionOverlay](#withproductionoverlay)
 * [WithRangeCircle](#withrangecircle)
 * [WithRankDecoration](#withrankdecoration)
 * [WithRearmAnimation](#withrearmanimation)
 * [WithRepairAnimation](#withrepairanimation)
 * [WithRepairOverlay](#withrepairoverlay)
 * [WithResources](#withresources)
 * [WithShadow](#withshadow)
 * [WithSiloAnimation](#withsiloanimation)
 * [WithSpriteBarrel](#withspritebarrel)
 * [WithSpriteBody](#withspritebody)
 * [WithSpriteControlGroupDecoration](#withspritecontrolgroupdecoration)
 * [WithSpriteTurret](#withspriteturret)
 * [WithTextControlGroupDecoration](#withtextcontrolgroupdecoration)
 * [WithTextDecoration](#withtextdecoration)
 * [WithTurretedSpriteBody](#withturretedspritebody)
 * [WithVoxelBarrel](#withvoxelbarrel)
 * [WithVoxelBody](#withvoxelbody)
 * [WithVoxelTurret](#withvoxelturret)
 * [WithWallSpriteBody](#withwallspritebody)
* [OpenRA.Mods.Common.Traits.Sound](#openramodscommontraitssound)
 * [ActorLostNotification](#actorlostnotification)
 * [AmbientSound](#ambientsound)
 * [AnnounceOnBuild](#announceonbuild)
 * [AnnounceOnKill](#announceonkill)
 * [AnnounceOnSeen](#announceonseen)
 * [AttackSounds](#attacksounds)
 * [CaptureNotification](#capturenotification)
 * [DeathSounds](#deathsounds)
 * [SoundOnDamageTransition](#soundondamagetransition)
* [OpenRA.Mods.D2k.Traits](#openramodsd2ktraits)
 * [AttackSwallow](#attackswallow)
 * [AttractsWorms](#attractsworms)
 * [LaysTerrain](#laysterrain)
 * [HarvesterInsurance](#harvesterinsurance)
 * [Sandworm](#sandworm)
 * [SpiceBloom](#spicebloom)
 * [TemporaryOwnerManager](#temporaryownermanager)
 * [BuildableTerrainLayer](#buildableterrainlayer)
 * [D2kEditorResourceLayer](#d2keditorresourcelayer)
 * [D2kResourceLayer](#d2kresourcelayer)
 * [FogPaletteFromR8](#fogpalettefromr8)
 * [PaletteFromR8](#palettefromr8)
 * [PaletteFromScaledPalette](#palettefromscaledpalette)
 * [WormManager](#wormmanager)
 * [WormSpawner](#wormspawner)
* [OpenRA.Mods.D2k.Traits.Render](#openramodsd2ktraitsrender)
 * [WithCrumbleOverlay](#withcrumbleoverlay)
 * [WithDecorationCarryable](#withdecorationcarryable)
 * [WithDeliveryOverlay](#withdeliveryoverlay)
* [OpenRA.Mods.RA.Effects](#openramodsraeffects)
 * [GpsDot](#gpsdot)
* [OpenRA.Mods.RA.Traits](#openramodsratraits)
 * [AttackLeap](#attackleap)
 * [ClonesProducedUnits](#clonesproducedunits)
 * [Chronoshiftable](#chronoshiftable)
 * [Cloneable](#cloneable)
 * [DisguiseToolTip](#disguisetooltip)
 * [Disguise](#disguise)
 * [FrozenUnderFogUpdatedByGps](#frozenunderfogupdatedbygps)
 * [GpsWatcher](#gpswatcher)
 * [HarvesterHuskModifier](#harvesterhuskmodifier)
 * [InfiltrateForCash](#infiltrateforcash)
 * [InfiltrateForDecoration](#infiltratefordecoration)
 * [InfiltrateForExploration](#infiltrateforexploration)
 * [InfiltrateForPowerOutage](#infiltrateforpoweroutage)
 * [InfiltrateForSupportPower](#infiltrateforsupportpower)
 * [Infiltrates](#infiltrates)
 * [MadTank](#madtank)
 * [Mine](#mine)
 * [MineImmune](#mineimmune)
 * [Minelayer](#minelayer)
 * [ChronoshiftPaletteEffect](#chronoshiftpaletteeffect)
 * [LightPaletteRotator](#lightpaletterotator)
 * [PortableChrono](#portablechrono)
 * [RenderJammerCircle](#renderjammercircle)
 * [RenderShroudCircle](#rendershroudcircle)
 * [ChronoshiftPower](#chronoshiftpower)
 * [GpsPower](#gpspower)
 * [ParatroopersPower](#paratrooperspower)
* [OpenRA.Mods.RA.Traits.Render](#openramodsratraitsrender)
 * [WithDisguisingInfantryBody](#withdisguisinginfantrybody)
 * [WithLandingCraftAnimation](#withlandingcraftanimation)
* [OpenRA.Mods.TS.Traits](#openramodststraits)
 * [PlaceSimpleBeacon](#placesimplebeacon)
 * [LowBridge](#lowbridge)
 * [TiberianSunRefinery](#tiberiansunrefinery)
 * [AttackOrderPower](#attackorderpower)
 * [TSShroudPalette](#tsshroudpalette)
* [OpenRA.Mods.TS.Traits.Render](#openramodststraitsrender)
 * [WithDockingOverlay](#withdockingoverlay)
 * [WithPermanentInjury](#withpermanentinjury)
 * [WithVoxelUnloadBody](#withvoxelunloadbody)
 * [WithVoxelWalkerBody](#withvoxelwalkerbody)
* [OpenRA.Traits](#openratraits)
 * [DebugPauseState](#debugpausestate)
 * [DeveloperMode](#developermode)
 * [FixedColorPalette](#fixedcolorpalette)
 * [FrozenActorLayer](#frozenactorlayer)
 * [IndexedPlayerPalette](#indexedplayerpalette)
 * [PlayerColorPalette](#playercolorpalette)
 * [PlayerHighlightPalette](#playerhighlightpalette)
 * [PlayerResources](#playerresources)
 * [Selectable](#selectable)
 * [ActorMap](#actormap)
 * [Faction](#faction)
 * [ResourceType](#resourcetype)
 * [ScreenMap](#screenmap)
 * [ScreenShaker](#screenshaker)
 * [Shroud](#shroud)

## OpenRA.Mods.Cnc.Traits

### AttackPopupTurreted
Actor's turret rises from the ground before attacking.

Requires traits: [`Building`](#building), [`Turreted`](#turreted), [`WithTurretedSpriteBody`](#withturretedspritebody).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>CloseDelay</td><td>125</td><td>Integer</td><td>How many game ticks should pass before closing the actor's turret. </td></tr>
<tr><td>DefaultFacing</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>ClosedDamageMultiplier</td><td>50</td><td>Integer</td><td>The percentage of damage that is received while this actor is closed. </td></tr>
<tr><td>OpeningSequence</td><td>opening</td><td>String</td><td>Sequence to play when opening. </td></tr>
<tr><td>ClosingSequence</td><td>closing</td><td>String</td><td>Sequence to play when closing. </td></tr>
<tr><td>ClosedIdleSequence</td><td>closed-idle</td><td>String</td><td>Idle sequence to play when closed. </td></tr>
<tr><td>Armaments</td><td>primary, secondary</td><td>Multiple String</td><td>Armament names </td></tr>
<tr><td>Cursor</td><td></td><td>String</td><td></td></tr>
<tr><td>OutsideRangeCursor</td><td></td><td>String</td><td></td></tr>
<tr><td>AttackRequiresEnteringCell</td><td>False</td><td>Boolean</td><td>Does the attack type require the attacker to enter the target's cell? </td></tr>
<tr><td>IgnoresVisibility</td><td>False</td><td>Boolean</td><td>Does not care about shroud or fog. Enables the actor to launch an attack against a target even if he has no visibility of it. </td></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### ProductionAirdrop
Deliver the unit in production via skylift.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ReadyAudio</td><td>Reinforce</td><td>String</td><td></td></tr>
<tr><td>ActorType</td><td>c17</td><td>String</td><td>Cargo aircraft used for delivery. Must have the `Aircraft` trait. </td></tr>
<tr><td>Produces</td><td><em>(required)</em></td><td>Multiple String</td><td>e.g. Infantry, Vehicles, Aircraft, Buildings </td></tr>
</table>

### IonCannonPower
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>CameraActor</td><td></td><td>String</td><td>Actor to spawn when the attack starts </td></tr>
<tr><td>CameraRemoveDelay</td><td>25</td><td>Integer</td><td>Amount of time to keep the camera alive </td></tr>
<tr><td>Effect</td><td>ionsfx</td><td>String</td><td>Effect sequence sprite image </td></tr>
<tr><td>EffectSequence</td><td>idle</td><td>String</td><td>Effect sequence to display </td></tr>
<tr><td>EffectPalette</td><td>effect</td><td>String</td><td></td></tr>
<tr><td>Weapon</td><td>IonCannon</td><td>String</td><td>Which weapon to fire </td></tr>
<tr><td>WeaponDelay</td><td>7</td><td>Integer</td><td>Apply the weapon impact this many ticks into the effect </td></tr>
<tr><td>ChargeTime</td><td>0</td><td>Integer</td><td>Measured in seconds. </td></tr>
<tr><td>Icon</td><td></td><td>String</td><td></td></tr>
<tr><td>Description</td><td></td><td>String</td><td></td></tr>
<tr><td>LongDesc</td><td></td><td>String</td><td></td></tr>
<tr><td>AllowMultiple</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>OneShot</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>Cursor</td><td>ability</td><td>String</td><td>Cursor to display for using this support power. </td></tr>
<tr><td>StartFullyCharged</td><td>False</td><td>Boolean</td><td>If set to true, the support power will be fully charged when it becomes available. Normal rules apply for subsequent charges. </td></tr>
<tr><td>Prerequisites</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>BeginChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>BeginChargeSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSound</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSound</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSound</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSound</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>DisplayTimerStances</td><td>None</td><td>Stance</td><td>Defines to which players the timer is shown. </td></tr>
<tr><td>IconPalette</td><td>chrome</td><td>String</td><td>Palette used for the icon. </td></tr>
<tr><td>DisplayBeacon</td><td>False</td><td>Boolean</td><td>Beacons are only supported on the Airstrike, Paratroopers, and Nuke powers </td></tr>
<tr><td>BeaconPaletteIsPlayerPalette</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>BeaconPalette</td><td>player</td><td>String</td><td></td></tr>
<tr><td>BeaconImage</td><td>beacon</td><td>String</td><td></td></tr>
<tr><td>BeaconPoster</td><td></td><td>String</td><td></td></tr>
<tr><td>BeaconPosterPalette</td><td>chrome</td><td>String</td><td></td></tr>
<tr><td>ClockSequence</td><td>clock</td><td>String</td><td></td></tr>
<tr><td>ArrowSequence</td><td>arrow</td><td>String</td><td></td></tr>
<tr><td>CircleSequence</td><td>circles</td><td>String</td><td></td></tr>
<tr><td>DisplayRadarPing</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>RadarPingDuration</td><td>125</td><td>Integer</td><td>Measured in ticks. </td></tr>
<tr><td>OrderName</td><td>IonCannonPowerInfoOrder</td><td>String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

## OpenRA.Mods.Cnc.Traits.Render

### WithCargo
Renders the cargo loaded into the unit.

Requires traits: [`BodyOrientation`](#bodyorientation), [`Cargo`](#cargo).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>LocalOffset</td><td>0,0,0</td><td>Multiple 3D World Vector</td><td>Cargo position relative to turret or body in (forward, right, up) triples. The default offset should be in the middle of the list. </td></tr>
<tr><td>DisplayTypes</td><td></td><td>Set of String</td><td>Passenger CargoType to display. </td></tr>
</table>

### WithDeliveryAnimation
Building animation to play when ProductionAirdrop is used to deliver units.

Requires trait: [`WithSpriteBody`](#withspritebody).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ActiveSequence</td><td>active</td><td>String</td><td></td></tr>
<tr><td>IdleSequence</td><td>idle</td><td>String</td><td></td></tr>
</table>

### WithGunboatBody

Requires traits: [`BodyOrientation`](#bodyorientation), [`RenderSprites`](#rendersprites), [`Turreted`](#turreted).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Turret</td><td>primary</td><td>String</td><td>Turreted 'Turret' key to display </td></tr>
<tr><td>LeftSequence</td><td>left</td><td>String</td><td></td></tr>
<tr><td>RightSequence</td><td>right</td><td>String</td><td></td></tr>
<tr><td>WakeLeftSequence</td><td>wake-left</td><td>String</td><td></td></tr>
<tr><td>WakeRightSequence</td><td>wake-right</td><td>String</td><td></td></tr>
<tr><td>StartSequence</td><td></td><td>String</td><td>Animation to play when the actor is created. </td></tr>
<tr><td>Sequence</td><td>idle</td><td>String</td><td>Animation to play when the actor is idle. </td></tr>
<tr><td>PauseAnimationWhenDisabled</td><td>False</td><td>Boolean</td><td>Pause animation when actor is disabled. </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### WithReloadingSpriteTurret
Renders ammo-dependent turret graphics for units with the Turreted trait.

Requires traits: [`AmmoPool`](#ammopool), [`Armament`](#armament), [`BodyOrientation`](#bodyorientation), [`RenderSprites`](#rendersprites), [`Turreted`](#turreted).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>AmmoPoolName</td><td></td><td>String</td><td>AmmoPool to use for ammo-dependent sequences. </td></tr>
<tr><td>ReloadStages</td><td>-1</td><td>Integer</td><td>How many reload stages does this turret have. Defaults to AmmoPool's Ammo. Adds current reload stage to Sequence as suffix when a matching AmmoPool is present. </td></tr>
<tr><td>Sequence</td><td>turret</td><td>String</td><td>Sequence name to use </td></tr>
<tr><td>AimSequence</td><td></td><td>String</td><td>Sequence name to use when prepared to fire </td></tr>
<tr><td>Turret</td><td>primary</td><td>String</td><td>Turreted 'Turret' key to display </td></tr>
<tr><td>Recoils</td><td>True</td><td>Boolean</td><td>Render recoil </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### WithRoof
Provides an overlay for the Tiberian Dawn hover craft.

Requires trait: [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>roof</td><td>String</td><td></td></tr>
</table>

## OpenRA.Mods.Common.AI

### DummyAI
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td>Unnamed Bot</td><td>String</td><td>Ingame name this bot uses. </td></tr>
</table>

### HackyAI
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td>Unnamed Bot</td><td>String</td><td>Ingame name this bot uses. </td></tr>
<tr><td>SquadSize</td><td>8</td><td>Integer</td><td>Minimum number of units AI must have before attacking. </td></tr>
<tr><td>SquadSizeRandomBonus</td><td>30</td><td>Integer</td><td>Random number of up to this many units is added to squad size when creating an attack squad. </td></tr>
<tr><td>BuildingQueues</td><td>Building</td><td>Set of String</td><td>Production queues AI uses for buildings. </td></tr>
<tr><td>DefenseQueues</td><td>Defense</td><td>Set of String</td><td>Production queues AI uses for defenses. </td></tr>
<tr><td>AssignRolesInterval</td><td>20</td><td>Integer</td><td>Delay (in ticks) between giving out orders to units. </td></tr>
<tr><td>RushInterval</td><td>600</td><td>Integer</td><td>Delay (in ticks) between attempting rush attacks. </td></tr>
<tr><td>AttackForceInterval</td><td>30</td><td>Integer</td><td>Delay (in ticks) between updating squads. </td></tr>
<tr><td>MinimumAttackForceDelay</td><td>0</td><td>Integer</td><td>Minimum delay (in ticks) between creating squads. </td></tr>
<tr><td>MinOrderQuotientPerTick</td><td>5</td><td>Integer</td><td>Minimum portion of pending orders to issue each tick (e.g. 5 issues at least 1/5th of all pending orders). Excess orders remain queued for subsequent ticks. </td></tr>
<tr><td>MinimumExcessPower</td><td>0</td><td>Integer</td><td>Minimum excess power the AI should try to maintain. </td></tr>
<tr><td>StructureProductionInactiveDelay</td><td>125</td><td>Integer</td><td>Additional delay (in ticks) between structure production checks when there is no active production. StructureProductionRandomBonusDelay is added to this. </td></tr>
<tr><td>StructureProductionActiveDelay</td><td>0</td><td>Integer</td><td>Additional delay (in ticks) added between structure production checks when actively building things. Note: The total delay is gamespeed OrderLatency x 4 + this + StructureProductionRandomBonusDelay. </td></tr>
<tr><td>StructureProductionRandomBonusDelay</td><td>10</td><td>Integer</td><td>A random delay (in ticks) of up to this is added to active/inactive production delays. </td></tr>
<tr><td>StructureProductionResumeDelay</td><td>1500</td><td>Integer</td><td>Delay (in ticks) until retrying to build structure after the last 3 consecutive attempts failed. </td></tr>
<tr><td>MaximumFailedPlacementAttempts</td><td>3</td><td>Integer</td><td>After how many failed attempts to place a structure should AI give up and wait for StructureProductionResumeDelay before retrying. </td></tr>
<tr><td>MaxResourceCellsToCheck</td><td>3</td><td>Integer</td><td>How many randomly chosen cells with resources to check when deciding refinery placement. </td></tr>
<tr><td>CheckForNewBasesDelay</td><td>1500</td><td>Integer</td><td>Delay (in ticks) until rechecking for new BaseProviders. </td></tr>
<tr><td>MinimumDefenseRadius</td><td>5</td><td>Integer</td><td>Minimum range at which to build defensive structures near a combat hotspot. </td></tr>
<tr><td>MaximumDefenseRadius</td><td>20</td><td>Integer</td><td>Maximum range at which to build defensive structures near a combat hotspot. </td></tr>
<tr><td>NewProductionCashThreshold</td><td>5000</td><td>Integer</td><td>Try to build another production building if there is too much cash. </td></tr>
<tr><td>IdleBaseUnitsMaximum</td><td>12</td><td>Integer</td><td>Only produce units as long as there are less than this amount of units idling inside the base. </td></tr>
<tr><td>RushAttackScanRadius</td><td>15</td><td>Integer</td><td>Radius in cells around enemy BaseBuilder (Construction Yard) where AI scans for targets to rush. </td></tr>
<tr><td>ProtectUnitScanRadius</td><td>15</td><td>Integer</td><td>Radius in cells around the base that should be scanned for units to be protected. </td></tr>
<tr><td>RallyPointScanRadius</td><td>8</td><td>Integer</td><td>Radius in cells around a factory scanned for rally points by the AI. </td></tr>
<tr><td>MinBaseRadius</td><td>2</td><td>Integer</td><td>Minimum distance in cells from center of the base when checking for building placement. </td></tr>
<tr><td>MaxBaseRadius</td><td>20</td><td>Integer</td><td>Radius in cells around the center of the base to expand. </td></tr>
<tr><td>RestrictMCVDeploymentFallbackToBase</td><td>True</td><td>Boolean</td><td>Should deployment of additional MCVs be restricted to MaxBaseRadius if explicit deploy locations are missing or occupied? </td></tr>
<tr><td>CheckForWaterRadius</td><td>8</td><td>Integer</td><td>Radius in cells around each building with ProvideBuildableArea to check for a 3x3 area of water where naval structures can be built. Should match maximum adjacency of naval structures. </td></tr>
<tr><td>WaterTerrainTypes</td><td>Water</td><td>Set of String</td><td>Terrain types which are considered water for base building purposes. </td></tr>
<tr><td>HarvesterEnemyAvoidanceRadius</td><td>8c0</td><td>1D World Distance</td><td>Avoid enemy actors nearby when searching for a new resource patch. Should be somewhere near the max weapon range. </td></tr>
<tr><td>UnitQueues</td><td>Vehicle, Infantry, Plane, Ship, Aircraft</td><td>Set of String</td><td>Production queues AI uses for producing units. </td></tr>
<tr><td>ShouldRepairBuildings</td><td>True</td><td>Boolean</td><td>Should the AI repair its buildings if damaged? </td></tr>
<tr><td>UnitsToBuild</td><td></td><td>Dictionary<String,Real Number></td><td>What units to the AI should build. What % of the total army must be this type of unit. </td></tr>
<tr><td>UnitLimits</td><td></td><td>Dictionary<String,Integer></td><td>What units should the AI have a maximum limit to train. </td></tr>
<tr><td>BuildingFractions</td><td></td><td>Dictionary<String,Real Number></td><td>What buildings to the AI should build. What % of the total base must be this type of building. </td></tr>
<tr><td>UnitsCommonNames</td><td><em>(required)</em></td><td>UnitCategories</td><td>Tells the AI what unit types fall under the same common name. Supported entries are Mcv and ExcludeFromSquads. </td></tr>
<tr><td>BuildingCommonNames</td><td><em>(required)</em></td><td>BuildingCategories</td><td>Tells the AI what building types fall under the same common name. Possible keys are ConstructionYard, Power, Refinery, Silo , Barracks, Production, VehiclesFactory, NavalProduction. </td></tr>
<tr><td>BuildingLimits</td><td></td><td>Dictionary<String,Integer></td><td>What buildings should the AI have a maximum limit to build. </td></tr>
<tr><td>PowerDecisions</td><td>(Collection)</td><td>List`1</td><td>Tells the AI how to use its support powers. </td></tr>
<tr><td>CapturingActorTypes</td><td></td><td>Set of String</td><td>Actor types that can capture other actors (via `Captures` or `ExternalCaptures`). Leave this empty to disable capturing. </td></tr>
<tr><td>CapturableActorTypes</td><td></td><td>Set of String</td><td>Actor types that can be targeted for capturing. Leave this empty to include all actors. </td></tr>
<tr><td>MinimumCaptureDelay</td><td>375</td><td>Integer</td><td>Minimum delay (in ticks) between trying to capture with CapturingActorTypes. </td></tr>
<tr><td>MaximumCaptureTargetOptions</td><td>10</td><td>Integer</td><td>Maximum number of options to consider for capturing. If a value less than 1 is given 1 will be used instead. </td></tr>
<tr><td>CheckCaptureTargetsForVisibility</td><td>True</td><td>Boolean</td><td>Should visibility (Shroud, Fog, Cloak, etc) be considered when searching for capturable targets? </td></tr>
<tr><td>CapturableStances</td><td>Enemy, Neutral</td><td>Stance</td><td>Player stances that capturers should attempt to target. </td></tr>
</table>

## OpenRA.Mods.Common.Commands

### ChatCommands
Enables commands triggered by typing them into the chatbox. Attach this to the world actor.

### DevCommands
Enables developer cheats via the chatbox. Attach this to the world actor.

### HelpCommand
Shows a list of available commands in the chatbox. Attach this to the world actor.

### PlayerCommands
Allows the player to pause or surrender the game via the chatbox. Attach this to the world actor.

## OpenRA.Mods.Common.Effects

### Contrail
Draw a colored contrail behind this actor when they move.

Requires trait: [`BodyOrientation`](#bodyorientation).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td>Position relative to body </td></tr>
<tr><td>ZOffset</td><td>0</td><td>Integer</td><td>Offset for Z sorting. </td></tr>
<tr><td>TrailLength</td><td>25</td><td>Integer</td><td>Length of the trail (in ticks). </td></tr>
<tr><td>TrailWidth</td><td>0c64</td><td>1D World Distance</td><td>Width of the trail. </td></tr>
<tr><td>Color</td><td>FFFFFF</td><td>Color</td><td>RGB color of the contrail. </td></tr>
<tr><td>UsePlayerColor</td><td>True</td><td>Boolean</td><td>Use player remap color instead of a custom color? </td></tr>
</table>

## OpenRA.Mods.Common.Scripting

### LuaScript
Part of the new Lua API.

Requires trait: [`SpawnMapActors`](#spawnmapactors).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Scripts</td><td></td><td>Set of String</td><td></td></tr>
</table>

### ScriptTriggers
Allows map scripts to attach triggers to this actor via the Triggers global.

### ScriptUpgradesCache
Allows granting upgrades to actors from Lua scripts.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Upgrades</td><td></td><td>Set of String</td><td>Upgrades that can be granted from the scripts. </td></tr>
</table>

## OpenRA.Mods.Common.Traits

### AcceptsSupplies
Tag trait for `SupplyTruck` actors.

### Aircraft
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>CruiseAltitude</td><td>1c256</td><td>1D World Distance</td><td></td></tr>
<tr><td>IdealSeparation</td><td>1c682</td><td>1D World Distance</td><td></td></tr>
<tr><td>Repulsable</td><td>True</td><td>Boolean</td><td>Whether the aircraft can be repulsed. </td></tr>
<tr><td>RepulsionSpeed</td><td>-1</td><td>Integer</td><td>The speed at which the aircraft is repulsed from other aircraft. Specify -1 for normal movement speed. </td></tr>
<tr><td>RepairBuildings</td><td></td><td>Set of String</td><td></td></tr>
<tr><td>RearmBuildings</td><td></td><td>Set of String</td><td></td></tr>
<tr><td>InitialFacing</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>TurnSpeed</td><td>255</td><td>Integer</td><td></td></tr>
<tr><td>Speed</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>MinAirborneAltitude</td><td>1</td><td>Integer</td><td>Minimum altitude where this aircraft is considered airborne </td></tr>
<tr><td>LandableTerrainTypes</td><td></td><td>Set of String</td><td></td></tr>
<tr><td>MoveIntoShroud</td><td>True</td><td>Boolean</td><td>Can the actor be ordered to move in to shroud? </td></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
<tr><td>AirborneUpgrades</td><td></td><td>Multiple String</td><td>The upgrades to grant to self while airborne. </td></tr>
<tr><td>CruisingUpgrades</td><td></td><td>Multiple String</td><td>The upgrades to grant to self while at cruise altitude. </td></tr>
<tr><td>CanHover</td><td>False</td><td>Boolean</td><td>Can the actor hover in place mid-air? If not, then the actor will have to remain in motion (circle around). </td></tr>
<tr><td>LandWhenIdle</td><td>True</td><td>Boolean</td><td>Will this actor try to land after it has no more commands? </td></tr>
<tr><td>TurnToLand</td><td>False</td><td>Boolean</td><td>Does this actor need to turn before landing? </td></tr>
<tr><td>AbortOnResupply</td><td>True</td><td>Boolean</td><td>Does this actor cancel its previous activity after resupplying? </td></tr>
<tr><td>LandAltitude</td><td>0c0</td><td>1D World Distance</td><td></td></tr>
<tr><td>MaximumPitch</td><td>28</td><td>1D World Angle</td><td>How fast this actor ascends or descends when using horizontal take off/landing. </td></tr>
<tr><td>AltitudeVelocity</td><td>0c43</td><td>1D World Distance</td><td>How fast this actor ascends or descends when using vertical take off/landing. </td></tr>
<tr><td>TakeoffSound</td><td></td><td>String</td><td>Sound to play when the actor is taking off. </td></tr>
<tr><td>LandingSound</td><td></td><td>String</td><td>Sound to play when the actor is landing. </td></tr>
<tr><td>WaitDistanceFromResupplyBase</td><td>3c0</td><td>1D World Distance</td><td>The distance of the resupply base that the aircraft will wait for its turn. </td></tr>
<tr><td>NumberOfTicksToVerifyAvailableAirport</td><td>150</td><td>Integer</td><td>The number of ticks that a airplane will wait to make a new search for an available airport. </td></tr>
</table>

### AttackBomber
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Bombs</td><td>primary</td><td>String</td><td>Armament name </td></tr>
<tr><td>Guns</td><td>secondary</td><td>String</td><td>Armament name </td></tr>
<tr><td>FacingTolerance</td><td>2</td><td>Integer</td><td></td></tr>
<tr><td>Armaments</td><td>primary, secondary</td><td>Multiple String</td><td>Armament names </td></tr>
<tr><td>Cursor</td><td></td><td>String</td><td></td></tr>
<tr><td>OutsideRangeCursor</td><td></td><td>String</td><td></td></tr>
<tr><td>AttackRequiresEnteringCell</td><td>False</td><td>Boolean</td><td>Does the attack type require the attacker to enter the target's cell? </td></tr>
<tr><td>IgnoresVisibility</td><td>False</td><td>Boolean</td><td>Does not care about shroud or fog. Enables the actor to launch an attack against a target even if he has no visibility of it. </td></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### AttackHeli
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>FacingTolerance</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>Armaments</td><td>primary, secondary</td><td>Multiple String</td><td>Armament names </td></tr>
<tr><td>Cursor</td><td></td><td>String</td><td></td></tr>
<tr><td>OutsideRangeCursor</td><td></td><td>String</td><td></td></tr>
<tr><td>AttackRequiresEnteringCell</td><td>False</td><td>Boolean</td><td>Does the attack type require the attacker to enter the target's cell? </td></tr>
<tr><td>IgnoresVisibility</td><td>False</td><td>Boolean</td><td>Does not care about shroud or fog. Enables the actor to launch an attack against a target even if he has no visibility of it. </td></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### AttackPlane

Requires trait: [`Aircraft`](#aircraft).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>AttackTurnDelay</td><td>50</td><td>Integer</td><td>Delay, in game ticks, before turning to attack. </td></tr>
<tr><td>FacingTolerance</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>Armaments</td><td>primary, secondary</td><td>Multiple String</td><td>Armament names </td></tr>
<tr><td>Cursor</td><td></td><td>String</td><td></td></tr>
<tr><td>OutsideRangeCursor</td><td></td><td>String</td><td></td></tr>
<tr><td>AttackRequiresEnteringCell</td><td>False</td><td>Boolean</td><td>Does the attack type require the attacker to enter the target's cell? </td></tr>
<tr><td>IgnoresVisibility</td><td>False</td><td>Boolean</td><td>Does not care about shroud or fog. Enables the actor to launch an attack against a target even if he has no visibility of it. </td></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### FallsToEarth
Causes aircraft husks that are spawned in the air to crash to the ground.

Requires trait: [`Aircraft`](#aircraft).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Explosion</td><td>UnitExplode</td><td>String</td><td></td></tr>
<tr><td>Spins</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>Moves</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>Velocity</td><td>0c43</td><td>1D World Distance</td><td></td></tr>
</table>

### FlyAwayOnIdle
Leave the map when idle.

### ReturnOnIdle
Return to a player owned RearmBuildings. If none available, head back to base and circle over it.

Requires trait: [`Aircraft`](#aircraft).

### AmmoPool
Actor has a limited amount of ammo, after using it all the actor must reload in some way.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td>primary</td><td>String</td><td>Name of this ammo pool, used to link armaments to this pool. </td></tr>
<tr><td>Ammo</td><td>1</td><td>Integer</td><td>How much ammo does this pool contain when fully loaded. </td></tr>
<tr><td>InitialAmmo</td><td>-1</td><td>Integer</td><td>Initial ammo the actor is created with. Defaults to Ammo. </td></tr>
<tr><td>PipCount</td><td>-1</td><td>Integer</td><td>Defaults to value in Ammo. 0 means no visible pips. </td></tr>
<tr><td>PipType</td><td>Green</td><td>PipType</td><td>PipType to use for loaded ammo. </td></tr>
<tr><td>PipTypeEmpty</td><td>Transparent</td><td>PipType</td><td>PipType to use for empty ammo. </td></tr>
<tr><td>ReloadCount</td><td>1</td><td>Integer</td><td>How much ammo is reloaded after a certain period. </td></tr>
<tr><td>RearmSound</td><td></td><td>String</td><td>Sound to play for each reloaded ammo magazine. </td></tr>
<tr><td>ReloadDelay</td><td>50</td><td>Integer</td><td>Time to reload per ReloadCount on airfield etc. </td></tr>
<tr><td>SelfReloads</td><td>False</td><td>Boolean</td><td>Whether or not ammo is replenished on its own. </td></tr>
<tr><td>SelfReloadDelay</td><td>50</td><td>Integer</td><td>Time to reload per ReloadCount when actor 'SelfReloads'. </td></tr>
<tr><td>ResetOnFire</td><td>False</td><td>Boolean</td><td>Whether or not reload timer should be reset when ammo has been fired. </td></tr>
</table>

### Armament
Allows you to attach weapons to the unit (use @IdentifierSuffix for > 1)

Requires trait: [`AttackBase`](#attackbase).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td>primary</td><td>String</td><td></td></tr>
<tr><td>Weapon</td><td><em>(required)</em></td><td>String</td><td>Has to be defined in weapons.yaml as well. </td></tr>
<tr><td>AmmoPoolName</td><td>primary</td><td>String</td><td>Which limited ammo pool (if present) should this armament be assigned to. </td></tr>
<tr><td>Turret</td><td>primary</td><td>String</td><td>Which turret (if present) should this armament be assigned to. </td></tr>
<tr><td>FireDelay</td><td>0</td><td>Integer</td><td>Time (in frames) until the weapon can fire again. </td></tr>
<tr><td>LocalOffset</td><td></td><td>Multiple 3D World Vector</td><td>Muzzle position relative to turret or body. (forward, right, up) triples </td></tr>
<tr><td>LocalYaw</td><td></td><td>Multiple 1D World Angle</td><td>Muzzle yaw relative to turret or body. </td></tr>
<tr><td>Recoil</td><td>0c0</td><td>1D World Distance</td><td>Move the turret backwards when firing. </td></tr>
<tr><td>RecoilRecovery</td><td>0c9</td><td>1D World Distance</td><td>Recoil recovery per-frame </td></tr>
<tr><td>MuzzleSequence</td><td></td><td>String</td><td>Muzzle flash sequence to render </td></tr>
<tr><td>MuzzlePalette</td><td>effect</td><td>String</td><td>Palette to render Muzzle flash sequence in </td></tr>
<tr><td>MuzzleSplitFacings</td><td>0</td><td>Integer</td><td>Use multiple muzzle images if non-zero </td></tr>
<tr><td>TargetStances</td><td>Enemy</td><td>Stance</td><td></td></tr>
<tr><td>ForceTargetStances</td><td>Enemy, Neutral, Ally</td><td>Stance</td><td></td></tr>
<tr><td>Cursor</td><td>attack</td><td>String</td><td></td></tr>
<tr><td>OutsideRangeCursor</td><td>attackoutsiderange</td><td>String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### Armor
Used to define weapon efficiency modifiers with different percentages per Type.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Type</td><td></td><td>String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### AttackCharge
Charges up before being able to attack.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>MaxCharges</td><td>1</td><td>Integer</td><td>How many charges this actor has to attack with, once charged. </td></tr>
<tr><td>ReloadDelay</td><td>120</td><td>Integer</td><td>Reload time for all charges (in ticks). </td></tr>
<tr><td>InitialChargeDelay</td><td>22</td><td>Integer</td><td>Delay for initial charge attack (in ticks). </td></tr>
<tr><td>ChargeDelay</td><td>3</td><td>Integer</td><td>Delay between charge attacks (in ticks). </td></tr>
<tr><td>ChargeAudio</td><td></td><td>String</td><td>Sound to play when actor charges. </td></tr>
<tr><td>Armaments</td><td>primary, secondary</td><td>Multiple String</td><td>Armament names </td></tr>
<tr><td>Cursor</td><td></td><td>String</td><td></td></tr>
<tr><td>OutsideRangeCursor</td><td></td><td>String</td><td></td></tr>
<tr><td>AttackRequiresEnteringCell</td><td>False</td><td>Boolean</td><td>Does the attack type require the attacker to enter the target's cell? </td></tr>
<tr><td>IgnoresVisibility</td><td>False</td><td>Boolean</td><td>Does not care about shroud or fog. Enables the actor to launch an attack against a target even if he has no visibility of it. </td></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### AttackFollow
Actor will follow units until in range to attack them.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Armaments</td><td>primary, secondary</td><td>Multiple String</td><td>Armament names </td></tr>
<tr><td>Cursor</td><td></td><td>String</td><td></td></tr>
<tr><td>OutsideRangeCursor</td><td></td><td>String</td><td></td></tr>
<tr><td>AttackRequiresEnteringCell</td><td>False</td><td>Boolean</td><td>Does the attack type require the attacker to enter the target's cell? </td></tr>
<tr><td>IgnoresVisibility</td><td>False</td><td>Boolean</td><td>Does not care about shroud or fog. Enables the actor to launch an attack against a target even if he has no visibility of it. </td></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### AttackFrontal
Unit got to face the target
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>FacingTolerance</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>Armaments</td><td>primary, secondary</td><td>Multiple String</td><td>Armament names </td></tr>
<tr><td>Cursor</td><td></td><td>String</td><td></td></tr>
<tr><td>OutsideRangeCursor</td><td></td><td>String</td><td></td></tr>
<tr><td>AttackRequiresEnteringCell</td><td>False</td><td>Boolean</td><td>Does the attack type require the attacker to enter the target's cell? </td></tr>
<tr><td>IgnoresVisibility</td><td>False</td><td>Boolean</td><td>Does not care about shroud or fog. Enables the actor to launch an attack against a target even if he has no visibility of it. </td></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### AttackGarrisoned
Cargo can fire their weapons out of fire ports.

Requires trait: [`Cargo`](#cargo).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>PortOffsets</td><td><em>(required)</em></td><td>Multiple 3D World Vector</td><td>Fire port offsets in local coordinates. </td></tr>
<tr><td>PortYaws</td><td><em>(required)</em></td><td>Multiple 1D World Angle</td><td>Fire port yaw angles. </td></tr>
<tr><td>PortCones</td><td><em>(required)</em></td><td>Multiple 1D World Angle</td><td>Fire port yaw cone angle. </td></tr>
<tr><td>MuzzlePalette</td><td>effect</td><td>String</td><td></td></tr>
<tr><td>Armaments</td><td>primary, secondary</td><td>Multiple String</td><td>Armament names </td></tr>
<tr><td>Cursor</td><td></td><td>String</td><td></td></tr>
<tr><td>OutsideRangeCursor</td><td></td><td>String</td><td></td></tr>
<tr><td>AttackRequiresEnteringCell</td><td>False</td><td>Boolean</td><td>Does the attack type require the attacker to enter the target's cell? </td></tr>
<tr><td>IgnoresVisibility</td><td>False</td><td>Boolean</td><td>Does not care about shroud or fog. Enables the actor to launch an attack against a target even if he has no visibility of it. </td></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### AttackOmni
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Armaments</td><td>primary, secondary</td><td>Multiple String</td><td>Armament names </td></tr>
<tr><td>Cursor</td><td></td><td>String</td><td></td></tr>
<tr><td>OutsideRangeCursor</td><td></td><td>String</td><td></td></tr>
<tr><td>AttackRequiresEnteringCell</td><td>False</td><td>Boolean</td><td>Does the attack type require the attacker to enter the target's cell? </td></tr>
<tr><td>IgnoresVisibility</td><td>False</td><td>Boolean</td><td>Does not care about shroud or fog. Enables the actor to launch an attack against a target even if he has no visibility of it. </td></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### AttackSuicides
Does a suicide attack where it moves next to the target when used in combination with `Explodes`.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
</table>

### AttackTurreted
Actor has a visual turret used to attack.

Requires trait: [`Turreted`](#turreted).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Armaments</td><td>primary, secondary</td><td>Multiple String</td><td>Armament names </td></tr>
<tr><td>Cursor</td><td></td><td>String</td><td></td></tr>
<tr><td>OutsideRangeCursor</td><td></td><td>String</td><td></td></tr>
<tr><td>AttackRequiresEnteringCell</td><td>False</td><td>Boolean</td><td>Does the attack type require the attacker to enter the target's cell? </td></tr>
<tr><td>IgnoresVisibility</td><td>False</td><td>Boolean</td><td>Does not care about shroud or fog. Enables the actor to launch an attack against a target even if he has no visibility of it. </td></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### AttackMove
Provides access to the attack-move command, which will make the actor automatically engage viable targets while moving to the destination.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
</table>

### AttackWander
Will AttackMove to a random location within MoveRadius when idle.
This conflicts with player orders and should only be added to animal creeps.

Requires trait: [`AttackMove`](#attackmove).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>WanderMoveRadius</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>ReduceMoveRadiusDelay</td><td>5</td><td>Integer</td><td>Number of ticks to wait before decreasing the effective move radius. </td></tr>
<tr><td>MinMoveDelay</td><td>0</td><td>Integer</td><td>Minimum amount of ticks the actor will sit idly before starting to wander. </td></tr>
<tr><td>MaxMoveDelay</td><td>0</td><td>Integer</td><td>Maximum amount of ticks the actor will sit idly before starting to wander. </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### AutoCarryable
Can be carried by units with the trait `Carryall`.

Requires trait: [`UpgradeManager`](#upgrademanager).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>MinDistance</td><td>6c0</td><td>1D World Distance</td><td>Required distance away from destination before requesting a pickup. Default is 6 cells. </td></tr>
<tr><td>CarryableUpgrades</td><td></td><td>Multiple String</td><td>The upgrades to grant to self while waiting or being carried. </td></tr>
<tr><td>LocalOffset</td><td>0,0,0</td><td>3D World Vector</td><td>Carryall attachment point relative to body. </td></tr>
</table>

### AutoCarryall
Automatically transports harvesters with the Carryable trait between resource fields and refineries.

Requires traits: [`Aircraft`](#aircraft), [`BodyOrientation`](#bodyorientation).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>LoadingDelay</td><td>0</td><td>Integer</td><td>Delay on the ground while attaching an actor to the carryall. </td></tr>
<tr><td>UnloadingDelay</td><td>0</td><td>Integer</td><td>Delay on the ground while detacting an actor to the carryall. </td></tr>
<tr><td>LocalOffset</td><td>0,0,0</td><td>3D World Vector</td><td>Carryable attachment point relative to body. </td></tr>
<tr><td>DropRange</td><td>5c0</td><td>1D World Distance</td><td>Radius around the target drop location that are considered if the target tile is blocked. </td></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
</table>

### AutoTarget
The actor will automatically engage the enemy when it is in range.

Requires trait: [`AttackBase`](#attackbase).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>AllowMovement</td><td>True</td><td>Boolean</td><td>It will try to hunt down the enemy if it is not set to defend. </td></tr>
<tr><td>ScanRadius</td><td>-1</td><td>Integer</td><td>Set to a value >1 to override weapons maximum range for this. </td></tr>
<tr><td>InitialStanceAI</td><td>AttackAnything</td><td>UnitStance</td><td>Possible values are HoldFire, ReturnFire, Defend and AttackAnything. Used for computer-controlled players, both Lua-scripted and regular Skirmish AI alike. </td></tr>
<tr><td>InitialStance</td><td>Defend</td><td>UnitStance</td><td>Possible values are HoldFire, ReturnFire, Defend and AttackAnything. Used for human players. </td></tr>
<tr><td>EnableStances</td><td>True</td><td>Boolean</td><td>Allow the player to change the unit stance. </td></tr>
<tr><td>MinimumScanTimeInterval</td><td>3</td><td>Integer</td><td>Ticks to wait until next AutoTarget: attempt. </td></tr>
<tr><td>MaximumScanTimeInterval</td><td>8</td><td>Integer</td><td>Ticks to wait until next AutoTarget: attempt. </td></tr>
<tr><td>TargetWhenIdle</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>TargetWhenDamaged</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### AutoTargetIgnore
Will not get automatically targeted by enemy (like walls)

### BlocksProjectiles
This actor blocks bullets and missiles with 'Blockable' property.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Height</td><td>1c0</td><td>1D World Distance</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### BodyOrientation
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>QuantizedFacings</td><td>-1</td><td>Integer</td><td>Number of facings for gameplay calculations. -1 indicates auto-detection from another trait </td></tr>
<tr><td>CameraPitch</td><td>113</td><td>1D World Angle</td><td>Camera pitch for rotation calculations </td></tr>
<tr><td>UseClassicPerspectiveFudge</td><td>True</td><td>Boolean</td><td>Fudge the coordinate system angles like the early games. </td></tr>
<tr><td>UseClassicFacingFudge</td><td>False</td><td>Boolean</td><td>Fudge the coordinate system angles like the early games. </td></tr>
</table>

### Buildable
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Prerequisites</td><td></td><td>Multiple String</td><td>The prerequisite names that must be available before this can be built. This can be prefixed with ! to invert the prerequisite (disabling production if the prerequisite is available) and/or ~ to hide the actor from the production palette if the prerequisite is not available. Prerequisites are granted by actors with the ProvidesPrerequisite trait. </td></tr>
<tr><td>Queue</td><td></td><td>Set of String</td><td>Production queue(s) that can produce this. </td></tr>
<tr><td>BuildAtProductionType</td><td></td><td>String</td><td>Override the production structure type (from the Production Produces list) that this unit should be built at. </td></tr>
<tr><td>BuildLimit</td><td>0</td><td>Integer</td><td>Disable production when there are more than this many of this actor on the battlefield. Set to 0 to disable. </td></tr>
<tr><td>ForceFaction</td><td></td><td>String</td><td>Force a specific faction variant, overriding the faction of the producing actor. </td></tr>
<tr><td>IconPalette</td><td>chrome</td><td>String</td><td>Palette used for the production icon. </td></tr>
<tr><td>BuildDuration</td><td>-1</td><td>Integer</td><td>Base build time in frames (-1 indicates to use the unit's Value). </td></tr>
<tr><td>BuildDurationModifier</td><td>60</td><td>Integer</td><td>Percentage modifier to apply to the build duration. </td></tr>
<tr><td>BuildPaletteOrder</td><td>9999</td><td>Integer</td><td></td></tr>
</table>

### BaseBuilding
Tag trait for construction yard and MCVs. Used by the cycle bases hotkey to identify actors.

### BaseProvider
Limits the zone where buildings can be constructed to a radius around this actor.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Range</td><td>10c0</td><td>1D World Distance</td><td></td></tr>
<tr><td>Cooldown</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>InitialDelay</td><td>0</td><td>Integer</td><td></td></tr>
</table>

### Bib
Requires traits: [`Building`](#building), [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>bib</td><td>String</td><td></td></tr>
<tr><td>Palette</td><td>terrain</td><td>String</td><td></td></tr>
<tr><td>HasMinibib</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### Bridge
Requires traits: [`Building`](#building), [`Health`](#health).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Long</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>RepairPropagationDelay</td><td>20</td><td>Integer</td><td>Delay (in ticks) between repairing adjacent spans in long bridges </td></tr>
<tr><td>Template</td><td>0</td><td>UInt16</td><td></td></tr>
<tr><td>DamagedTemplate</td><td>0</td><td>UInt16</td><td></td></tr>
<tr><td>DestroyedTemplate</td><td>0</td><td>UInt16</td><td></td></tr>
<tr><td>DestroyedPlusNorthTemplate</td><td>0</td><td>UInt16</td><td></td></tr>
<tr><td>DestroyedPlusSouthTemplate</td><td>0</td><td>UInt16</td><td></td></tr>
<tr><td>DestroyedPlusBothTemplate</td><td>0</td><td>UInt16</td><td></td></tr>
<tr><td>ShorePieces</td><td>br1, br2</td><td>Multiple String</td><td></td></tr>
<tr><td>NorthOffset</td><td></td><td>Multiple Integer</td><td></td></tr>
<tr><td>SouthOffset</td><td></td><td>Multiple Integer</td><td></td></tr>
<tr><td>DemolishWeapon</td><td>Demolish</td><td>String</td><td>The name of the weapon to use when demolishing the bridge </td></tr>
</table>

### BridgeHut
Allows bridges to be targeted for demolition and repair.

### GivesBuildableArea
Remove this trait to limit base-walking by cheap or defensive buildings.

### Building
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>TerrainTypes</td><td></td><td>Set of String</td><td>Where you are allowed to place the building (Water, Clear, ...) </td></tr>
<tr><td>Adjacent</td><td>2</td><td>Integer</td><td>The range to the next building it can be constructed. Set it higher for walls. </td></tr>
<tr><td>Footprint</td><td>x</td><td>String</td><td>x means space it blocks, _ is a part that is passable by actors. </td></tr>
<tr><td>Dimensions</td><td>1,1</td><td>2D Cell Vector</td><td></td></tr>
<tr><td>RequiresBaseProvider</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>AllowInvalidPlacement</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>RemoveSmudgesOnBuild</td><td>True</td><td>Boolean</td><td>Clear smudges from underneath the building footprint. </td></tr>
<tr><td>RemoveSmudgesOnSell</td><td>True</td><td>Boolean</td><td>Clear smudges from underneath the building footprint on sell. </td></tr>
<tr><td>RemoveSmudgesOnTransform</td><td>True</td><td>Boolean</td><td>Clear smudges from underneath the building footprint on transform. </td></tr>
<tr><td>BuildSounds</td><td>placbldg.aud, build5.aud</td><td>Multiple String</td><td></td></tr>
<tr><td>UndeploySounds</td><td>cashturn.aud</td><td>Multiple String</td><td></td></tr>
</table>

### BuildingInfluence
A dictionary of buildings placed on the map. Attach this to the world actor.

### Exit
Where the unit should leave the building. Multiples are allowed if IDs are added: Exit@2, ...
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>SpawnOffset</td><td>0,0,0</td><td>3D World Vector</td><td>Offset at which that the exiting actor is spawned relative to the center of the producing actor. </td></tr>
<tr><td>ExitCell</td><td>0,0</td><td>2D Cell Vector</td><td>Cell offset where the exiting actor enters the ActorMap relative to the topleft cell of the producing actor. </td></tr>
<tr><td>Facing</td><td>-1</td><td>Integer</td><td></td></tr>
<tr><td>MoveIntoWorld</td><td>True</td><td>Boolean</td><td>AttackMove to a RallyPoint or stay where you are spawned. </td></tr>
<tr><td>ExitDelay</td><td>0</td><td>Integer</td><td>Number of ticks to wait before moving into the world. </td></tr>
</table>

### FreeActor
Player receives a unit for free once the building is placed. This also works for structures.
If you want more than one unit to appear copy this section and assign IDs like FreeActor@2, ...
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Actor</td><td><em>(required)</em></td><td>String</td><td>Name of the actor. </td></tr>
<tr><td>SpawnOffset</td><td>0,0</td><td>2D Cell Vector</td><td>Offset relative to the top-left cell of the building. </td></tr>
<tr><td>Facing</td><td>0</td><td>Integer</td><td>Which direction the unit should face. </td></tr>
</table>

### FreeActorWithDelivery
Player receives a unit for free once the building is placed.
If you want more than one unit to be delivered, copy this section and assign IDs like FreeActorWithDelivery@2, ...
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>DeliveringActor</td><td><em>(required)</em></td><td>String</td><td>Name of the delivering actor. This actor must have the `Carryall` trait </td></tr>
<tr><td>SpawnLocation</td><td>0,0</td><td>2D Cell Position</td><td>Cell coordinates for spawning the delivering actor. If left blank, the closest edge cell will be chosen. </td></tr>
<tr><td>DeliveryOffset</td><td>0,0</td><td>2D Cell Vector</td><td>Offset relative to the top-left cell of the building. </td></tr>
<tr><td>Actor</td><td><em>(required)</em></td><td>String</td><td>Name of the actor. </td></tr>
<tr><td>SpawnOffset</td><td>0,0</td><td>2D Cell Vector</td><td>Offset relative to the top-left cell of the building. </td></tr>
<tr><td>Facing</td><td>0</td><td>Integer</td><td>Which direction the unit should face. </td></tr>
</table>

### Gate
Will open and be passable for actors that appear friendly when there are no enemies in range.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>OpeningSound</td><td></td><td>String</td><td></td></tr>
<tr><td>ClosingSound</td><td></td><td>String</td><td></td></tr>
<tr><td>CloseDelay</td><td>150</td><td>Integer</td><td>Ticks until the gate closes. </td></tr>
<tr><td>TransitionDelay</td><td>33</td><td>Integer</td><td>Ticks until the gate is considered open. </td></tr>
<tr><td>BlocksProjectilesHeight</td><td>640</td><td>Integer</td><td>Blocks bullets scaled to open value. </td></tr>
<tr><td>TerrainTypes</td><td></td><td>Set of String</td><td>Where you are allowed to place the building (Water, Clear, ...) </td></tr>
<tr><td>Adjacent</td><td>2</td><td>Integer</td><td>The range to the next building it can be constructed. Set it higher for walls. </td></tr>
<tr><td>Footprint</td><td>x</td><td>String</td><td>x means space it blocks, _ is a part that is passable by actors. </td></tr>
<tr><td>Dimensions</td><td>1,1</td><td>2D Cell Vector</td><td></td></tr>
<tr><td>RequiresBaseProvider</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>AllowInvalidPlacement</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>RemoveSmudgesOnBuild</td><td>True</td><td>Boolean</td><td>Clear smudges from underneath the building footprint. </td></tr>
<tr><td>RemoveSmudgesOnSell</td><td>True</td><td>Boolean</td><td>Clear smudges from underneath the building footprint on sell. </td></tr>
<tr><td>RemoveSmudgesOnTransform</td><td>True</td><td>Boolean</td><td>Clear smudges from underneath the building footprint on transform. </td></tr>
<tr><td>BuildSounds</td><td>placbldg.aud, build5.aud</td><td>Multiple String</td><td></td></tr>
<tr><td>UndeploySounds</td><td>cashturn.aud</td><td>Multiple String</td><td></td></tr>
</table>

### LineBuild
Place the second actor in line to build more of the same at once (used for walls).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Range</td><td>5</td><td>Integer</td><td>The maximum allowed length of the line. </td></tr>
<tr><td>NodeTypes</td><td>wall</td><td>Set of String</td><td>LineBuildNode 'Types' to attach to. </td></tr>
</table>

### LineBuildNode
LineBuild actors attach to LineBuildNodes.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Types</td><td>wall</td><td>Set of String</td><td>This actor is of LineBuild 'NodeType'... </td></tr>
<tr><td>Connections</td><td>1,0, 0,1, -1,0, 0,-1</td><td>Multiple 2D Cell Vector</td><td>Cells (outside the footprint) that contain cells that can connect to this actor. </td></tr>
</table>

### PrimaryBuilding
Used together with ClassicProductionQueue.

Requires trait: [`UpgradeManager`](#upgrademanager).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Upgrades</td><td>primary</td><td>Multiple String</td><td>The upgrades to grant while the primary building. </td></tr>
<tr><td>SelectionNotification</td><td>PrimaryBuildingSelected</td><td>String</td><td>The speech notification to play when selecting a primary building. </td></tr>
</table>

### RallyPoint
Used to waypoint units after production or repair is finished.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Image</td><td>rallypoint</td><td>String</td><td></td></tr>
<tr><td>FlagSequence</td><td>flag</td><td>String</td><td></td></tr>
<tr><td>CirclesSequence</td><td>circles</td><td>String</td><td></td></tr>
<tr><td>Palette</td><td>player</td><td>String</td><td>Custom indicator palette name </td></tr>
<tr><td>IsPlayerPalette</td><td>True</td><td>Boolean</td><td>Custom palette is a player palette BaseName </td></tr>
<tr><td>Offset</td><td>1,3</td><td>2D Cell Vector</td><td></td></tr>
</table>

### Refinery
Requires trait: [`WithSpriteBody`](#withspritebody).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>DockAngle</td><td>0</td><td>Integer</td><td>Actual harvester facing when docking, 0-255 counter-clock-wise. </td></tr>
<tr><td>DockOffset</td><td>0,0</td><td>2D Cell Vector</td><td>Docking cell relative to top-left cell. </td></tr>
<tr><td>IsDragRequired</td><td>False</td><td>Boolean</td><td>Does the refinery require the harvester to be dragged in? </td></tr>
<tr><td>DragOffset</td><td>0,0,0</td><td>3D World Vector</td><td>Vector by which the harvester will be dragged when docking. </td></tr>
<tr><td>DragLength</td><td>0</td><td>Integer</td><td>In how many steps to perform the dragging? </td></tr>
<tr><td>DiscardExcessResources</td><td>False</td><td>Boolean</td><td>Discard resources once silo capacity has been reached. </td></tr>
<tr><td>ShowTicks</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>TickLifetime</td><td>30</td><td>Integer</td><td></td></tr>
<tr><td>TickVelocity</td><td>2</td><td>Integer</td><td></td></tr>
<tr><td>TickRate</td><td>10</td><td>Integer</td><td></td></tr>
</table>

### RepairableBuilding
Building can be repaired by the repair button.

Requires trait: [`Health`](#health).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>RepairPercent</td><td>20</td><td>Integer</td><td></td></tr>
<tr><td>RepairInterval</td><td>24</td><td>Integer</td><td></td></tr>
<tr><td>RepairStep</td><td>7</td><td>Integer</td><td></td></tr>
<tr><td>RepairBonuses</td><td>100, 150, 175, 200, 220, 240, 260, 280, 300</td><td>Multiple Integer</td><td></td></tr>
<tr><td>CancelWhenDisabled</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>IndicatorImage</td><td>allyrepair</td><td>String</td><td></td></tr>
<tr><td>IndicatorSequence</td><td>repair</td><td>String</td><td></td></tr>
<tr><td>IndicatorPalette</td><td></td><td>String</td><td>Overrides the IndicatorPalettePrefix. </td></tr>
<tr><td>IndicatorPalettePrefix</td><td>player</td><td>String</td><td>Suffixed by the internal repairing player name. </td></tr>
<tr><td>PlayerExperience</td><td>0</td><td>Integer</td><td>Experience gained by a player for repairing structures of allied players. </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### RepairsUnits
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ValuePercentage</td><td>20</td><td>Integer</td><td>Cost in % of the unit value to fully repair the unit. </td></tr>
<tr><td>HpPerStep</td><td>10</td><td>Integer</td><td></td></tr>
<tr><td>Interval</td><td>24</td><td>Integer</td><td>Time (in ticks) between two repair steps. </td></tr>
<tr><td>StartRepairingNotification</td><td>Repairing</td><td>String</td><td>The sound played when starting to repair a unit. </td></tr>
<tr><td>FinishRepairingNotification</td><td></td><td>String</td><td>The sound played when repairing a unit is done. </td></tr>
<tr><td>PlayerExperience</td><td>0</td><td>Integer</td><td>Experience gained by the player owning this actor for repairing an allied unit. </td></tr>
</table>

### Reservable
Reserve landing places for aircraft.

### Burns
This actor will play a fire animation over its body and take damage over time.

Requires trait: [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Anim</td><td>1</td><td>String</td><td></td></tr>
<tr><td>Damage</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>Interval</td><td>8</td><td>Integer</td><td></td></tr>
</table>

### Capturable
This actor can be captured by a unit with Captures: trait.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Type</td><td>building</td><td>String</td><td>Type listed under Types in Captures: trait of actors that can capture this). </td></tr>
<tr><td>AllowAllies</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>AllowNeutral</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>AllowEnemies</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>CaptureThreshold</td><td>50</td><td>Integer</td><td>Health percentage the target must be at (or below) before it can be captured. </td></tr>
<tr><td>CancelActivity</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### Captures
This actor can capture other actors which have the Capturable: trait.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>CaptureTypes</td><td>building</td><td>Set of String</td><td>Types of actors that it can capture, as long as the type also exists in the Capturable Type: trait. </td></tr>
<tr><td>Sabotage</td><td>True</td><td>Boolean</td><td>Unit will do damage to the actor instead of capturing it. Unit is destroyed when sabotaging. </td></tr>
<tr><td>SabotageHPRemoval</td><td>50</td><td>Integer</td><td>Only used if Sabotage=true. Sabotage damage expressed as a percentage of enemy health removed. </td></tr>
<tr><td>PlayerExperience</td><td>0</td><td>Integer</td><td>Experience granted to the capturing player. </td></tr>
<tr><td>PlayerExperienceStances</td><td>Enemy</td><td>Stance</td><td>Stance that the structure's previous owner needs to have for the capturing player to receive Experience. </td></tr>
<tr><td>SabotageCursor</td><td>capture</td><td>String</td><td></td></tr>
<tr><td>EnterCursor</td><td>enter</td><td>String</td><td></td></tr>
<tr><td>EnterBlockedCursor</td><td>enter-blocked</td><td>String</td><td></td></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
</table>

### Cargo
This actor can transport Passenger actors.

Requires trait: [`UpgradeManager`](#upgrademanager).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>MaxWeight</td><td>0</td><td>Integer</td><td>The maximum sum of Passenger.Weight that this actor can support. </td></tr>
<tr><td>PipCount</td><td>0</td><td>Integer</td><td>Number of pips to display when this actor is selected. </td></tr>
<tr><td>Types</td><td></td><td>Set of String</td><td>`Passenger.CargoType`s that can be loaded into this actor. </td></tr>
<tr><td>InitialUnits</td><td></td><td>Multiple String</td><td>A list of actor types that are initially spawned into this actor. </td></tr>
<tr><td>EjectOnSell</td><td>True</td><td>Boolean</td><td>When this actor is sold should all of its passengers be unloaded? </td></tr>
<tr><td>EjectOnDeath</td><td>False</td><td>Boolean</td><td>When this actor dies should all of its passengers be unloaded? </td></tr>
<tr><td>UnloadTerrainTypes</td><td></td><td>Set of String</td><td>Terrain types that this actor is allowed to eject actors onto. Leave empty for all terrain types. </td></tr>
<tr><td>UnloadVoice</td><td>Action</td><td>String</td><td>Voice to play when ordered to unload the passengers. </td></tr>
<tr><td>PassengerFacing</td><td>128</td><td>Integer</td><td>Which direction the passenger will face (relative to the transport) when unloading. </td></tr>
<tr><td>UnloadCursor</td><td>deploy</td><td>String</td><td>Cursor to display when able to unload the passengers. </td></tr>
<tr><td>UnloadBlockedCursor</td><td>deploy-blocked</td><td>String</td><td>Cursor to display when unable to unload the passengers. </td></tr>
<tr><td>LoadingUpgrades</td><td></td><td>Multiple String</td><td>The upgrades to grant to self while loading cargo. </td></tr>
</table>

### Carryable
Can be carried by actors with the `Carryall` trait.

Requires trait: [`UpgradeManager`](#upgrademanager).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>CarryableUpgrades</td><td></td><td>Multiple String</td><td>The upgrades to grant to self while waiting or being carried. </td></tr>
<tr><td>LocalOffset</td><td>0,0,0</td><td>3D World Vector</td><td>Carryall attachment point relative to body. </td></tr>
</table>

### Carryall
Transports actors with the `Carryable` trait.

Requires traits: [`Aircraft`](#aircraft), [`BodyOrientation`](#bodyorientation).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>LoadingDelay</td><td>0</td><td>Integer</td><td>Delay on the ground while attaching an actor to the carryall. </td></tr>
<tr><td>UnloadingDelay</td><td>0</td><td>Integer</td><td>Delay on the ground while detacting an actor to the carryall. </td></tr>
<tr><td>LocalOffset</td><td>0,0,0</td><td>3D World Vector</td><td>Carryable attachment point relative to body. </td></tr>
<tr><td>DropRange</td><td>5c0</td><td>1D World Distance</td><td>Radius around the target drop location that are considered if the target tile is blocked. </td></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
</table>

### CashTrickler
Lets the actor generate cash in a set periodic time.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Period</td><td>50</td><td>Integer</td><td>Number of ticks to wait between giving money. </td></tr>
<tr><td>Amount</td><td>15</td><td>Integer</td><td>Amount of money to give each time. </td></tr>
<tr><td>ShowTicks</td><td>True</td><td>Boolean</td><td>Whether to show the cash tick indicators (+$15 rising from actor). </td></tr>
<tr><td>CaptureAmount</td><td>0</td><td>Integer</td><td>Amount of money awarded for capturing the actor. </td></tr>
</table>

### Cloak
This unit can cloak and uncloak in specific situations.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>InitialDelay</td><td>10</td><td>Integer</td><td>Measured in game ticks. </td></tr>
<tr><td>CloakDelay</td><td>30</td><td>Integer</td><td>Measured in game ticks. </td></tr>
<tr><td>UncloakOn</td><td>Attack, Unload, Infiltrate, Demolish, Dock</td><td>UncloakType</td><td>Events leading to the actor getting uncloaked. Possible values are: Attack, Move, Unload, Infiltrate, Demolish, Dock and Damage </td></tr>
<tr><td>CloakSound</td><td></td><td>String</td><td></td></tr>
<tr><td>UncloakSound</td><td></td><td>String</td><td></td></tr>
<tr><td>Palette</td><td>cloak</td><td>String</td><td></td></tr>
<tr><td>IsPlayerPalette</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>CloakTypes</td><td>Cloak</td><td>Set of String</td><td></td></tr>
<tr><td>WhileCloakedUpgrades</td><td></td><td>Multiple String</td><td>The upgrades to grant to self while cloaked. </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### CombatDebugOverlay
Displays fireports, muzzle offsets, and hit areas in developer mode.

### Crate
Requires trait: [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Lifetime</td><td>0</td><td>Integer</td><td>Length of time (in seconds) until the crate gets removed automatically. A value of zero disables auto-removal. </td></tr>
<tr><td>TerrainTypes</td><td></td><td>Set of String</td><td>Allowed to land on. </td></tr>
<tr><td>CrushClass</td><td>crate</td><td>String</td><td>Define actors that can collect crates by setting this into the Crushes field from the Mobile trait. </td></tr>
</table>

### CrateAction
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>SelectionShares</td><td>10</td><td>Integer</td><td>Chance of getting this crate, assuming the collector is compatible. </td></tr>
<tr><td>Effect</td><td></td><td>String</td><td>An animation defined in sequence yaml(s) to draw. </td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td>Palette to draw the animation in. </td></tr>
<tr><td>Notification</td><td></td><td>String</td><td>Audio clip to play when the crate is collected. </td></tr>
<tr><td>TimeDelay</td><td>0</td><td>Integer</td><td>The earliest time (in ticks) that this crate action can occur on. </td></tr>
<tr><td>Prerequisites</td><td></td><td>Multiple String</td><td>Only allow this crate action when the collector has these prerequisites </td></tr>
<tr><td>ExcludedActorTypes</td><td></td><td>Multiple String</td><td>Actor types that this crate action will not occur for. </td></tr>
</table>

### DuplicateUnitCrateAction
Creates duplicates of the actor that collects the crate.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>MaxAmount</td><td>2</td><td>Integer</td><td>The maximum number of duplicates to make. </td></tr>
<tr><td>MinAmount</td><td>1</td><td>Integer</td><td>The minimum number of duplicates to make. Overrules MaxDuplicatesWorth. </td></tr>
<tr><td>MaxDuplicateValue</td><td>-1</td><td>Integer</td><td>The maximum total value allowed for the duplicates. Duplication stops if the total worth will exceed this number. -1 = no limit </td></tr>
<tr><td>MaxRadius</td><td>4</td><td>Integer</td><td>The maximum radius (in cells) that duplicates can be spawned. </td></tr>
<tr><td>ValidTargets</td><td>Ground, Water</td><td>Set of String</td><td>The list of unit target types we are allowed to duplicate. </td></tr>
<tr><td>ValidFactions</td><td></td><td>Set of String</td><td>Which factions this crate action can occur for. </td></tr>
<tr><td>Owner</td><td></td><td>String</td><td>Is the new duplicates given to a specific owner, regardless of whom collected it? </td></tr>
<tr><td>SelectionShares</td><td>10</td><td>Integer</td><td>Chance of getting this crate, assuming the collector is compatible. </td></tr>
<tr><td>Effect</td><td></td><td>String</td><td>An animation defined in sequence yaml(s) to draw. </td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td>Palette to draw the animation in. </td></tr>
<tr><td>Notification</td><td></td><td>String</td><td>Audio clip to play when the crate is collected. </td></tr>
<tr><td>TimeDelay</td><td>0</td><td>Integer</td><td>The earliest time (in ticks) that this crate action can occur on. </td></tr>
<tr><td>Prerequisites</td><td></td><td>Multiple String</td><td>Only allow this crate action when the collector has these prerequisites </td></tr>
<tr><td>ExcludedActorTypes</td><td></td><td>Multiple String</td><td>Actor types that this crate action will not occur for. </td></tr>
</table>

### ExplodeCrateAction
Fires a weapon at the location when collected.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Weapon</td><td><em>(required)</em></td><td>String</td><td>The weapon to fire upon collection. </td></tr>
<tr><td>SelectionShares</td><td>10</td><td>Integer</td><td>Chance of getting this crate, assuming the collector is compatible. </td></tr>
<tr><td>Effect</td><td></td><td>String</td><td>An animation defined in sequence yaml(s) to draw. </td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td>Palette to draw the animation in. </td></tr>
<tr><td>Notification</td><td></td><td>String</td><td>Audio clip to play when the crate is collected. </td></tr>
<tr><td>TimeDelay</td><td>0</td><td>Integer</td><td>The earliest time (in ticks) that this crate action can occur on. </td></tr>
<tr><td>Prerequisites</td><td></td><td>Multiple String</td><td>Only allow this crate action when the collector has these prerequisites </td></tr>
<tr><td>ExcludedActorTypes</td><td></td><td>Multiple String</td><td>Actor types that this crate action will not occur for. </td></tr>
</table>

### GiveCashCrateAction
Gives cash to the collector.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Amount</td><td>2000</td><td>Integer</td><td>Amount of cash to give. </td></tr>
<tr><td>UseCashTick</td><td>False</td><td>Boolean</td><td>Should the collected amount be displayed as a cash tick? </td></tr>
<tr><td>SelectionShares</td><td>10</td><td>Integer</td><td>Chance of getting this crate, assuming the collector is compatible. </td></tr>
<tr><td>Effect</td><td></td><td>String</td><td>An animation defined in sequence yaml(s) to draw. </td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td>Palette to draw the animation in. </td></tr>
<tr><td>Notification</td><td></td><td>String</td><td>Audio clip to play when the crate is collected. </td></tr>
<tr><td>TimeDelay</td><td>0</td><td>Integer</td><td>The earliest time (in ticks) that this crate action can occur on. </td></tr>
<tr><td>Prerequisites</td><td></td><td>Multiple String</td><td>Only allow this crate action when the collector has these prerequisites </td></tr>
<tr><td>ExcludedActorTypes</td><td></td><td>Multiple String</td><td>Actor types that this crate action will not occur for. </td></tr>
</table>

### GiveMcvCrateAction
Spawns units when collected.
Adjust selection shares when player has no base.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>NoBaseSelectionShares</td><td>1000</td><td>Integer</td><td>The selection shares to use if the collector has no base. </td></tr>
<tr><td>Units</td><td><em>(required)</em></td><td>Multiple String</td><td>The list of units to spawn. </td></tr>
<tr><td>ValidFactions</td><td></td><td>Set of String</td><td>Factions that are allowed to trigger this action. </td></tr>
<tr><td>Owner</td><td></td><td>String</td><td>Override the owner of the newly spawned unit: e.g. Creeps or Neutral </td></tr>
<tr><td>SelectionShares</td><td>10</td><td>Integer</td><td>Chance of getting this crate, assuming the collector is compatible. </td></tr>
<tr><td>Effect</td><td></td><td>String</td><td>An animation defined in sequence yaml(s) to draw. </td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td>Palette to draw the animation in. </td></tr>
<tr><td>Notification</td><td></td><td>String</td><td>Audio clip to play when the crate is collected. </td></tr>
<tr><td>TimeDelay</td><td>0</td><td>Integer</td><td>The earliest time (in ticks) that this crate action can occur on. </td></tr>
<tr><td>Prerequisites</td><td></td><td>Multiple String</td><td>Only allow this crate action when the collector has these prerequisites </td></tr>
<tr><td>ExcludedActorTypes</td><td></td><td>Multiple String</td><td>Actor types that this crate action will not occur for. </td></tr>
</table>

### GiveUnitCrateAction
Spawns units when collected.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Units</td><td><em>(required)</em></td><td>Multiple String</td><td>The list of units to spawn. </td></tr>
<tr><td>ValidFactions</td><td></td><td>Set of String</td><td>Factions that are allowed to trigger this action. </td></tr>
<tr><td>Owner</td><td></td><td>String</td><td>Override the owner of the newly spawned unit: e.g. Creeps or Neutral </td></tr>
<tr><td>SelectionShares</td><td>10</td><td>Integer</td><td>Chance of getting this crate, assuming the collector is compatible. </td></tr>
<tr><td>Effect</td><td></td><td>String</td><td>An animation defined in sequence yaml(s) to draw. </td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td>Palette to draw the animation in. </td></tr>
<tr><td>Notification</td><td></td><td>String</td><td>Audio clip to play when the crate is collected. </td></tr>
<tr><td>TimeDelay</td><td>0</td><td>Integer</td><td>The earliest time (in ticks) that this crate action can occur on. </td></tr>
<tr><td>Prerequisites</td><td></td><td>Multiple String</td><td>Only allow this crate action when the collector has these prerequisites </td></tr>
<tr><td>ExcludedActorTypes</td><td></td><td>Multiple String</td><td>Actor types that this crate action will not occur for. </td></tr>
</table>

### GrantUpgradeCrateAction
Grants an upgrade to the collector.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Upgrades</td><td><em>(required)</em></td><td>Multiple String</td><td>The upgrades to apply. </td></tr>
<tr><td>Duration</td><td>0</td><td>Integer</td><td>Duration of the upgrade (in ticks). Set to 0 for a permanent upgrade. </td></tr>
<tr><td>Range</td><td>0c3</td><td>1D World Distance</td><td>The range to search for extra collectors in. Extra collectors will also be granted the crate action. </td></tr>
<tr><td>MaxExtraCollectors</td><td>4</td><td>Integer</td><td>The maximum number of extra collectors to grant the crate action to. -1 = no limit </td></tr>
<tr><td>SelectionShares</td><td>10</td><td>Integer</td><td>Chance of getting this crate, assuming the collector is compatible. </td></tr>
<tr><td>Effect</td><td></td><td>String</td><td>An animation defined in sequence yaml(s) to draw. </td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td>Palette to draw the animation in. </td></tr>
<tr><td>Notification</td><td></td><td>String</td><td>Audio clip to play when the crate is collected. </td></tr>
<tr><td>TimeDelay</td><td>0</td><td>Integer</td><td>The earliest time (in ticks) that this crate action can occur on. </td></tr>
<tr><td>Prerequisites</td><td></td><td>Multiple String</td><td>Only allow this crate action when the collector has these prerequisites </td></tr>
<tr><td>ExcludedActorTypes</td><td></td><td>Multiple String</td><td>Actor types that this crate action will not occur for. </td></tr>
</table>

### HealUnitsCrateAction
Heals all actors that belong to the owner of the collector.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>SelectionShares</td><td>10</td><td>Integer</td><td>Chance of getting this crate, assuming the collector is compatible. </td></tr>
<tr><td>Effect</td><td></td><td>String</td><td>An animation defined in sequence yaml(s) to draw. </td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td>Palette to draw the animation in. </td></tr>
<tr><td>Notification</td><td></td><td>String</td><td>Audio clip to play when the crate is collected. </td></tr>
<tr><td>TimeDelay</td><td>0</td><td>Integer</td><td>The earliest time (in ticks) that this crate action can occur on. </td></tr>
<tr><td>Prerequisites</td><td></td><td>Multiple String</td><td>Only allow this crate action when the collector has these prerequisites </td></tr>
<tr><td>ExcludedActorTypes</td><td></td><td>Multiple String</td><td>Actor types that this crate action will not occur for. </td></tr>
</table>

### HideMapCrateAction
Hides the entire map in shroud.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>IncludeAllies</td><td>False</td><td>Boolean</td><td>Should the map also be hidden for the allies of the collector's owner? </td></tr>
<tr><td>SelectionShares</td><td>10</td><td>Integer</td><td>Chance of getting this crate, assuming the collector is compatible. </td></tr>
<tr><td>Effect</td><td></td><td>String</td><td>An animation defined in sequence yaml(s) to draw. </td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td>Palette to draw the animation in. </td></tr>
<tr><td>Notification</td><td></td><td>String</td><td>Audio clip to play when the crate is collected. </td></tr>
<tr><td>TimeDelay</td><td>0</td><td>Integer</td><td>The earliest time (in ticks) that this crate action can occur on. </td></tr>
<tr><td>Prerequisites</td><td></td><td>Multiple String</td><td>Only allow this crate action when the collector has these prerequisites </td></tr>
<tr><td>ExcludedActorTypes</td><td></td><td>Multiple String</td><td>Actor types that this crate action will not occur for. </td></tr>
</table>

### LevelUpCrateAction
Gives experience levels to the collector.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Levels</td><td>1</td><td>Integer</td><td>Number of experience levels to give. </td></tr>
<tr><td>Range</td><td>0c3</td><td>1D World Distance</td><td>The range to search for extra collectors in. Extra collectors will also be granted the crate action. </td></tr>
<tr><td>MaxExtraCollectors</td><td>4</td><td>Integer</td><td>The maximum number of extra collectors to grant the crate action to. </td></tr>
<tr><td>SelectionShares</td><td>10</td><td>Integer</td><td>Chance of getting this crate, assuming the collector is compatible. </td></tr>
<tr><td>Effect</td><td></td><td>String</td><td>An animation defined in sequence yaml(s) to draw. </td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td>Palette to draw the animation in. </td></tr>
<tr><td>Notification</td><td></td><td>String</td><td>Audio clip to play when the crate is collected. </td></tr>
<tr><td>TimeDelay</td><td>0</td><td>Integer</td><td>The earliest time (in ticks) that this crate action can occur on. </td></tr>
<tr><td>Prerequisites</td><td></td><td>Multiple String</td><td>Only allow this crate action when the collector has these prerequisites </td></tr>
<tr><td>ExcludedActorTypes</td><td></td><td>Multiple String</td><td>Actor types that this crate action will not occur for. </td></tr>
</table>

### RevealMapCrateAction
Reveals the entire map.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>IncludeAllies</td><td>False</td><td>Boolean</td><td>Should the map also be revealed for the allies of the collector's owner? </td></tr>
<tr><td>SelectionShares</td><td>10</td><td>Integer</td><td>Chance of getting this crate, assuming the collector is compatible. </td></tr>
<tr><td>Effect</td><td></td><td>String</td><td>An animation defined in sequence yaml(s) to draw. </td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td>Palette to draw the animation in. </td></tr>
<tr><td>Notification</td><td></td><td>String</td><td>Audio clip to play when the crate is collected. </td></tr>
<tr><td>TimeDelay</td><td>0</td><td>Integer</td><td>The earliest time (in ticks) that this crate action can occur on. </td></tr>
<tr><td>Prerequisites</td><td></td><td>Multiple String</td><td>Only allow this crate action when the collector has these prerequisites </td></tr>
<tr><td>ExcludedActorTypes</td><td></td><td>Multiple String</td><td>Actor types that this crate action will not occur for. </td></tr>
</table>

### SupportPowerCrateAction
Gives a supportpower to the collector.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Proxy</td><td><em>(required)</em></td><td>String</td><td>Which proxy actor, which grants the support power, to spawn. </td></tr>
<tr><td>SelectionShares</td><td>10</td><td>Integer</td><td>Chance of getting this crate, assuming the collector is compatible. </td></tr>
<tr><td>Effect</td><td></td><td>String</td><td>An animation defined in sequence yaml(s) to draw. </td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td>Palette to draw the animation in. </td></tr>
<tr><td>Notification</td><td></td><td>String</td><td>Audio clip to play when the crate is collected. </td></tr>
<tr><td>TimeDelay</td><td>0</td><td>Integer</td><td>The earliest time (in ticks) that this crate action can occur on. </td></tr>
<tr><td>Prerequisites</td><td></td><td>Multiple String</td><td>Only allow this crate action when the collector has these prerequisites </td></tr>
<tr><td>ExcludedActorTypes</td><td></td><td>Multiple String</td><td>Actor types that this crate action will not occur for. </td></tr>
</table>

### CreatesShroud
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Range</td><td>0c0</td><td>1D World Distance</td><td></td></tr>
<tr><td>Type</td><td>Footprint</td><td>VisibilityType</td><td>Possible values are CenterPosition (measure range from the center) and  Footprint (measure range from the footprint) </td></tr>
</table>

### Crushable
This actor is crushable.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>CrushSound</td><td></td><td>String</td><td>Sound to play when being crushed. </td></tr>
<tr><td>CrushClasses</td><td>infantry</td><td>Set of String</td><td>Which crush classes does this actor belong to. </td></tr>
<tr><td>WarnProbability</td><td>75</td><td>Integer</td><td>Probability of mobile actors noticing and evading a crush attempt. </td></tr>
<tr><td>CrushedByFriendlies</td><td>False</td><td>Boolean</td><td>Will friendly units just crush me instead of pathing around. </td></tr>
</table>

### CustomSelectionSize
Special case trait for actors that need to define targetable area and screen map bounds manually.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>CustomBounds</td><td><em>(required)</em></td><td>Multiple Integer</td><td></td></tr>
</table>

### CustomSellValue
Allow a non-standard sell/repair value to avoid buy-sell exploits.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Value</td><td><em>(required)</em></td><td>Integer</td><td></td></tr>
</table>

### DamagedByTerrain
This actor receives damage from the given weapon when on the specified terrain type.

Requires trait: [`Health`](#health).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Damage</td><td><em>(required)</em></td><td>Integer</td><td>Amount of damage received per DamageInterval ticks. </td></tr>
<tr><td>DamageInterval</td><td>0</td><td>Integer</td><td>Delay between receiving damage. </td></tr>
<tr><td>DamageTypes</td><td></td><td>Set of String</td><td>Apply the damage using these damagetypes. </td></tr>
<tr><td>Terrain</td><td><em>(required)</em></td><td>Multiple String</td><td>Terrain types where the actor will take damage. </td></tr>
<tr><td>DamageThreshold</td><td>0</td><td>Integer</td><td>Percentage health below which the actor will not receive further damage. </td></tr>
<tr><td>StartOnThreshold</td><td>False</td><td>Boolean</td><td>Inflict damage down to the DamageThreshold when the actor gets created on damaging terrain. </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### Demolishable
Handle demolitions from C4 explosives.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>PreventsEjectOnDeath</td><td>False</td><td>Boolean</td><td>If true and this actor has EjectOnDeath, no actor will be spawned. </td></tr>
</table>

### Demolition
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>DetonationDelay</td><td>45</td><td>Integer</td><td>Delay to demolish the target once the explosive device is planted. Measured in game ticks. Default is 1.8 seconds. </td></tr>
<tr><td>Flashes</td><td>3</td><td>Integer</td><td>Number of times to flash the target. </td></tr>
<tr><td>FlashesDelay</td><td>4</td><td>Integer</td><td>Delay before the flashing starts. </td></tr>
<tr><td>FlashInterval</td><td>4</td><td>Integer</td><td>Interval between each flash. </td></tr>
<tr><td>FlashDuration</td><td>3</td><td>Integer</td><td>Duration of each flash. </td></tr>
<tr><td>EnterBehaviour</td><td>Exit</td><td>EnterBehaviour</td><td>Behaviour when entering the structure. Possible values are Exit, Suicide, Dispose. </td></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td>Voice string when planting explosive charges. </td></tr>
<tr><td>Cursor</td><td>c4</td><td>String</td><td></td></tr>
</table>

### DetectCloaked
Actor can reveal Cloak actors in a specified range.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>CloakTypes</td><td>Cloak</td><td>Set of String</td><td>Specific cloak classifications I can reveal. </td></tr>
<tr><td>Range</td><td>5c0</td><td>1D World Distance</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### EditorTilesetFilter
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>RequireTilesets</td><td></td><td>Set of String</td><td></td></tr>
<tr><td>ExcludeTilesets</td><td></td><td>Set of String</td><td></td></tr>
</table>

### EjectOnDeath
Eject a ground soldier or a paratrooper while in the air.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>PilotActor</td><td>E1</td><td>String</td><td>Name of the unit to eject. This actor type needs to have the Parachutable trait defined. </td></tr>
<tr><td>SuccessRate</td><td>50</td><td>Integer</td><td>Probability that the aircraft's pilot gets ejected once the aircraft is destroyed. </td></tr>
<tr><td>ChuteSound</td><td>chute1.aud</td><td>String</td><td>Sound to play when ejecting the pilot from the aircraft. </td></tr>
<tr><td>EjectInAir</td><td>False</td><td>Boolean</td><td>Can a destroyed aircraft eject its pilot while it has not yet fallen to ground level? </td></tr>
<tr><td>EjectOnGround</td><td>False</td><td>Boolean</td><td>Can a destroyed aircraft eject its pilot when it falls to ground level? </td></tr>
<tr><td>AllowUnsuitableCell</td><td>False</td><td>Boolean</td><td>Risks stuck units when they don't have the Paratrooper trait. </td></tr>
</table>

### EmitInfantryOnSell
Spawn new actors when sold.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ValuePercent</td><td>40</td><td>Integer</td><td></td></tr>
<tr><td>MinHpPercent</td><td>30</td><td>Integer</td><td></td></tr>
<tr><td>ActorTypes</td><td>e1</td><td>Multiple String</td><td>Be sure to use lowercase. Default value is "e1". </td></tr>
<tr><td>Factions</td><td></td><td>Set of String</td><td>Spawns actors only if the selling player's faction is in this list. Leave empty to allow all factions by default. </td></tr>
</table>

### EngineerRepair
Can instantly repair other actors, but gets consumed afterwards.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
<tr><td>EnterBehaviour</td><td>Dispose</td><td>EnterBehaviour</td><td>Behaviour when entering the structure. Possible values are Exit, Suicide, Dispose. </td></tr>
</table>

### EngineerRepairable
Eligible for instant repair.

### ExitsDebugOverlay
Displays `Exit` data for factories.

Requires trait: [`Exit`](#exit).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>DrawPerimiterCellVectors</td><td>True</td><td>Boolean</td><td>Should cell vectors be drawn for each perimeter cell? </td></tr>
<tr><td>DrawExitCellVectors</td><td>True</td><td>Boolean</td><td>Should cell vectors be drawn for each exit cell? </td></tr>
<tr><td>DrawSpawnOffsetLines</td><td>True</td><td>Boolean</td><td>Should lines be drawn for each exit (from spawn offset to the center of the exit cell)? </td></tr>
</table>

### Explodes
This actor explodes when killed.

Requires trait: [`Health`](#health).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Weapon</td><td><em>(required)</em></td><td>String</td><td>Weapon to use for explosion if ammo/payload is loaded. </td></tr>
<tr><td>EmptyWeapon</td><td>UnitExplode</td><td>String</td><td>Weapon to use for explosion if no ammo/payload is loaded. </td></tr>
<tr><td>LoadedChance</td><td>100</td><td>Integer</td><td>Chance that the explosion will use Weapon if the actor has ammo/payload. </td></tr>
<tr><td>Chance</td><td>100</td><td>Integer</td><td>Chance that this actor will explode at all. </td></tr>
<tr><td>DamageThreshold</td><td>0</td><td>Integer</td><td>Health level at which actor will explode. </td></tr>
<tr><td>DeathTypes</td><td></td><td>Set of String</td><td>DeathType(s) that trigger the explosion. Leave empty to always trigger an explosion. </td></tr>
</table>

### ExplosionOnDamageTransition
This actor triggers an explosion on itself when transitioning to a specific damage state.

Requires trait: [`Health`](#health).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Weapon</td><td><em>(required)</em></td><td>String</td><td>Weapon to use for explosion. </td></tr>
<tr><td>DamageState</td><td>Heavy</td><td>DamageState</td><td>At which damage state explosion will trigger. </td></tr>
<tr><td>TriggerOnlyOnce</td><td>False</td><td>Boolean</td><td>Should the explosion only be triggered once? </td></tr>
</table>

### ExternalCapturable
This actor can be captured by a unit with ExternalCaptures: trait.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Type</td><td>building</td><td>String</td><td>Type of actor (the ExternalCaptures: trait defines what Types it can capture). </td></tr>
<tr><td>AllowAllies</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>AllowNeutral</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>AllowEnemies</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>CaptureCompleteTime</td><td>15</td><td>Integer</td><td>Seconds it takes to change the owner. You might want to add a ExternalCapturableBar: trait, too. </td></tr>
<tr><td>PreventsAutoTarget</td><td>True</td><td>Boolean</td><td>Whether to prevent autotargeting this actor while it is being captured by an ally. </td></tr>
</table>

### ExternalCapturableBar
Visualize the remaining CaptureCompleteTime from ExternalCapturable: trait.

Requires trait: [`ExternalCapturable`](#externalcapturable).

### ExternalCaptures
This actor can capture other actors which have the ExternalCapturable: trait.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>CaptureTypes</td><td>building</td><td>Set of String</td><td>Types of actors that it can capture, as long as the type also exists in the ExternalCapturable Type: trait. </td></tr>
<tr><td>ConsumeActor</td><td>False</td><td>Boolean</td><td>Destroy the unit after capturing. </td></tr>
<tr><td>PlayerExperience</td><td>0</td><td>Integer</td><td>Experience granted to the capturing player. </td></tr>
<tr><td>PlayerExperienceStances</td><td>Enemy</td><td>Stance</td><td>Stance that the structure's previous owner needs to have for the capturing player to receive Experience. </td></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
<tr><td>CaptureCursor</td><td>ability</td><td>String</td><td></td></tr>
<tr><td>CaptureBlockedCursor</td><td>move-blocked</td><td>String</td><td></td></tr>
</table>

### GainsExperience
This actor's experience increases when it has killed a GivesExperience actor.

Requires traits: [`UpgradeManager`](#upgrademanager), [`Valued`](#valued).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Upgrades</td><td><em>(required)</em></td><td>Dictionary<Integer,Multiple String></td><td>Upgrades to grant at each level. Key is the XP requirements for each level as a percentage of our own value. Value is a list of the upgrade types to grant </td></tr>
<tr><td>LevelUpPalette</td><td>effect</td><td>String</td><td>Palette for the level up sprite. </td></tr>
<tr><td>SuppressLevelupAnimation</td><td>True</td><td>Boolean</td><td>Should the level-up animation be suppressed when actor is created? </td></tr>
</table>

### GivesBounty
When killed, this actor causes the attacking player to receive money.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Percentage</td><td>10</td><td>Integer</td><td>Percentage of the killed actor's Cost or CustomSellValue to be given. </td></tr>
<tr><td>LevelMod</td><td>125</td><td>Integer</td><td>Scale bounty based on the veterancy of the killed unit. The value is given in percent. </td></tr>
<tr><td>ValidStances</td><td>Enemy, Neutral</td><td>Stance</td><td>Stance the attacking player needs to receive the bounty. </td></tr>
<tr><td>ShowBounty</td><td>True</td><td>Boolean</td><td>Whether to show a floating text announcing the won bounty. </td></tr>
<tr><td>DeathTypes</td><td></td><td>Set of String</td><td>DeathTypes for which a bounty should be granted. Use an empty list (the default) to allow all DeathTypes. </td></tr>
</table>

### GivesExperience
This actor gives experience to a GainsExperience actor when they are killed.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Experience</td><td>-1</td><td>Integer</td><td>If -1, use the value of the unit cost. </td></tr>
<tr><td>ValidStances</td><td>Enemy, Neutral</td><td>Stance</td><td>Stance the attacking player needs to receive the experience. </td></tr>
<tr><td>ActorExperienceModifier</td><td>10000</td><td>Integer</td><td>Percentage of the `Experience` value that is being granted to the killing actor. </td></tr>
<tr><td>PlayerExperienceModifier</td><td>0</td><td>Integer</td><td>Percentage of the `Experience` value that is being granted to the player owning the killing actor. </td></tr>
</table>

### GlobalUpgradable
Grants upgrades to the actor this is attached to when prerequisites are available.

Requires trait: [`UpgradeManager`](#upgrademanager).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Upgrades</td><td><em>(required)</em></td><td>Multiple String</td><td>List of upgrades to apply. </td></tr>
<tr><td>Prerequisites</td><td><em>(required)</em></td><td>Multiple String</td><td>List of required prerequisites. </td></tr>
</table>

### Guard
The player can give this unit the order to follow and protect friendly units with the Guardable trait.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
</table>

### Guardable
This unit can be guarded (followed and protected) by a Guard unit.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Range</td><td>2c0</td><td>1D World Distance</td><td>Maximum range that guarding actors will maintain. </td></tr>
</table>

### Harvester
Requires trait: [`Mobile`](#mobile).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>DeliveryBuildings</td><td></td><td>Set of String</td><td></td></tr>
<tr><td>SearchForDeliveryBuildingDelay</td><td>125</td><td>Integer</td><td>How long (in ticks) to wait until (re-)checking for a nearby available DeliveryBuilding if not yet linked to one. </td></tr>
<tr><td>UnblockCell</td><td>0,4</td><td>2D Cell Vector</td><td>Cell to move to when automatically unblocking DeliveryBuilding. </td></tr>
<tr><td>Capacity</td><td>28</td><td>Integer</td><td>How much resources it can carry. </td></tr>
<tr><td>BaleLoadDelay</td><td>4</td><td>Integer</td><td></td></tr>
<tr><td>BaleUnloadDelay</td><td>4</td><td>Integer</td><td>How fast it can dump it's carryage. </td></tr>
<tr><td>PipCount</td><td>7</td><td>Integer</td><td>How many squares to show the fill level. </td></tr>
<tr><td>HarvestFacings</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>Resources</td><td></td><td>Set of String</td><td>Which resources it can harvest. </td></tr>
<tr><td>FullyLoadedSpeed</td><td>85</td><td>Integer</td><td>Percentage of maximum speed when fully loaded. </td></tr>
<tr><td>SearchOnCreation</td><td>True</td><td>Boolean</td><td>Automatically scan for resources when created. </td></tr>
<tr><td>SearchFromProcRadius</td><td>24</td><td>Integer</td><td>Initial search radius (in cells) from the refinery that created us. </td></tr>
<tr><td>SearchFromOrderRadius</td><td>12</td><td>Integer</td><td>Search radius (in cells) from the last harvest order location to find more resources. </td></tr>
<tr><td>MaxIdleDuration</td><td>25</td><td>Integer</td><td>Maximum duration of being idle before queueing a Wait activity. </td></tr>
<tr><td>WaitDuration</td><td>25</td><td>Integer</td><td>Duration to wait before becoming idle again. </td></tr>
<tr><td>HarvestVoice</td><td>Action</td><td>String</td><td></td></tr>
<tr><td>DeliverVoice</td><td>Action</td><td>String</td><td></td></tr>
</table>

### Health
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>HP</td><td>0</td><td>Integer</td><td>HitPoints </td></tr>
<tr><td>NotifyAppliedDamage</td><td>True</td><td>Boolean</td><td>Trigger interfaces such as AnnounceOnKill? </td></tr>
<tr><td>Shape</td><td></td><td>IHitShape</td><td></td></tr>
</table>

### Huntable
This actor can be targeted by the Hunt activity.

### Husk
Spawns remains of a husk actor with the correct facing.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>AllowedTerrain</td><td></td><td>Set of String</td><td></td></tr>
</table>

### IgnoresCloak
This actor does not care about any type of cloak its targets might have, regardless of distance.

### IgnoresDisguise
Allows automatic targeting of disguised actors.

### Immobile
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>OccupiesSpace</td><td>True</td><td>Boolean</td><td></td></tr>
</table>

### ScaredyCat
Makes the unit automatically run around when taking damage.

Requires trait: [`Mobile`](#mobile).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>PanicLength</td><td>250</td><td>Integer</td><td>How long (in ticks) the actor should panic for. </td></tr>
<tr><td>PanicSpeedModifier</td><td>200</td><td>Integer</td><td>Panic movement speed as a percentage of the normal speed. </td></tr>
<tr><td>AttackPanicChance</td><td>20</td><td>Integer</td><td>Chance (out of 100) the unit has to enter panic mode when attacked. </td></tr>
<tr><td>PanicSequencePrefix</td><td>panic-</td><td>String</td><td></td></tr>
</table>

### TakeCover
Make the unit go prone when under attack, in an attempt to reduce damage.

Requires trait: [`BodyOrientation`](#bodyorientation).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ProneTime</td><td>100</td><td>Integer</td><td>How long (in ticks) the actor remains prone. </td></tr>
<tr><td>SpeedModifier</td><td>50</td><td>Integer</td><td>Prone movement speed as a percentage of the normal speed. </td></tr>
<tr><td>DamageTriggers</td><td><em>(required)</em></td><td>Set of String</td><td>Damage types that trigger prone state. Defined on the warheads. </td></tr>
<tr><td>DamageModifiers</td><td></td><td>Dictionary<String,Integer></td><td>Damage modifiers for each damage type (defined on the warheads) while the unit is prone. </td></tr>
<tr><td>ProneOffset</td><td>85,0,-171</td><td>3D World Vector</td><td></td></tr>
<tr><td>ProneSequencePrefix</td><td>prone-</td><td>String</td><td></td></tr>
<tr><td>Turret</td><td>primary</td><td>String</td><td></td></tr>
<tr><td>TurnSpeed</td><td>255</td><td>Integer</td><td>Speed at which the turret turns. </td></tr>
<tr><td>InitialFacing</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>RealignDelay</td><td>40</td><td>Integer</td><td>Number of ticks before turret is realigned. (-1 turns off realignment) </td></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td>Muzzle position relative to turret or body. (forward, right, up) triples </td></tr>
</table>

### TerrainModifiesDamage
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>TerrainModifier</td><td><em>(required)</em></td><td>Dictionary<String,Integer></td><td>Damage percentage for specific terrain types. 120 = 120%, 80 = 80%, etc. </td></tr>
<tr><td>ModifyHealing</td><td>False</td><td>Boolean</td><td>Modify healing damage? For example: A friendly medic. </td></tr>
</table>

### JamsMissiles
This actor deflects missiles.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Range</td><td>0c0</td><td>1D World Distance</td><td>Range of the deflection. </td></tr>
<tr><td>DeflectionStances</td><td>Enemy, Neutral, Ally</td><td>Stance</td><td>What diplomatic stances are affected. </td></tr>
<tr><td>Chance</td><td>100</td><td>Integer</td><td>Chance of deflecting missiles. </td></tr>
</table>

### KillsSelf
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>RemoveInstead</td><td>False</td><td>Boolean</td><td>Remove the actor from the world (and destroy it) instead of killing it. </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### Mobile
Unit is able to move.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>TerrainSpeeds</td><td><em>(required)</em></td><td>Dictionary<String,TerrainInfo></td><td>Set Water: 0 for ground units and lower the value on rough terrain. </td></tr>
<tr><td>Crushes</td><td></td><td>Set of String</td><td>e.g. crate, wall, infantry </td></tr>
<tr><td>WaitAverage</td><td>5</td><td>Integer</td><td></td></tr>
<tr><td>WaitSpread</td><td>2</td><td>Integer</td><td></td></tr>
<tr><td>InitialFacing</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>TurnSpeed</td><td>255</td><td>Integer</td><td>Speed at which the actor turns. </td></tr>
<tr><td>Speed</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>OnRails</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>SharesCell</td><td>False</td><td>Boolean</td><td>Allow multiple (infantry) units in one cell. </td></tr>
<tr><td>MoveIntoShroud</td><td>True</td><td>Boolean</td><td>Can the actor be ordered to move in to shroud? </td></tr>
<tr><td>Cursor</td><td>move</td><td>String</td><td></td></tr>
<tr><td>BlockedCursor</td><td>move-blocked</td><td>String</td><td></td></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
<tr><td>TilesetTerrainInfo</td><td></td><td>Cached<TileSet,Multiple TerrainInfo></td><td></td></tr>
<tr><td>TilesetMovementClass</td><td></td><td>Cached<TileSet,Integer></td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### AlwaysVisible
The actor is always considered visible for targeting and rendering purposes.

### DisabledOverlay
Use together with CanPowerDown/RequiresPower on buildings or Husk for vehicles.

### FrozenUnderFog
This actor will remain visible (but not updated visually) under fog, once discovered.

Requires trait: [`Building`](#building).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>AlwaysVisibleStances</td><td>Ally</td><td>Stance</td><td>Players with these stances can always see the actor. </td></tr>
</table>

### HiddenUnderFog
The actor stays invisible under fog of war.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>AlwaysVisibleStances</td><td>Ally</td><td>Stance</td><td>Players with these stances can always see the actor. </td></tr>
<tr><td>Type</td><td>Footprint</td><td>VisibilityType</td><td>Possible values are CenterPosition (reveal when the center is visible) and  Footprint (reveal when any footprint cell is visible). </td></tr>
</table>

### HiddenUnderShroud
The actor stays invisible under the shroud.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>AlwaysVisibleStances</td><td>Ally</td><td>Stance</td><td>Players with these stances can always see the actor. </td></tr>
<tr><td>Type</td><td>Footprint</td><td>VisibilityType</td><td>Possible values are CenterPosition (reveal when the center is visible) and  Footprint (reveal when any footprint cell is visible). </td></tr>
</table>

### WithColoredOverlay
Display a colored overlay when a timed upgrade is active.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Palette</td><td>invuln</td><td>String</td><td>Palette to use when rendering the overlay </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### DamageMultiplier
Damage taken by this actor is multiplied based on upgrade level.
Decrease to increase actor's apparent strength.
Use 0 to make actor invulnerable.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>UpgradeTypes</td><td></td><td>Multiple String</td><td>Accepted upgrade types. </td></tr>
<tr><td>BaseLevel</td><td>1</td><td>Integer</td><td>The lowest upgrade level using the scale. </td></tr>
<tr><td>Modifier</td><td><em>(required)</em></td><td>Multiple Integer</td><td>Percentages to apply with the first being applied at the base level. Repeat last entry to accept time extensions. If no upgrade types are specified, then the first/only modifier is always applied. </td></tr>
</table>

### FirepowerMultiplier
The firepower of this actor is multiplied based on upgrade level if specified.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>UpgradeTypes</td><td></td><td>Multiple String</td><td>Accepted upgrade types. </td></tr>
<tr><td>BaseLevel</td><td>1</td><td>Integer</td><td>The lowest upgrade level using the scale. </td></tr>
<tr><td>Modifier</td><td><em>(required)</em></td><td>Multiple Integer</td><td>Percentages to apply with the first being applied at the base level. Repeat last entry to accept time extensions. If no upgrade types are specified, then the first/only modifier is always applied. </td></tr>
</table>

### InaccuracyMultiplier
The inaccuracy of this actor is multiplied based on upgrade level if specified.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>UpgradeTypes</td><td></td><td>Multiple String</td><td>Accepted upgrade types. </td></tr>
<tr><td>BaseLevel</td><td>1</td><td>Integer</td><td>The lowest upgrade level using the scale. </td></tr>
<tr><td>Modifier</td><td><em>(required)</em></td><td>Multiple Integer</td><td>Percentages to apply with the first being applied at the base level. Repeat last entry to accept time extensions. If no upgrade types are specified, then the first/only modifier is always applied. </td></tr>
</table>

### PowerMultiplier
The power usage/output of this actor is multiplied based on upgrade level if specified.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>UpgradeTypes</td><td></td><td>Multiple String</td><td>Accepted upgrade types. </td></tr>
<tr><td>BaseLevel</td><td>1</td><td>Integer</td><td>The lowest upgrade level using the scale. </td></tr>
<tr><td>Modifier</td><td><em>(required)</em></td><td>Multiple Integer</td><td>Percentages to apply with the first being applied at the base level. Repeat last entry to accept time extensions. If no upgrade types are specified, then the first/only modifier is always applied. </td></tr>
</table>

### RangeMultiplier
Range of this actor is multiplied based on upgrade level.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>UpgradeTypes</td><td></td><td>Multiple String</td><td>Accepted upgrade types. </td></tr>
<tr><td>BaseLevel</td><td>1</td><td>Integer</td><td>The lowest upgrade level using the scale. </td></tr>
<tr><td>Modifier</td><td><em>(required)</em></td><td>Multiple Integer</td><td>Percentages to apply with the first being applied at the base level. Repeat last entry to accept time extensions. If no upgrade types are specified, then the first/only modifier is always applied. </td></tr>
</table>

### ReloadDelayMultiplier
The reloading time of this actor is multiplied based on upgrade level if specified.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>UpgradeTypes</td><td></td><td>Multiple String</td><td>Accepted upgrade types. </td></tr>
<tr><td>BaseLevel</td><td>1</td><td>Integer</td><td>The lowest upgrade level using the scale. </td></tr>
<tr><td>Modifier</td><td><em>(required)</em></td><td>Multiple Integer</td><td>Percentages to apply with the first being applied at the base level. Repeat last entry to accept time extensions. If no upgrade types are specified, then the first/only modifier is always applied. </td></tr>
</table>

### SpeedMultiplier
The speed of this actor is multiplied based on upgrade level if specified.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>UpgradeTypes</td><td></td><td>Multiple String</td><td>Accepted upgrade types. </td></tr>
<tr><td>BaseLevel</td><td>1</td><td>Integer</td><td>The lowest upgrade level using the scale. </td></tr>
<tr><td>Modifier</td><td><em>(required)</em></td><td>Multiple Integer</td><td>Percentages to apply with the first being applied at the base level. Repeat last entry to accept time extensions. If no upgrade types are specified, then the first/only modifier is always applied. </td></tr>
</table>

### MustBeDestroyed
Actors with this trait must be destroyed for a game to end.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>RequiredForShortGame</td><td>False</td><td>Boolean</td><td>In a short game only actors that have this value set to true need to be destroyed. </td></tr>
</table>

### CloakPaletteEffect

### FlashPaletteEffect
Used for bursted one-colored whole screen effects. Add this to the world actor.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ExcludePalettes</td><td>cursor, chrome, colorpicker, fog, shroud</td><td>Set of String</td><td></td></tr>
<tr><td>Length</td><td>20</td><td>Integer</td><td>Measured in ticks. </td></tr>
<tr><td>Color</td><td>FFFFFF</td><td>Color</td><td></td></tr>
<tr><td>Type</td><td></td><td>String</td><td>Set this when using multiple independent flash effects. </td></tr>
</table>

### GlobalLightingPaletteEffect
Used for day/night effects.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ExcludePalettes</td><td>cursor, chrome, colorpicker, fog, shroud, alpha</td><td>Set of String</td><td>Do not modify graphics that use any palette in this list. </td></tr>
<tr><td>ExcludePalettePrefixes</td><td></td><td>Set of String</td><td>Do not modify graphics that start with these letters. </td></tr>
<tr><td>Red</td><td>1</td><td>Real Number</td><td></td></tr>
<tr><td>Green</td><td>1</td><td>Real Number</td><td></td></tr>
<tr><td>Blue</td><td>1</td><td>Real Number</td><td></td></tr>
<tr><td>Ambient</td><td>1</td><td>Real Number</td><td></td></tr>
</table>

### MenuPaletteEffect
Fades the world from/to black at the start/end of the game, and can (optionally) desaturate the world
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>FadeLength</td><td>10</td><td>Integer</td><td>Time (in ticks) to fade between states </td></tr>
<tr><td>Effect</td><td>None</td><td>EffectType</td><td>Effect style to fade to during gameplay. Accepts values of None or Desaturated. </td></tr>
<tr><td>MenuEffect</td><td>None</td><td>EffectType</td><td>Effect style to fade to when opening the in-game menu. Accepts values of None, Black or Desaturated. </td></tr>
</table>

### RotationPaletteEffect
Palette effect used for sprinkle "animations".
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Palettes</td><td></td><td>Set of String</td><td>Defines to which palettes this effect should be applied to. If none specified, it applies to all palettes not explicitly excluded. </td></tr>
<tr><td>Tilesets</td><td></td><td>Set of String</td><td>Defines for which tileset IDs this effect should be loaded. If none specified, it applies to all tileset IDs not explicitly excluded. </td></tr>
<tr><td>ExcludePalettes</td><td></td><td>Set of String</td><td>Defines which palettes should be excluded from this effect. </td></tr>
<tr><td>ExcludeTilesets</td><td></td><td>Set of String</td><td>Don't apply the effect for these tileset IDs. </td></tr>
<tr><td>RotationBase</td><td>96</td><td>Integer</td><td>Palette index of first RotationRange color. </td></tr>
<tr><td>RotationRange</td><td>7</td><td>Integer</td><td>Range of colors to rotate. </td></tr>
<tr><td>RotationStep</td><td>0.25</td><td>Real Number</td><td>Step towards next color index per tick. </td></tr>
</table>

### ParaDrop
This unit can spawn and eject other actors while flying.

Requires trait: [`Cargo`](#cargo).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>DropRange</td><td>4c0</td><td>1D World Distance</td><td>Distance around the drop-point to unload troops. </td></tr>
<tr><td>ChuteSound</td><td>chute1.aud</td><td>String</td><td>Sound to play when dropping. </td></tr>
</table>

### Parachutable
Can be paradropped by a ParaDrop actor.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>KilledOnImpassableTerrain</td><td>True</td><td>Boolean</td><td>If we land on invalid terrain for my actor type should we be killed? </td></tr>
<tr><td>Image</td><td>explosion</td><td>String</td><td>Image where Ground/WaterCorpseSequence is looked up. </td></tr>
<tr><td>GroundImpactSound</td><td></td><td>String</td><td></td></tr>
<tr><td>GroundCorpseSequence</td><td>corpse</td><td>String</td><td></td></tr>
<tr><td>GroundCorpsePalette</td><td>effect</td><td>String</td><td></td></tr>
<tr><td>WaterImpactSound</td><td></td><td>String</td><td></td></tr>
<tr><td>WaterCorpseSequence</td><td></td><td>String</td><td></td></tr>
<tr><td>WaterCorpsePalette</td><td>effect</td><td>String</td><td></td></tr>
<tr><td>WaterTerrainTypes</td><td>Water</td><td>Set of String</td><td>Terrain types on which to display WaterCorpseSequence. </td></tr>
<tr><td>FallRate</td><td>13</td><td>Integer</td><td></td></tr>
<tr><td>ParachuteUpgrade</td><td>parachute</td><td>Multiple String</td><td>Upgrade to grant to this actor when parachuting. Normally used to render the parachute using the WithParachute trait. </td></tr>
</table>

### Passenger
This actor can enter Cargo actors.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>CargoType</td><td></td><td>String</td><td></td></tr>
<tr><td>PipType</td><td>Green</td><td>PipType</td><td></td></tr>
<tr><td>Weight</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>AlternateTransportsMode</td><td>Force</td><td>AlternateTransportsMode</td><td>Use to set when to use alternate transports (Never, Force, Default, Always). Force - use force move modifier (Alt) to enable. Default - use force move modifier (Alt) to disable. </td></tr>
<tr><td>MaxAlternateTransportAttempts</td><td>1</td><td>Integer</td><td>Number of retries using alternate transports. </td></tr>
<tr><td>AlternateTransportScanRange</td><td>5c512</td><td>1D World Distance</td><td>Range from self for looking for an alternate transport (default: 5.5 cells). </td></tr>
<tr><td>GrantUpgrades</td><td></td><td>Multiple String</td><td>Upgrade types to grant to transport. </td></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
</table>

### ActorGroupProxy
Part of the unfinished group-movement system. Attach this to the player actor.

### AllyRepair
Attach this to the player actor to allow building repair by team mates.

### BaseAttackNotifier
Plays an audio notification and shows a radar ping when a building is attacked.
Attach this to the player actor.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>NotifyInterval</td><td>30</td><td>Integer</td><td>Minimum duration (in seconds) between notification events. </td></tr>
<tr><td>RadarPingColor</td><td>FF0000</td><td>Color</td><td></td></tr>
<tr><td>RadarPingDuration</td><td>250</td><td>Integer</td><td>Length of time (in ticks) to display a location ping in the minimap. </td></tr>
<tr><td>Notification</td><td>BaseAttack</td><td>String</td><td>The audio notification type to play. </td></tr>
<tr><td>AllyNotification</td><td></td><td>String</td><td>The audio notification to play to allies when under attack. Won't play a notification to allies if this is null. </td></tr>
</table>

### ClassicProductionQueue
Attach this to the player actor (not a building!) to define a new shared build queue.
Will only work together with the Production: trait on the actor that actually does the production.
You will also want to add PrimaryBuildings: to let the user choose where new units should exit.

Requires traits: [`PlayerResources`](#playerresources), [`PowerManager`](#powermanager), [`TechTree`](#techtree).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>SpeedUp</td><td>False</td><td>Boolean</td><td>If you build more actors of the same type, the same queue will get its build time lowered for every actor produced there. </td></tr>
<tr><td>BuildTimeSpeedReduction</td><td>100, 85, 75, 65, 60, 55, 50</td><td>Multiple Integer</td><td>Every time another production building of the same queue is constructed, the build times of all actors in the queue decreased by a percentage of the original time. </td></tr>
<tr><td>Type</td><td><em>(required)</em></td><td>String</td><td>What kind of production will be added (e.g. Building, Infantry, Vehicle, ...) </td></tr>
<tr><td>Group</td><td></td><td>String</td><td>Group queues from separate buildings together into the same tab. </td></tr>
<tr><td>Factions</td><td></td><td>Set of String</td><td>Only enable this queue for certain factions. </td></tr>
<tr><td>Sticky</td><td>True</td><td>Boolean</td><td>Should the prerequisite remain enabled if the owner changes? </td></tr>
<tr><td>BuildDurationModifier</td><td>100</td><td>Integer</td><td>This percentage value is multiplied with actor cost to translate into build time (lower means faster). </td></tr>
<tr><td>LowPowerSlowdown</td><td>3</td><td>Integer</td><td>The build time is multiplied with this value on low power. </td></tr>
<tr><td>ReadyAudio</td><td>UnitReady</td><td>String</td><td>Notification played when production is complete. The filename of the audio is defined per faction in notifications.yaml. </td></tr>
<tr><td>BlockedAudio</td><td>NoBuild</td><td>String</td><td>Notification played when you can't train another unit when the build limit exceeded or the exit is jammed. The filename of the audio is defined per faction in notifications.yaml. </td></tr>
<tr><td>QueuedAudio</td><td>Training</td><td>String</td><td>Notification played when user clicks on the build palette icon. The filename of the audio is defined per faction in notifications.yaml. </td></tr>
<tr><td>OnHoldAudio</td><td>OnHold</td><td>String</td><td>Notification played when player right-clicks on the build palette icon. The filename of the audio is defined per faction in notifications.yaml. </td></tr>
<tr><td>CancelledAudio</td><td>Cancelled</td><td>String</td><td>Notification played when player right-clicks on a build palette icon that is already on hold. The filename of the audio is defined per faction in notifications.yaml. </td></tr>
</table>

### ConquestVictoryConditions
Requires trait: [`MissionObjectives`](#missionobjectives).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>NotificationDelay</td><td>1500</td><td>Integer</td><td>Delay for the end game notification in milliseconds. </td></tr>
<tr><td>Objective</td><td>Destroy all opposition!</td><td>String</td><td>Description of the objective. </td></tr>
</table>

### EnemyWatcher
Tracks neutral and enemy actors' visibility and notifies the player.
Attach this to the player actor.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ScanInterval</td><td>25</td><td>Integer</td><td>Interval in ticks between scanning for enemies. </td></tr>
<tr><td>NotificationInterval</td><td>750</td><td>Integer</td><td>Minimal ticks in-between notifications. </td></tr>
</table>

### GlobalUpgradeManager
Attach this to the player actor.

Requires trait: [`TechTree`](#techtree).

### HarvesterAttackNotifier
Plays an audio notification and shows a radar ping when a harvester is attacked.
Attach this to the player actor.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>NotifyInterval</td><td>30</td><td>Integer</td><td>Minimum duration (in seconds) between notification events. </td></tr>
<tr><td>RadarPingColor</td><td>FF0000</td><td>Color</td><td></td></tr>
<tr><td>RadarPingDuration</td><td>250</td><td>Integer</td><td>Length of time (in ticks) to display a location ping in the minimap. </td></tr>
<tr><td>Notification</td><td>HarvesterAttack</td><td>String</td><td>The audio notification type to play. </td></tr>
</table>

### MissionObjectives
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Cooperative</td><td>False</td><td>Boolean</td><td>Set this to true if multiple cooperative players have a distinct set of objectives that each of them has to complete to win the game. This is mainly useful for multiplayer coop missions. Do not use this for skirmish team games. </td></tr>
<tr><td>EarlyGameOver</td><td>False</td><td>Boolean</td><td>If set to true, this setting causes the game to end immediately once the first player (or team of cooperative players) fails or completes his objectives.  If set to false, players that fail their objectives will stick around and become observers. </td></tr>
<tr><td>GameOverDelay</td><td>1500</td><td>Integer</td><td>Delay between the game over condition being met, and the game actually ending, in milliseconds. </td></tr>
</table>

### ObjectivesPanel
Provides game mode progress information for players.
Goes on WorldActor - observers don't have a player it can live on.
Current options for PanelName are 'SKIRMISH_STATS' and 'MISSION_OBJECTIVES'.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>PanelName</td><td></td><td>String</td><td></td></tr>
<tr><td>ExitDelay</td><td>1400</td><td>Integer</td><td>in ms </td></tr>
</table>

### PlaceBeacon
A beacon that is constructed from a circle sprite that is animated once and a moving arrow sprite.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Duration</td><td>750</td><td>Integer</td><td></td></tr>
<tr><td>NotificationType</td><td>Sounds</td><td>String</td><td></td></tr>
<tr><td>Notification</td><td>Beacon</td><td>String</td><td></td></tr>
<tr><td>IsPlayerPalette</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>Palette</td><td>player</td><td>String</td><td></td></tr>
<tr><td>BeaconImage</td><td>beacon</td><td>String</td><td></td></tr>
<tr><td>ArrowSequence</td><td>arrow</td><td>String</td><td></td></tr>
<tr><td>CircleSequence</td><td>circles</td><td>String</td><td></td></tr>
</table>

### PlaceBuilding
Allows the player to execute build orders.
 Attach this to the player actor.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Palette</td><td>terrain</td><td>String</td><td>Palette to use for rendering the placement sprite. </td></tr>
<tr><td>NewOptionsNotificationDelay</td><td>10</td><td>Integer</td><td>Play NewOptionsNotification this many ticks after building placement. </td></tr>
<tr><td>NewOptionsNotification</td><td>NewOptions</td><td>String</td><td>Notification to play after building placement if new construction options are available. </td></tr>
</table>

### PlayerExperience
This trait can be used to track player experience based on units killed with the `GivesExperience` trait.
It can also be used as a point score system in scripted maps, for example.
Attach this to the player actor.

### PlayerStatistics
Attach this to the player actor to collect observer stats.

### UpdatesPlayerStatistics
Attach this to a unit to update observer stats.

### ProductionQueue
Attach this to an actor (usually a building) to let it produce units or construct buildings.
If one builds another actor of this type, he will get a separate queue to create two actors
at the same time. Will only work together with the Production: trait.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Type</td><td><em>(required)</em></td><td>String</td><td>What kind of production will be added (e.g. Building, Infantry, Vehicle, ...) </td></tr>
<tr><td>Group</td><td></td><td>String</td><td>Group queues from separate buildings together into the same tab. </td></tr>
<tr><td>Factions</td><td></td><td>Set of String</td><td>Only enable this queue for certain factions. </td></tr>
<tr><td>Sticky</td><td>True</td><td>Boolean</td><td>Should the prerequisite remain enabled if the owner changes? </td></tr>
<tr><td>BuildDurationModifier</td><td>100</td><td>Integer</td><td>This percentage value is multiplied with actor cost to translate into build time (lower means faster). </td></tr>
<tr><td>LowPowerSlowdown</td><td>3</td><td>Integer</td><td>The build time is multiplied with this value on low power. </td></tr>
<tr><td>ReadyAudio</td><td>UnitReady</td><td>String</td><td>Notification played when production is complete. The filename of the audio is defined per faction in notifications.yaml. </td></tr>
<tr><td>BlockedAudio</td><td>NoBuild</td><td>String</td><td>Notification played when you can't train another unit when the build limit exceeded or the exit is jammed. The filename of the audio is defined per faction in notifications.yaml. </td></tr>
<tr><td>QueuedAudio</td><td>Training</td><td>String</td><td>Notification played when user clicks on the build palette icon. The filename of the audio is defined per faction in notifications.yaml. </td></tr>
<tr><td>OnHoldAudio</td><td>OnHold</td><td>String</td><td>Notification played when player right-clicks on the build palette icon. The filename of the audio is defined per faction in notifications.yaml. </td></tr>
<tr><td>CancelledAudio</td><td>Cancelled</td><td>String</td><td>Notification played when player right-clicks on a build palette icon that is already on hold. The filename of the audio is defined per faction in notifications.yaml. </td></tr>
</table>

### ProvidesPrerequisite
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Prerequisite</td><td></td><td>String</td><td>The prerequisite type that this provides. If left empty it defaults to the actor's name. </td></tr>
<tr><td>RequiresPrerequisites</td><td></td><td>Multiple String</td><td>Only grant this prerequisite when you have these prerequisites. </td></tr>
<tr><td>Factions</td><td></td><td>Set of String</td><td>Only grant this prerequisite for certain factions. </td></tr>
<tr><td>ResetOnOwnerChange</td><td>False</td><td>Boolean</td><td>Should it recheck everything when it is captured? </td></tr>
</table>

### ProvidesTechPrerequisite
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Id</td><td></td><td>String</td><td>Internal id for this tech level. </td></tr>
<tr><td>Name</td><td></td><td>String</td><td>Name shown in the lobby options. </td></tr>
<tr><td>Prerequisites</td><td></td><td>Multiple String</td><td>Prerequisites to grant when this tech level is active. </td></tr>
</table>

### ResourceStorageWarning
Provides the player with an audible warning when their storage is nearing full.

Requires trait: [`PlayerResources`](#playerresources).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>AdviceInterval</td><td>20</td><td>Integer</td><td>Interval, in seconds, at which to check if more storage is needed. </td></tr>
<tr><td>Threshold</td><td>80</td><td>Integer</td><td>The percentage threshold above which a warning is played. </td></tr>
<tr><td>Notification</td><td>SilosNeeded</td><td>String</td><td>The speech to play for the warning. </td></tr>
</table>

### StrategicPoint
Used to mark a place that needs to be in possession for StrategicVictoryConditions.

### StrategicVictoryConditions
Allows King of the Hill (KotH) style gameplay.

Requires trait: [`MissionObjectives`](#missionobjectives).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>HoldDuration</td><td>7500</td><td>Integer</td><td>Amount of time (in game ticks) that the player has to hold all the strategic points. Defaults to 7500 ticks (5 minutes at default speed). </td></tr>
<tr><td>ResetOnHoldLost</td><td>True</td><td>Boolean</td><td>Should the timer reset when the player loses hold of a strategic point. </td></tr>
<tr><td>RatioRequired</td><td>50</td><td>Integer</td><td>Percentage of all strategic points the player has to hold to win. </td></tr>
<tr><td>NotificationDelay</td><td>1500</td><td>Integer</td><td>Delay for the end game notification in milliseconds. </td></tr>
<tr><td>Objective</td><td>Hold all the strategic positions!</td><td>String</td><td>Description of the objective </td></tr>
</table>

### TechTree
Manages build limits and pre-requisites.
 Attach this to the player actor.

### Plug
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Type</td><td><em>(required)</em></td><td>String</td><td>Plug type (matched against Upgrades in Pluggable) </td></tr>
</table>

### Pluggable
Requires trait: [`UpgradeManager`](#upgrademanager).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Offset</td><td>0,0</td><td>2D Cell Vector</td><td>Footprint cell offset where a plug can be placed. </td></tr>
<tr><td>Upgrades</td><td><em>(required)</em></td><td>Dictionary<String,Multiple String></td><td>Upgrades to grant for each accepted plug type. </td></tr>
</table>

### AffectedByPowerOutage
Disables the actor when a power outage is triggered (see `InfiltrateForPowerOutage` for more information).

### CanPowerDown
The player can disable the power individually on this actor.

Requires trait: [`Power`](#power).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>CancelWhenDisabled</td><td>False</td><td>Boolean</td><td>Restore power when this trait is disabled. </td></tr>
<tr><td>IndicatorImage</td><td>poweroff</td><td>String</td><td></td></tr>
<tr><td>IndicatorSequence</td><td>offline</td><td>String</td><td></td></tr>
<tr><td>IndicatorPalette</td><td>chrome</td><td>String</td><td></td></tr>
<tr><td>PowerupSound</td><td></td><td>String</td><td></td></tr>
<tr><td>PowerdownSound</td><td></td><td>String</td><td></td></tr>
<tr><td>PowerupSpeech</td><td></td><td>String</td><td></td></tr>
<tr><td>PowerdownSpeech</td><td></td><td>String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### PowerManager
Attach this to the player actor.

Requires trait: [`DeveloperMode`](#developermode).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>AdviceInterval</td><td>250</td><td>Integer</td><td></td></tr>
<tr><td>SpeechNotification</td><td>LowPower</td><td>String</td><td></td></tr>
</table>

### Power
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Amount</td><td>0</td><td>Integer</td><td>If negative, it will drain power. If positive, it will provide power. </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### RequiresPower
Needs power to operate.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### ScalePowerWithHealth
Scale power amount with the current health.

Requires traits: [`Health`](#health), [`Power`](#power).

### PowerTooltip
Shown power info on the build palette widget.

### ProducibleWithLevel
Actors possessing this trait should define the GainsExperience trait. When the prerequisites are fulfilled, 
this trait grants a level-up to newly spawned actors. If additionally the actor's owning player defines the ProductionIconOverlay 
trait, the production queue icon renders with an overlay defined in that trait.

Requires trait: [`GainsExperience`](#gainsexperience).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Prerequisites</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>InitialLevels</td><td>1</td><td>Integer</td><td>Number of levels to give to the actor on creation. </td></tr>
<tr><td>SuppressLevelupAnimation</td><td>True</td><td>Boolean</td><td>Should the level-up animation be suppressed when actor is created? </td></tr>
</table>

### Production
This unit has access to build queues.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Produces</td><td><em>(required)</em></td><td>Multiple String</td><td>e.g. Infantry, Vehicles, Aircraft, Buildings </td></tr>
</table>

### ProductionFromMapEdge
Produce a unit on the closest map edge cell and move into the world.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Produces</td><td><em>(required)</em></td><td>Multiple String</td><td>e.g. Infantry, Vehicles, Aircraft, Buildings </td></tr>
</table>

### ProductionParadrop
Deliver the unit in production via paradrop.

Requires trait: [`Exit`](#exit).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ActorType</td><td>badr</td><td>String</td><td>Cargo aircraft used. Must have Aircraft trait. </td></tr>
<tr><td>ChuteSound</td><td>chute1.aud</td><td>String</td><td>Sound to play when dropping the unit. </td></tr>
<tr><td>ReadyAudio</td><td></td><td>String</td><td>Notification to play when dropping the unit. </td></tr>
<tr><td>Produces</td><td><em>(required)</em></td><td>Multiple String</td><td>e.g. Infantry, Vehicles, Aircraft, Buildings </td></tr>
</table>

### ProductionQueueFromSelection
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ProductionTabsWidget</td><td></td><td>String</td><td></td></tr>
<tr><td>ProductionPaletteWidget</td><td></td><td>String</td><td></td></tr>
</table>

### ProximityCaptor
Actor can capture ProximityCapturable actors.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Types</td><td><em>(required)</em></td><td>Set of String</td><td></td></tr>
</table>

### ProximityCapturable
Actor can be captured by units in a specified proximity.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Range</td><td>5c0</td><td>1D World Distance</td><td>Maximum range at which a ProximityCaptor actor can initiate the capture. </td></tr>
<tr><td>CaptorTypes</td><td>Vehicle, Tank, Infantry</td><td>Set of String</td><td>Allowed ProximityCaptor actors to capture this actor. </td></tr>
<tr><td>MustBeClear</td><td>False</td><td>Boolean</td><td>If set, the capturing process stops immediately after another player comes into Range. </td></tr>
<tr><td>Sticky</td><td>False</td><td>Boolean</td><td>If set, the ownership will not revert back when the captor leaves the area. </td></tr>
<tr><td>Permanent</td><td>False</td><td>Boolean</td><td>If set, the actor can only be captured via this logic once. This option implies the `Sticky` behaviour as well. </td></tr>
</table>

### QuantizeFacingsFromSequence
Derive facings from sprite body sequence.

Requires trait: [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>idle</td><td>String</td><td>Defines sequence to derive facings from. </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### RejectsOrders
Can be used to make a unit partly uncontrollable by the player.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Except</td><td></td><td>Set of String</td><td>Possible values include Attack, AttackMove, Guard, Move. </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### CustomTerrainDebugOverlay
Displays custom terrain types.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Font</td><td>TinyBold</td><td>String</td><td></td></tr>
</table>

### DrawLineToTarget
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Delay</td><td>60</td><td>Integer</td><td></td></tr>
</table>

### Repairable
This actor can be sent to a structure for repairs.

Requires trait: [`Health`](#health).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>RepairBuildings</td><td>fix</td><td>Set of String</td><td></td></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
</table>

### RepairableNear
Requires trait: [`Health`](#health).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Buildings</td><td>spen, syrd</td><td>Set of String</td><td></td></tr>
<tr><td>CloseEnough</td><td>4c0</td><td>1D World Distance</td><td></td></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
</table>

### RepairsBridges
Can enter a BridgeHut to trigger a repair.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
<tr><td>EnterBehaviour</td><td>Dispose</td><td>EnterBehaviour</td><td>Behaviour when entering the structure. Possible values are Exit, Suicide, Dispose. </td></tr>
<tr><td>TargetCursor</td><td>goldwrench</td><td>String</td><td>Cursor to use when targeting a BridgeHut of an unrepaired bridge. </td></tr>
<tr><td>TargetBlockedCursor</td><td>goldwrench-blocked</td><td>String</td><td>Cursor to use when repairing is denied. </td></tr>
<tr><td>RepairNotification</td><td></td><td>String</td><td>Speech notification to play when a bridge is repaired. </td></tr>
</table>

### RevealsShroud
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Range</td><td>0c0</td><td>1D World Distance</td><td></td></tr>
<tr><td>Type</td><td>Footprint</td><td>VisibilityType</td><td>Possible values are CenterPosition (measure range from the center) and  Footprint (measure range from the footprint) </td></tr>
</table>

### ScriptTags
Allows this actor to be 'tagged' with arbitrary strings. Tags must be unique or they will be rejected.

### SeedsResource
Lets the actor spread resources around it in a circle.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Interval</td><td>75</td><td>Integer</td><td></td></tr>
<tr><td>ResourceType</td><td>Ore</td><td>String</td><td></td></tr>
<tr><td>MaxRange</td><td>100</td><td>Integer</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### SelfHealing
Attach this to actors which should be able to regenerate their health points.

Requires trait: [`Health`](#health).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Step</td><td>5</td><td>Integer</td><td>Absolute amount of health points added in each step. </td></tr>
<tr><td>PercentageStep</td><td>0</td><td>Integer</td><td>Relative percentages of health added in each step. When both values are defined, their summary will be applied. </td></tr>
<tr><td>Delay</td><td>5</td><td>Integer</td><td></td></tr>
<tr><td>HealIfBelow</td><td>50</td><td>Integer</td><td>Heal if current health is below this percentage of full health. </td></tr>
<tr><td>DamageCooldown</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>DamageTypes</td><td></td><td>Set of String</td><td>Apply the selfhealing using these damagetypes. </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### Sellable
Actor can be sold
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>RefundPercent</td><td>50</td><td>Integer</td><td></td></tr>
<tr><td>SellSounds</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### ShakeOnDeath
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Intensity</td><td>10</td><td>Integer</td><td></td></tr>
</table>

### SmokeTrailWhenDamaged
Requires trait: [`BodyOrientation`](#bodyorientation).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td>Position relative to body </td></tr>
<tr><td>Interval</td><td>3</td><td>Integer</td><td></td></tr>
<tr><td>Sprite</td><td>smokey</td><td>String</td><td></td></tr>
<tr><td>Sequence</td><td>idle</td><td>String</td><td></td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td></td></tr>
<tr><td>MinDamage</td><td>Heavy</td><td>DamageState</td><td></td></tr>
</table>

### SpawnActorOnDeath
Spawn another actor immediately upon death.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Actor</td><td><em>(required)</em></td><td>String</td><td>Actor to spawn on death. </td></tr>
<tr><td>Probability</td><td>100</td><td>Integer</td><td>Probability the actor spawns. </td></tr>
<tr><td>OwnerType</td><td>Victim</td><td>OwnerType</td><td>Owner of the spawned actor. Allowed keywords:'Victim', 'Killer' and 'InternalName'. </td></tr>
<tr><td>InternalOwner</td><td></td><td>String</td><td>Map player to use when 'InternalName' is defined on 'OwnerType'. </td></tr>
<tr><td>DeathType</td><td></td><td>String</td><td>DeathType that triggers the actor spawn. Leave empty to spawn an actor ignoring the DeathTypes. </td></tr>
<tr><td>SkipMakeAnimations</td><td>True</td><td>Boolean</td><td>Skips the spawned actor's make animations if true. </td></tr>
<tr><td>RequiresLobbyCreeps</td><td>False</td><td>Boolean</td><td>Should an actor only be spawned when the 'Creeps' setting is true? </td></tr>
</table>

### StoresResources
Used for silos.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>PipCount</td><td><em>(required)</em></td><td>Integer</td><td>Number of little squares used to display how filled unit is. </td></tr>
<tr><td>PipColor</td><td>Yellow</td><td>PipType</td><td></td></tr>
<tr><td>Capacity</td><td><em>(required)</em></td><td>Integer</td><td></td></tr>
</table>

### SupplyTruck
Donate money to actors with the `AcceptSupplies` trait.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Payload</td><td>500</td><td>Integer</td><td>The amount of cash the owner receives. </td></tr>
<tr><td>PlayerExperience</td><td>0</td><td>Integer</td><td>The amount of experience the donating player receives. </td></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
</table>

### AirstrikePower
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>UnitType</td><td>badr.bomber</td><td>String</td><td></td></tr>
<tr><td>SquadSize</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>SquadOffset</td><td>-1536,1536,0</td><td>3D World Vector</td><td></td></tr>
<tr><td>QuantizedFacings</td><td>32</td><td>Integer</td><td></td></tr>
<tr><td>Cordon</td><td>5c0</td><td>1D World Distance</td><td></td></tr>
<tr><td>CameraActor</td><td></td><td>String</td><td>Actor to spawn when the aircraft start attacking </td></tr>
<tr><td>CameraRemoveDelay</td><td>25</td><td>Integer</td><td>Amount of time to keep the camera alive after the aircraft have finished attacking </td></tr>
<tr><td>BeaconDistanceOffset</td><td>6c0</td><td>1D World Distance</td><td>Weapon range offset to apply during the beacon clock calculation </td></tr>
<tr><td>ChargeTime</td><td>0</td><td>Integer</td><td>Measured in seconds. </td></tr>
<tr><td>Icon</td><td></td><td>String</td><td></td></tr>
<tr><td>Description</td><td></td><td>String</td><td></td></tr>
<tr><td>LongDesc</td><td></td><td>String</td><td></td></tr>
<tr><td>AllowMultiple</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>OneShot</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>Cursor</td><td>ability</td><td>String</td><td>Cursor to display for using this support power. </td></tr>
<tr><td>StartFullyCharged</td><td>False</td><td>Boolean</td><td>If set to true, the support power will be fully charged when it becomes available. Normal rules apply for subsequent charges. </td></tr>
<tr><td>Prerequisites</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>BeginChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>BeginChargeSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSound</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSound</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSound</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSound</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>DisplayTimerStances</td><td>None</td><td>Stance</td><td>Defines to which players the timer is shown. </td></tr>
<tr><td>IconPalette</td><td>chrome</td><td>String</td><td>Palette used for the icon. </td></tr>
<tr><td>DisplayBeacon</td><td>False</td><td>Boolean</td><td>Beacons are only supported on the Airstrike, Paratroopers, and Nuke powers </td></tr>
<tr><td>BeaconPaletteIsPlayerPalette</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>BeaconPalette</td><td>player</td><td>String</td><td></td></tr>
<tr><td>BeaconImage</td><td>beacon</td><td>String</td><td></td></tr>
<tr><td>BeaconPoster</td><td></td><td>String</td><td></td></tr>
<tr><td>BeaconPosterPalette</td><td>chrome</td><td>String</td><td></td></tr>
<tr><td>ClockSequence</td><td>clock</td><td>String</td><td></td></tr>
<tr><td>ArrowSequence</td><td>arrow</td><td>String</td><td></td></tr>
<tr><td>CircleSequence</td><td>circles</td><td>String</td><td></td></tr>
<tr><td>DisplayRadarPing</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>RadarPingDuration</td><td>125</td><td>Integer</td><td>Measured in ticks. </td></tr>
<tr><td>OrderName</td><td>AirstrikePowerInfoOrder</td><td>String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### GrantUpgradePower
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Upgrades</td><td><em>(required)</em></td><td>Multiple String</td><td>The upgrades to apply. </td></tr>
<tr><td>Duration</td><td>0</td><td>Integer</td><td>Duration of the upgrade (in ticks). Set to 0 for a permanent upgrade. </td></tr>
<tr><td>Range</td><td>1</td><td>Integer</td><td>Cells - affects whole cells only </td></tr>
<tr><td>GrantUpgradeSound</td><td>ironcur9.aud</td><td>String</td><td></td></tr>
<tr><td>GrantUpgradeSequence</td><td>active</td><td>String</td><td>Sequence to play for granting actor when activated. This requires the actor to have the WithSpriteBody trait or one of its derivatives. </td></tr>
<tr><td>ChargeTime</td><td>0</td><td>Integer</td><td>Measured in seconds. </td></tr>
<tr><td>Icon</td><td></td><td>String</td><td></td></tr>
<tr><td>Description</td><td></td><td>String</td><td></td></tr>
<tr><td>LongDesc</td><td></td><td>String</td><td></td></tr>
<tr><td>AllowMultiple</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>OneShot</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>Cursor</td><td>ability</td><td>String</td><td>Cursor to display for using this support power. </td></tr>
<tr><td>StartFullyCharged</td><td>False</td><td>Boolean</td><td>If set to true, the support power will be fully charged when it becomes available. Normal rules apply for subsequent charges. </td></tr>
<tr><td>Prerequisites</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>BeginChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>BeginChargeSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSound</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSound</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSound</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSound</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>DisplayTimerStances</td><td>None</td><td>Stance</td><td>Defines to which players the timer is shown. </td></tr>
<tr><td>IconPalette</td><td>chrome</td><td>String</td><td>Palette used for the icon. </td></tr>
<tr><td>DisplayBeacon</td><td>False</td><td>Boolean</td><td>Beacons are only supported on the Airstrike, Paratroopers, and Nuke powers </td></tr>
<tr><td>BeaconPaletteIsPlayerPalette</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>BeaconPalette</td><td>player</td><td>String</td><td></td></tr>
<tr><td>BeaconImage</td><td>beacon</td><td>String</td><td></td></tr>
<tr><td>BeaconPoster</td><td></td><td>String</td><td></td></tr>
<tr><td>BeaconPosterPalette</td><td>chrome</td><td>String</td><td></td></tr>
<tr><td>ClockSequence</td><td>clock</td><td>String</td><td></td></tr>
<tr><td>ArrowSequence</td><td>arrow</td><td>String</td><td></td></tr>
<tr><td>CircleSequence</td><td>circles</td><td>String</td><td></td></tr>
<tr><td>DisplayRadarPing</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>RadarPingDuration</td><td>125</td><td>Integer</td><td>Measured in ticks. </td></tr>
<tr><td>OrderName</td><td>GrantUpgradePowerInfoOrder</td><td>String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### NukePower
Requires trait: [`BodyOrientation`](#bodyorientation).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>MissileWeapon</td><td><em>(required)</em></td><td>String</td><td>Weapon to use for the impact. Also image to use for the missile. </td></tr>
<tr><td>MissileUp</td><td>up</td><td>String</td><td>Sprite sequence for the ascending missile. </td></tr>
<tr><td>MissileDown</td><td>down</td><td>String</td><td>Sprite sequence for the descending missile. </td></tr>
<tr><td>SpawnOffset</td><td>0,0,0</td><td>3D World Vector</td><td>Offset from the actor the missile spawns on. </td></tr>
<tr><td>MissilePalette</td><td>effect</td><td>String</td><td>Palette to use for the missile weapon image. </td></tr>
<tr><td>IsPlayerPalette</td><td>False</td><td>Boolean</td><td>Custom palette is a player palette BaseName </td></tr>
<tr><td>FlightDelay</td><td>400</td><td>Integer</td><td>Travel time - split equally between ascent and descent </td></tr>
<tr><td>FlightVelocity</td><td>0c512</td><td>1D World Distance</td><td>Visual ascent velocity in WDist / tick </td></tr>
<tr><td>SkipAscent</td><td>False</td><td>Boolean</td><td>Descend immediately on the target, with half the FlightDelay </td></tr>
<tr><td>BeaconRemoveAdvance</td><td>25</td><td>Integer</td><td>Amount of time before detonation to remove the beacon </td></tr>
<tr><td>CameraActor</td><td></td><td>String</td><td>Actor to spawn before detonation </td></tr>
<tr><td>CameraSpawnAdvance</td><td>25</td><td>Integer</td><td>Amount of time before detonation to spawn the camera </td></tr>
<tr><td>CameraRemoveDelay</td><td>25</td><td>Integer</td><td>Amount of time after detonation to remove the camera </td></tr>
<tr><td>FlashType</td><td></td><td>String</td><td>Corresponds to `Type` from `FlashPaletteEffect` on the world actor. </td></tr>
<tr><td>ActivationSequence</td><td>active</td><td>String</td><td>Sequence the launching actor should play when activating this power. </td></tr>
<tr><td>ChargeTime</td><td>0</td><td>Integer</td><td>Measured in seconds. </td></tr>
<tr><td>Icon</td><td></td><td>String</td><td></td></tr>
<tr><td>Description</td><td></td><td>String</td><td></td></tr>
<tr><td>LongDesc</td><td></td><td>String</td><td></td></tr>
<tr><td>AllowMultiple</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>OneShot</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>Cursor</td><td>ability</td><td>String</td><td>Cursor to display for using this support power. </td></tr>
<tr><td>StartFullyCharged</td><td>False</td><td>Boolean</td><td>If set to true, the support power will be fully charged when it becomes available. Normal rules apply for subsequent charges. </td></tr>
<tr><td>Prerequisites</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>BeginChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>BeginChargeSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSound</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSound</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSound</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSound</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>DisplayTimerStances</td><td>None</td><td>Stance</td><td>Defines to which players the timer is shown. </td></tr>
<tr><td>IconPalette</td><td>chrome</td><td>String</td><td>Palette used for the icon. </td></tr>
<tr><td>DisplayBeacon</td><td>False</td><td>Boolean</td><td>Beacons are only supported on the Airstrike, Paratroopers, and Nuke powers </td></tr>
<tr><td>BeaconPaletteIsPlayerPalette</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>BeaconPalette</td><td>player</td><td>String</td><td></td></tr>
<tr><td>BeaconImage</td><td>beacon</td><td>String</td><td></td></tr>
<tr><td>BeaconPoster</td><td></td><td>String</td><td></td></tr>
<tr><td>BeaconPosterPalette</td><td>chrome</td><td>String</td><td></td></tr>
<tr><td>ClockSequence</td><td>clock</td><td>String</td><td></td></tr>
<tr><td>ArrowSequence</td><td>arrow</td><td>String</td><td></td></tr>
<tr><td>CircleSequence</td><td>circles</td><td>String</td><td></td></tr>
<tr><td>DisplayRadarPing</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>RadarPingDuration</td><td>125</td><td>Integer</td><td>Measured in ticks. </td></tr>
<tr><td>OrderName</td><td>NukePowerInfoOrder</td><td>String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### ProduceActorPower
Produces an actor without using the standard production queue.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Actors</td><td><em>(required)</em></td><td>Multiple String</td><td>Actors to produce. </td></tr>
<tr><td>Type</td><td><em>(required)</em></td><td>String</td><td>Production queue type to use </td></tr>
<tr><td>ReadyAudio</td><td></td><td>String</td><td>Notification played when production is activated. The filename of the audio is defined per faction in notifications.yaml. </td></tr>
<tr><td>BlockedAudio</td><td></td><td>String</td><td>Notification played when the exit is jammed. The filename of the audio is defined per faction in notifications.yaml. </td></tr>
<tr><td>ChargeTime</td><td>0</td><td>Integer</td><td>Measured in seconds. </td></tr>
<tr><td>Icon</td><td></td><td>String</td><td></td></tr>
<tr><td>Description</td><td></td><td>String</td><td></td></tr>
<tr><td>LongDesc</td><td></td><td>String</td><td></td></tr>
<tr><td>AllowMultiple</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>OneShot</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>Cursor</td><td>ability</td><td>String</td><td>Cursor to display for using this support power. </td></tr>
<tr><td>StartFullyCharged</td><td>False</td><td>Boolean</td><td>If set to true, the support power will be fully charged when it becomes available. Normal rules apply for subsequent charges. </td></tr>
<tr><td>Prerequisites</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>BeginChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>BeginChargeSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSound</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSound</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSound</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSound</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>DisplayTimerStances</td><td>None</td><td>Stance</td><td>Defines to which players the timer is shown. </td></tr>
<tr><td>IconPalette</td><td>chrome</td><td>String</td><td>Palette used for the icon. </td></tr>
<tr><td>DisplayBeacon</td><td>False</td><td>Boolean</td><td>Beacons are only supported on the Airstrike, Paratroopers, and Nuke powers </td></tr>
<tr><td>BeaconPaletteIsPlayerPalette</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>BeaconPalette</td><td>player</td><td>String</td><td></td></tr>
<tr><td>BeaconImage</td><td>beacon</td><td>String</td><td></td></tr>
<tr><td>BeaconPoster</td><td></td><td>String</td><td></td></tr>
<tr><td>BeaconPosterPalette</td><td>chrome</td><td>String</td><td></td></tr>
<tr><td>ClockSequence</td><td>clock</td><td>String</td><td></td></tr>
<tr><td>ArrowSequence</td><td>arrow</td><td>String</td><td></td></tr>
<tr><td>CircleSequence</td><td>circles</td><td>String</td><td></td></tr>
<tr><td>DisplayRadarPing</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>RadarPingDuration</td><td>125</td><td>Integer</td><td>Measured in ticks. </td></tr>
<tr><td>OrderName</td><td>ProduceActorPowerInfoOrder</td><td>String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### SpawnActorPower
Spawns an actor that stays for a limited amount of time.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Actor</td><td><em>(required)</em></td><td>String</td><td>Actor to spawn. </td></tr>
<tr><td>LifeTime</td><td>250</td><td>Integer</td><td>Amount of time to keep the actor alive in ticks. Value < 0 means this actor will not remove itself. </td></tr>
<tr><td>DeploySound</td><td></td><td>String</td><td></td></tr>
<tr><td>EffectImage</td><td></td><td>String</td><td></td></tr>
<tr><td>EffectSequence</td><td>idle</td><td>String</td><td></td></tr>
<tr><td>EffectPalette</td><td></td><td>String</td><td></td></tr>
<tr><td>ChargeTime</td><td>0</td><td>Integer</td><td>Measured in seconds. </td></tr>
<tr><td>Icon</td><td></td><td>String</td><td></td></tr>
<tr><td>Description</td><td></td><td>String</td><td></td></tr>
<tr><td>LongDesc</td><td></td><td>String</td><td></td></tr>
<tr><td>AllowMultiple</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>OneShot</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>Cursor</td><td>ability</td><td>String</td><td>Cursor to display for using this support power. </td></tr>
<tr><td>StartFullyCharged</td><td>False</td><td>Boolean</td><td>If set to true, the support power will be fully charged when it becomes available. Normal rules apply for subsequent charges. </td></tr>
<tr><td>Prerequisites</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>BeginChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>BeginChargeSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSound</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSound</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSound</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSound</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>DisplayTimerStances</td><td>None</td><td>Stance</td><td>Defines to which players the timer is shown. </td></tr>
<tr><td>IconPalette</td><td>chrome</td><td>String</td><td>Palette used for the icon. </td></tr>
<tr><td>DisplayBeacon</td><td>False</td><td>Boolean</td><td>Beacons are only supported on the Airstrike, Paratroopers, and Nuke powers </td></tr>
<tr><td>BeaconPaletteIsPlayerPalette</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>BeaconPalette</td><td>player</td><td>String</td><td></td></tr>
<tr><td>BeaconImage</td><td>beacon</td><td>String</td><td></td></tr>
<tr><td>BeaconPoster</td><td></td><td>String</td><td></td></tr>
<tr><td>BeaconPosterPalette</td><td>chrome</td><td>String</td><td></td></tr>
<tr><td>ClockSequence</td><td>clock</td><td>String</td><td></td></tr>
<tr><td>ArrowSequence</td><td>arrow</td><td>String</td><td></td></tr>
<tr><td>CircleSequence</td><td>circles</td><td>String</td><td></td></tr>
<tr><td>DisplayRadarPing</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>RadarPingDuration</td><td>125</td><td>Integer</td><td>Measured in ticks. </td></tr>
<tr><td>OrderName</td><td>SpawnActorPowerInfoOrder</td><td>String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### SupportPowerManager
Attach this to the player actor.

Requires traits: [`DeveloperMode`](#developermode), [`TechTree`](#techtree).

### Targetable
Actor can be targeted.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>TargetTypes</td><td></td><td>Set of String</td><td>Target type. Used for filtering (in)valid targets. </td></tr>
<tr><td>RequiresForceFire</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### ThrowsParticle
Requires traits: [`BodyOrientation`](#bodyorientation), [`WithSpriteBody`](#withspritebody).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Anim</td><td><em>(required)</em></td><td>String</td><td></td></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td>Initial position relative to body </td></tr>
<tr><td>MinThrowRange</td><td>0c256</td><td>1D World Distance</td><td>Minimum distance to throw the particle </td></tr>
<tr><td>MaxThrowRange</td><td>0c768</td><td>1D World Distance</td><td>Maximum distance to throw the particle </td></tr>
<tr><td>MinThrowAngle</td><td>85</td><td>1D World Angle</td><td>Minimum angle to throw the particle </td></tr>
<tr><td>MaxThrowAngle</td><td>170</td><td>1D World Angle</td><td>Maximum angle to throw the particle </td></tr>
<tr><td>Velocity</td><td>75</td><td>Integer</td><td>Speed to throw the particle (horizontal WPos/tick) </td></tr>
<tr><td>TurnSpeed</td><td>15</td><td>Integer</td><td>Speed at which the particle turns. </td></tr>
</table>

### ThrowsShrapnel
Throws particles when the actor is destroyed that do damage on impact.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Weapons</td><td><em>(required)</em></td><td>Multiple String</td><td>The weapons used for shrapnel. </td></tr>
<tr><td>Pieces</td><td>3, 10</td><td>Multiple Integer</td><td>The amount of pieces of shrapnel to expel. Two values indicate a range. </td></tr>
<tr><td>Range</td><td>2c0, 5c0</td><td>Multiple 1D World Distance</td><td>The minimum and maximum distances the shrapnel may travel. </td></tr>
</table>

### EditorOnlyTooltip
Shown in map editor.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Description</td><td></td><td>String</td><td></td></tr>
<tr><td>Name</td><td></td><td>String</td><td></td></tr>
</table>

### Tooltip
Shown in the build palette widget.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>GenericName</td><td></td><td>String</td><td>An optional generic name (i.e. "Soldier" or "Structure")to be shown to chosen players. </td></tr>
<tr><td>GenericStancePrefix</td><td>True</td><td>Boolean</td><td>Prefix generic tooltip name with 'Enemy' or 'Allied'. </td></tr>
<tr><td>GenericVisibility</td><td>None</td><td>Stance</td><td>Player stances that the generic name should be shown to. </td></tr>
<tr><td>ShowOwnerRow</td><td>True</td><td>Boolean</td><td>Show the actor's owner and their faction flag </td></tr>
<tr><td>Icon</td><td>icon</td><td>String</td><td>Sequence of the actor that contains the cameo. </td></tr>
<tr><td>Description</td><td></td><td>String</td><td></td></tr>
<tr><td>Name</td><td></td><td>String</td><td></td></tr>
</table>

### TransformOnCapture
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>IntoActor</td><td></td><td>String</td><td></td></tr>
<tr><td>ForceHealthPercentage</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>SkipMakeAnims</td><td>True</td><td>Boolean</td><td></td></tr>
</table>

### Transforms
Actor becomes a specified actor type when this trait is triggered.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>IntoActor</td><td><em>(required)</em></td><td>String</td><td>Actor to transform into. </td></tr>
<tr><td>Offset</td><td>0,0</td><td>2D Cell Vector</td><td>Offset to spawn the transformed actor relative to the current cell. </td></tr>
<tr><td>Facing</td><td>96</td><td>Integer</td><td>Facing that the actor must face before transforming. </td></tr>
<tr><td>TransformSounds</td><td></td><td>Multiple String</td><td>Sounds to play when transforming. </td></tr>
<tr><td>NoTransformSounds</td><td></td><td>Multiple String</td><td>Sounds to play when the transformation is blocked. </td></tr>
<tr><td>TransformNotification</td><td></td><td>String</td><td>Notification to play when transforming. </td></tr>
<tr><td>NoTransformNotification</td><td></td><td>String</td><td>Notification to play when the transformation is blocked. </td></tr>
<tr><td>DeployCursor</td><td>deploy</td><td>String</td><td>Cursor to display when able to (un)deploy the actor. </td></tr>
<tr><td>DeployBlockedCursor</td><td>deploy-blocked</td><td>String</td><td>Cursor to display when unable to (un)deploy the actor. </td></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
</table>

### Turreted
Requires trait: [`BodyOrientation`](#bodyorientation).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Turret</td><td>primary</td><td>String</td><td></td></tr>
<tr><td>TurnSpeed</td><td>255</td><td>Integer</td><td>Speed at which the turret turns. </td></tr>
<tr><td>InitialFacing</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>RealignDelay</td><td>40</td><td>Integer</td><td>Number of ticks before turret is realigned. (-1 turns off realignment) </td></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td>Muzzle position relative to turret or body. (forward, right, up) triples </td></tr>
</table>

### DeployToUpgrade
Requires trait: [`UpgradeManager`](#upgrademanager).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>UndeployedUpgrades</td><td></td><td>Multiple String</td><td>The upgrades to grant while the actor is undeployed. </td></tr>
<tr><td>DeployedUpgrades</td><td><em>(required)</em></td><td>Multiple String</td><td>The upgrades to grant after deploying and revoke before undeploying. </td></tr>
<tr><td>AllowedTerrainTypes</td><td></td><td>Set of String</td><td>The terrain types that this actor can deploy on to receive these upgrades. Leave empty to allow any. </td></tr>
<tr><td>CanDeployOnRamps</td><td>False</td><td>Boolean</td><td>Can this actor deploy on slopes? </td></tr>
<tr><td>DeployCursor</td><td>deploy</td><td>String</td><td>Cursor to display when able to (un)deploy the actor. </td></tr>
<tr><td>DeployBlockedCursor</td><td>deploy-blocked</td><td>String</td><td>Cursor to display when unable to (un)deploy the actor. </td></tr>
<tr><td>DeployAnimation</td><td></td><td>String</td><td>Animation to play for deploying/undeploying. </td></tr>
<tr><td>Facing</td><td>-1</td><td>Integer</td><td>Facing that the actor must face before deploying. Set to -1 to deploy regardless of facing. </td></tr>
<tr><td>DeploySound</td><td></td><td>String</td><td>Sound to play when deploying. </td></tr>
<tr><td>UndeploySound</td><td></td><td>String</td><td>Sound to play when undeploying. </td></tr>
<tr><td>CanUndeploy</td><td>True</td><td>Boolean</td><td>Can this actor undeploy? </td></tr>
</table>

### DisableOnUpgrade
Disable the actor when this trait is enabled by an upgrade.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### UpgradeActorsNear
Applies an upgrade to actors within a specified range.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Upgrades</td><td><em>(required)</em></td><td>Multiple String</td><td>The upgrades to grant. </td></tr>
<tr><td>Range</td><td>3c0</td><td>1D World Distance</td><td>The range to search for actors to upgrade. </td></tr>
<tr><td>MaximumVerticalOffset</td><td>0c0</td><td>1D World Distance</td><td>The maximum vertical range above terrain to search for actors to upgrade. Ignored if 0 (actors are upgraded regardless of vertical distance). </td></tr>
<tr><td>ValidStances</td><td>Ally</td><td>Stance</td><td>What diplomatic stances are affected. </td></tr>
<tr><td>AffectsParent</td><td>False</td><td>Boolean</td><td>Grant the upgrades apply to this actor. </td></tr>
<tr><td>EnableSound</td><td></td><td>String</td><td></td></tr>
<tr><td>DisableSound</td><td></td><td>String</td><td></td></tr>
</table>

### UpgradeManager
Attach this to a unit to enable dynamic upgrades by warheads, experience, crates, support powers, etc.

### UpgradeOnDamageState
Applies an upgrade to the actor at specified damage states.

Requires traits: [`Health`](#health), [`UpgradeManager`](#upgrademanager).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Upgrades</td><td><em>(required)</em></td><td>Multiple String</td><td>The upgrades to grant. </td></tr>
<tr><td>EnabledSounds</td><td></td><td>Multiple String</td><td>Play a random sound from this list when enabled. </td></tr>
<tr><td>DisabledSounds</td><td></td><td>Multiple String</td><td>Play a random sound from this list when disabled. </td></tr>
<tr><td>ValidDamageStates</td><td>Heavy, Critical</td><td>DamageState</td><td>Levels of damage at which to grant upgrades. </td></tr>
<tr><td>GrantPermanently</td><td>False</td><td>Boolean</td><td>Are upgrades irrevocable once the conditions have been met? </td></tr>
</table>

### UpgradeOnTerrain
Requires trait: [`UpgradeManager`](#upgrademanager).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Upgrades</td><td>terrain</td><td>Multiple String</td><td></td></tr>
<tr><td>TerrainTypes</td><td></td><td>Multiple String</td><td>Terrain names to trigger the upgrade. </td></tr>
</table>

### Valued
How much the unit is worth.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Cost</td><td><em>(required)</em></td><td>Integer</td><td>Used in production, but also for bounties so remember to set it > 0 even for NPCs. </td></tr>
</table>

### Voiced
This actor has a voice.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>VoiceSet</td><td><em>(required)</em></td><td>String</td><td>Which voice set to use. </td></tr>
<tr><td>Volume</td><td>1</td><td>Real Number</td><td>Multiply volume with this factor. </td></tr>
</table>

### Wanders
Wanders around aimlessly while idle.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>WanderMoveRadius</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>ReduceMoveRadiusDelay</td><td>5</td><td>Integer</td><td>Number of ticks to wait before decreasing the effective move radius. </td></tr>
<tr><td>MinMoveDelay</td><td>0</td><td>Integer</td><td>Minimum amount of ticks the actor will sit idly before starting to wander. </td></tr>
<tr><td>MaxMoveDelay</td><td>0</td><td>Integer</td><td>Maximum amount of ticks the actor will sit idly before starting to wander. </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### BridgeLayer
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Bridges</td><td>bridge1, bridge2</td><td>Multiple String</td><td></td></tr>
</table>

### CrateSpawner
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Enabled</td><td>True</td><td>Boolean</td><td>Default value of the crates checkbox in the lobby. </td></tr>
<tr><td>Locked</td><td>False</td><td>Boolean</td><td>Prevent the crates state from being changed in the lobby. </td></tr>
<tr><td>Minimum</td><td>1</td><td>Integer</td><td>Minimum number of crates. </td></tr>
<tr><td>Maximum</td><td>255</td><td>Integer</td><td>Maximum number of crates. </td></tr>
<tr><td>SpawnInterval</td><td>4500</td><td>Integer</td><td>Average time (ticks) between crate spawn. </td></tr>
<tr><td>InitialSpawnDelay</td><td>0</td><td>Integer</td><td>Delay (in ticks) before the first crate spawns. </td></tr>
<tr><td>ValidGround</td><td>Clear, Rough, Road, Ore, Beach</td><td>Set of String</td><td>Which terrain types can we drop on? </td></tr>
<tr><td>ValidWater</td><td>Water</td><td>Set of String</td><td>Which terrain types count as water? </td></tr>
<tr><td>WaterChance</td><td>20</td><td>Integer</td><td>Chance of generating a water crate instead of a land crate. </td></tr>
<tr><td>CrateActors</td><td>crate</td><td>Multiple String</td><td>Crate actors to drop. </td></tr>
<tr><td>CrateActorShares</td><td>10</td><td>Multiple Integer</td><td>Chance of each crate actor spawning. </td></tr>
<tr><td>DeliveryAircraft</td><td></td><td>String</td><td>If a DeliveryAircraft: is specified, then this actor will deliver crates. </td></tr>
<tr><td>QuantizedFacings</td><td>32</td><td>Integer</td><td>Number of facings that the delivery aircraft may approach from. </td></tr>
<tr><td>Cordon</td><td>5c0</td><td>1D World Distance</td><td>Spawn and remove the plane this far outside the map. </td></tr>
</table>

### CreateMPPlayers
Attach this to the world actor.

### DomainIndex
Identify untraversable regions of the map for faster pathfinding, especially with AI.
This trait is required. Every mod needs it attached to the world actor.

### EditorActorLayer
Required for the map editor to work. Attach this to the world actor.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>BinSize</td><td>250</td><td>Integer</td><td>Size of partition bins (world pixels) </td></tr>
</table>

### EditorResourceLayer
Required for the map editor to work. Attach this to the world actor.

Requires trait: [`ResourceType`](#resourcetype).

### EditorSelectionLayer
Required for the map editor to work. Attach this to the world actor.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Palette</td><td>terrain</td><td>String</td><td>Palette to use for rendering the placement sprite. </td></tr>
<tr><td>Image</td><td>editor-overlay</td><td>String</td><td>Sequence image where the selection overlay types are defined. </td></tr>
<tr><td>CopySequence</td><td>copy</td><td>String</td><td>Sequence to use for the copy overlay. </td></tr>
<tr><td>PasteSequence</td><td>paste</td><td>String</td><td>Sequence to use for the paste overlay. </td></tr>
</table>

### ExitsDebugOverlayManager
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Font</td><td>TinyBold</td><td>String</td><td>The font used to draw cell vectors. Should match the value as-is in the Fonts section of the mod manifest (do not convert to lowercase). </td></tr>
</table>

### LoadWidgetAtGameStart
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ShellmapRoot</td><td>MAINMENU</td><td>String</td><td>The widget tree to open when a shellmap is loaded (i.e. the main menu). </td></tr>
<tr><td>IngameRoot</td><td>INGAME_ROOT</td><td>String</td><td>The widget tree to open when a regular map is loaded (i.e. the ingame UI). </td></tr>
<tr><td>EditorRoot</td><td>EDITOR_ROOT</td><td>String</td><td>The widget tree to open when the map editor is loaded. </td></tr>
<tr><td>ClearRoot</td><td>True</td><td>Boolean</td><td>Remove any existing UI when a map is loaded. </td></tr>
</table>

### MPStartLocations
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>InitialExploreRange</td><td>5c0</td><td>1D World Distance</td><td></td></tr>
</table>

### MPStartUnits
Used by SpawnMPUnits. Attach these to the world actor. You can have multiple variants by adding @suffixes.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Class</td><td>none</td><td>String</td><td>Internal class ID. </td></tr>
<tr><td>ClassName</td><td>Unlabeled</td><td>String</td><td>Exposed via the UI to the player. </td></tr>
<tr><td>Factions</td><td></td><td>Set of String</td><td>Only available when selecting one of these factions. Leave empty for no restrictions. </td></tr>
<tr><td>BaseActor</td><td></td><td>String</td><td>The mobile construction vehicle. </td></tr>
<tr><td>SupportActors</td><td></td><td>Multiple String</td><td>A group of units ready to defend or scout. </td></tr>
<tr><td>InnerSupportRadius</td><td>2</td><td>Integer</td><td>Inner radius for spawning support actors </td></tr>
<tr><td>OuterSupportRadius</td><td>4</td><td>Integer</td><td>Outer radius for spawning support actors </td></tr>
</table>

### MapBuildRadius
Controls the build radius checkboxes in the lobby options.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>AllyBuildRadiusEnabled</td><td>True</td><td>Boolean</td><td>Default value of the ally build radius checkbox in the lobby. </td></tr>
<tr><td>AllyBuildRadiusLocked</td><td>False</td><td>Boolean</td><td>Prevent the ally build radius state from being changed in the lobby. </td></tr>
</table>

### MapCreeps
Controls the 'Creeps' checkbox in the lobby options.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Enabled</td><td>True</td><td>Boolean</td><td>Default value of the creeps checkbox in the lobby. </td></tr>
<tr><td>Locked</td><td>False</td><td>Boolean</td><td>Prevent the creeps state from being changed in the lobby. </td></tr>
</table>

### MapOptions
Controls the game speed, tech level, and short game lobby options.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ShortGameEnabled</td><td>True</td><td>Boolean</td><td>Default value of the short game checkbox in the lobby. </td></tr>
<tr><td>ShortGameLocked</td><td>False</td><td>Boolean</td><td>Prevent the short game enabled state from being changed in the lobby. </td></tr>
<tr><td>TechLevel</td><td>unrestricted</td><td>String</td><td>Default tech level. </td></tr>
<tr><td>TechLevelLocked</td><td>False</td><td>Boolean</td><td>Prevent the tech level from being changed in the lobby. </td></tr>
<tr><td>GameSpeed</td><td>default</td><td>String</td><td>Default game speed. </td></tr>
<tr><td>GameSpeedLocked</td><td>False</td><td>Boolean</td><td>Prevent the game speed from being changed in the lobby. </td></tr>
</table>

### MissionData
Defines the FMVs that can be played by missions.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Briefing</td><td></td><td>String</td><td>Briefing text displayed in the mission browser. </td></tr>
<tr><td>BackgroundVideo</td><td></td><td>String</td><td>Played by the "Background Info" button in the mission browser. </td></tr>
<tr><td>BriefingVideo</td><td></td><td>String</td><td>Played by the "Briefing" button in the mission browser. </td></tr>
<tr><td>StartVideo</td><td></td><td>String</td><td>Automatically played before starting the mission. </td></tr>
<tr><td>WinVideo</td><td></td><td>String</td><td>Automatically played when the player wins the mission. </td></tr>
<tr><td>LossVideo</td><td></td><td>String</td><td>Automatically played when the player loses the mission. </td></tr>
</table>

### MusicPlaylist
Trait for music handling. Attach this to the world actor.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>StartingMusic</td><td></td><td>String</td><td>Music to play when the map starts. Plays the first song on the playlist when undefined. </td></tr>
<tr><td>VictoryMusic</td><td></td><td>String</td><td>Music to play when the game has been won. </td></tr>
<tr><td>DefeatMusic</td><td></td><td>String</td><td>Music to play when the game has been lost. </td></tr>
<tr><td>BackgroundMusic</td><td></td><td>String</td><td>This track is played when no other music is playing. It cannot be paused, but can be overridden by selecting a new track. </td></tr>
</table>

### PaletteFromCurrentTileset
Loads the palette specified in the tileset definition
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td><em>(required)</em></td><td>String</td><td>internal palette name </td></tr>
<tr><td>ShadowIndex</td><td></td><td>Multiple Integer</td><td>Map listed indices to shadow. Ignores previous color. </td></tr>
<tr><td>AllowModifiers</td><td>True</td><td>Boolean</td><td></td></tr>
</table>

### PaletteFromFile
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td><em>(required)</em></td><td>String</td><td>internal palette name </td></tr>
<tr><td>Tileset</td><td></td><td>String</td><td>If defined, load the palette only for this tileset. </td></tr>
<tr><td>Filename</td><td><em>(required)</em></td><td>String</td><td>filename to load </td></tr>
<tr><td>ShadowIndex</td><td></td><td>Multiple Integer</td><td>Map listed indices to shadow. Ignores previous color. </td></tr>
<tr><td>AllowModifiers</td><td>True</td><td>Boolean</td><td></td></tr>
</table>

### PaletteFromPaletteWithAlpha
Create a palette by applying alpha transparency to another palette.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td><em>(required)</em></td><td>String</td><td>Internal palette name </td></tr>
<tr><td>BasePalette</td><td><em>(required)</em></td><td>String</td><td>The name of the palette to base off. </td></tr>
<tr><td>AllowModifiers</td><td>True</td><td>Boolean</td><td>Allow palette modifiers to change the palette. </td></tr>
<tr><td>Alpha</td><td>1</td><td>Real Number</td><td>Alpha component that is applied to the base palette. </td></tr>
<tr><td>Premultiply</td><td>True</td><td>Boolean</td><td>Premultiply color by the alpha component. </td></tr>
</table>

### PaletteFromPlayerPaletteWithAlpha
Create player palettes by applying alpha transparency to another player palette.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>BaseName</td><td><em>(required)</em></td><td>String</td><td>The prefix for the resulting player palettes </td></tr>
<tr><td>BasePalette</td><td><em>(required)</em></td><td>String</td><td>The name of the player palette to base off. </td></tr>
<tr><td>AllowModifiers</td><td>True</td><td>Boolean</td><td>Allow palette modifiers to change the palette. </td></tr>
<tr><td>Alpha</td><td>1</td><td>Real Number</td><td>Alpha component that is applied to the base palette. </td></tr>
<tr><td>Premultiply</td><td>True</td><td>Boolean</td><td>Premultiply color by the alpha component. </td></tr>
</table>

### PaletteFromRGBA
Creates a single color palette without any base palette file.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td><em>(required)</em></td><td>String</td><td>internal palette name </td></tr>
<tr><td>Tileset</td><td></td><td>String</td><td>If defined, load the palette only for this tileset. </td></tr>
<tr><td>R</td><td>0</td><td>Integer</td><td>red color component </td></tr>
<tr><td>G</td><td>0</td><td>Integer</td><td>green color component </td></tr>
<tr><td>B</td><td>0</td><td>Integer</td><td>blue color component </td></tr>
<tr><td>A</td><td>255</td><td>Integer</td><td>alpha channel (transparency) </td></tr>
<tr><td>AllowModifiers</td><td>True</td><td>Boolean</td><td></td></tr>
</table>

### PathFinder
Calculates routes for mobile units based on the A* search algorithm.
 Attach this to the world actor.

### PlayerPaletteFromCurrentTileset
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td><em>(required)</em></td><td>String</td><td>internal palette name </td></tr>
<tr><td>ShadowIndex</td><td></td><td>Multiple Integer</td><td>Map listed indices to shadow. </td></tr>
<tr><td>AllowModifiers</td><td>True</td><td>Boolean</td><td>Apply palette rotators or not. </td></tr>
</table>

### RadarPings
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>FromRadius</td><td>200</td><td>Integer</td><td></td></tr>
<tr><td>ToRadius</td><td>15</td><td>Integer</td><td></td></tr>
<tr><td>ShrinkSpeed</td><td>4</td><td>Integer</td><td></td></tr>
<tr><td>RotationSpeed</td><td>0.12</td><td>Real Number</td><td></td></tr>
</table>

### ResourceClaimLayer
Allows harvesters to coordinate their operations. Attach this to the world actor.

### ResourceLayer
Attach this to the world actor.
Order of the layers defines the Z sorting.

Requires traits: [`BuildingInfluence`](#buildinginfluence), [`ResourceType`](#resourcetype).

### ScriptLobbyDropdown
Controls the map difficulty, tech level, and short game lobby options.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ID</td><td><em>(required)</em></td><td>String</td><td>Internal id for this option. </td></tr>
<tr><td>Label</td><td><em>(required)</em></td><td>String</td><td>Display name for this option. </td></tr>
<tr><td>Default</td><td><em>(required)</em></td><td>String</td><td>Default option key in the `Values` list. </td></tr>
<tr><td>Values</td><td><em>(required)</em></td><td>Dictionary<String,String></td><td>Difficulty levels supported by the map. </td></tr>
<tr><td>Locked</td><td>False</td><td>Boolean</td><td>Prevent the option from being changed from its default value. </td></tr>
</table>

### ShroudPalette
Adds the hard-coded shroud palette to the game
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td><em>(required)</em></td><td>String</td><td>Internal palette name </td></tr>
<tr><td>Fog</td><td>False</td><td>Boolean</td><td>Palette type </td></tr>
</table>

### ShroudRenderer
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>shroud</td><td>String</td><td></td></tr>
<tr><td>ShroudVariants</td><td>shroud</td><td>Multiple String</td><td></td></tr>
<tr><td>FogVariants</td><td>fog</td><td>Multiple String</td><td></td></tr>
<tr><td>ShroudPalette</td><td>shroud</td><td>String</td><td></td></tr>
<tr><td>FogPalette</td><td>fog</td><td>String</td><td></td></tr>
<tr><td>Index</td><td>12, 9, 8, 3, 1, 6, 4, 2, 13, 11, 7, 14</td><td>Multiple Integer</td><td>Bitfield of shroud directions for each frame. Lower four bits are corners clockwise from TL; upper four are edges clockwise from top </td></tr>
<tr><td>UseExtendedIndex</td><td>False</td><td>Boolean</td><td>Use the upper four bits when calculating frame </td></tr>
<tr><td>OverrideFullShroud</td><td></td><td>String</td><td>Override for source art that doesn't define a fully shrouded tile </td></tr>
<tr><td>OverrideShroudIndex</td><td>15</td><td>Integer</td><td></td></tr>
<tr><td>OverrideFullFog</td><td></td><td>String</td><td>Override for source art that doesn't define a fully fogged tile </td></tr>
<tr><td>OverrideFogIndex</td><td>15</td><td>Integer</td><td></td></tr>
<tr><td>ShroudBlend</td><td>Alpha</td><td>BlendMode</td><td></td></tr>
</table>

### SmudgeLayer
Attach this to the world actor.
Order of the layers defines the Z sorting.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Type</td><td>Scorch</td><td>String</td><td></td></tr>
<tr><td>Sequence</td><td>scorch</td><td>String</td><td>Sprite sequence name </td></tr>
<tr><td>SmokePercentage</td><td>25</td><td>Integer</td><td></td></tr>
<tr><td>SmokeType</td><td>smoke_m</td><td>String</td><td>Sprite sequence name </td></tr>
<tr><td>SmokeSequence</td><td>idle</td><td>String</td><td></td></tr>
<tr><td>SmokePalette</td><td>effect</td><td>String</td><td></td></tr>
<tr><td>Palette</td><td>terrain</td><td>String</td><td></td></tr>
<tr><td>InitialSmudges</td><td></td><td>Dictionary<2D Cell Position,MapSmudge></td><td></td></tr>
</table>

### SpawnMPUnits
Spawn base actor at the spawnpoint and support units in an annulus around the base actor. Both are defined at MPStartUnits. Attach this to the world actor.

Requires traits: [`MPStartLocations`](#mpstartlocations), [`MPStartUnits`](#mpstartunits).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>StartingUnitsClass</td><td>none</td><td>String</td><td></td></tr>
<tr><td>Locked</td><td>False</td><td>Boolean</td><td>Prevent the starting units option from being changed in the lobby. </td></tr>
</table>

### SpawnMapActors
Spawns the initial units for each player upon game start.

### StartGameNotification
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Notification</td><td>StartGame</td><td>String</td><td></td></tr>
</table>

### TerrainGeometryOverlay
Renders a debug overlay showing the terrain cells. Attach this to the world actor.

### ValidateOrder
Used to detect exploits. Attach this to the world actor.

### VoxelNormalsPalette
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td>normals</td><td>String</td><td></td></tr>
<tr><td>Type</td><td>TiberianSun</td><td>NormalType</td><td>Can be TiberianSun or RedAlert2 </td></tr>
</table>

### WarheadDebugOverlay
Part of the combat overlay from DeveloperMode. Attach this to the world actor.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>DisplayDuration</td><td>25</td><td>Integer</td><td></td></tr>
</table>

### WeatherOverlay
Adds a particle-based overlay.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ParticleDensityFactor</td><td>8</td><td>Integer</td><td>Average number of particles per 100x100 px square. </td></tr>
<tr><td>ChangingWindLevel</td><td>True</td><td>Boolean</td><td>Should the level of the wind change over time, or just stick to the first value of WindLevels? </td></tr>
<tr><td>WindLevels</td><td>-5, -3, -2, 0, 2, 3, 5</td><td>Multiple Integer</td><td>The levels of wind intensity (particles x-axis movement in px/tick). </td></tr>
<tr><td>WindTick</td><td>150, 750</td><td>Multiple Integer</td><td>Works only if ChangingWindLevel is enabled. Min. and max. ticks needed to change the WindLevel. </td></tr>
<tr><td>InstantWindChanges</td><td>False</td><td>Boolean</td><td>Hard or soft fading between the WindLevels. </td></tr>
<tr><td>UseSquares</td><td>True</td><td>Boolean</td><td>Particles are drawn in squares when enabled, otherwise with lines. </td></tr>
<tr><td>ParticleSize</td><td>1, 3</td><td>Multiple Integer</td><td>Size / width of the particle in px. </td></tr>
<tr><td>ScatterDirection</td><td>-1, 1</td><td>Multiple Integer</td><td>Scatters falling direction on the x-axis. Scatter min. and max. value in px/tick. </td></tr>
<tr><td>Gravity</td><td>1, 2</td><td>Multiple Real Number</td><td>Min. and max. speed at which particles fall in px/tick. </td></tr>
<tr><td>SwingOffset</td><td>1, 1.5</td><td>Multiple Real Number</td><td>The current offset value for the swing movement. SwingOffset min. and max. value in px/tick. </td></tr>
<tr><td>SwingSpeed</td><td>0.001, 0.025</td><td>Multiple Real Number</td><td>The value that particles swing to the side each update. SwingSpeed min. and max. value in px/tick. </td></tr>
<tr><td>SwingAmplitude</td><td>1, 1.5</td><td>Multiple Real Number</td><td>The value range that can be swung to the left or right. SwingAmplitude min. and max. value in px/tick. </td></tr>
<tr><td>ParticleColors</td><td>ECECEC, E4E4E4, D0D0D0, BCBCBC</td><td>Multiple Color</td><td>The randomly selected rgb(a) hex colors for the particles. Use this order: rrggbb[aa], rrggbb[aa], ... </td></tr>
<tr><td>LineTailAlphaValue</td><td>200</td><td>Byte</td><td>Works only with line enabled and can be used to fade out the tail of the line like a contrail. </td></tr>
</table>

## OpenRA.Mods.Common.Traits.Radar

### AppearsOnRadar
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>UseLocation</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### JamsRadar
When an actor with this trait is in range of an actor with ProvidesRadar, it will temporarily disable the radar minimap for the enemy player.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Range</td><td>0c0</td><td>1D World Distance</td><td>Range for jamming. </td></tr>
</table>

### ProvidesRadar
This actor enables the radar minimap.

### RadarColorFromTerrain
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Terrain</td><td></td><td>String</td><td></td></tr>
</table>

## OpenRA.Mods.Common.Traits.Render

### AutoSelectionSize
Automatically calculates the targetable area and screen map boundaries from the sprite size.

Requires trait: [`RenderSprites`](#rendersprites).

### Hovers
Changes the visual Z position periodically.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>OffsetModifier</td><td>-43</td><td>Integer</td><td>Amount of Z axis changes in world units. </td></tr>
<tr><td>MinHoveringAltitude</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### LeavesTrails
Renders a sprite effect when leaving a cell.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Image</td><td></td><td>String</td><td></td></tr>
<tr><td>Sequences</td><td>idle</td><td>Multiple String</td><td></td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td></td></tr>
<tr><td>TerrainTypes</td><td></td><td>Set of String</td><td>Only do so when the terrain types match with the previous cell. </td></tr>
<tr><td>Type</td><td>Cell</td><td>TrailType</td><td>Accepts values: Cell to draw the trail sprite in the center of the current cell, CenterPosition to draw the trail sprite at the current position. </td></tr>
<tr><td>VisibleThroughFog</td><td>False</td><td>Boolean</td><td>Should the trail be visible through fog. </td></tr>
<tr><td>TrailWhileStationary</td><td>False</td><td>Boolean</td><td>Display a trail while stationary. </td></tr>
<tr><td>StationaryInterval</td><td>0</td><td>Integer</td><td>Delay between trail updates when stationary. </td></tr>
<tr><td>TrailWhileMoving</td><td>True</td><td>Boolean</td><td>Display a trail while moving. </td></tr>
<tr><td>MovingInterval</td><td>0</td><td>Integer</td><td>Delay between trail updates when moving. </td></tr>
<tr><td>StartDelay</td><td>0</td><td>Integer</td><td>Delay before first trail. </td></tr>
<tr><td>Offsets</td><td>0,0,0</td><td>Multiple 3D World Vector</td><td>Trail spawn positions relative to actor position. (forward, right, up) triples </td></tr>
<tr><td>SpawnAtLastPosition</td><td>True</td><td>Boolean</td><td>Should the trail spawn relative to last position or current position? </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### ProductionBar
Visualizes the remaining build time of actor produced here.

Requires trait: [`Production`](#production).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ProductionType</td><td></td><td>String</td><td>Production queue type, for actors with multiple queues. </td></tr>
<tr><td>Color</td><td>87CEEB</td><td>Color</td><td></td></tr>
</table>

### RenderDebugState
Displays the actor's type and ID above the actor.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Font</td><td>TinyBold</td><td>String</td><td></td></tr>
</table>

### RenderDetectionCircle
Requires trait: [`DetectCloaked`](#detectcloaked).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>UpdateLineTick</td><td>1023</td><td>1D World Angle</td><td>WAngle the Radar update line advances per tick. </td></tr>
<tr><td>TrailCount</td><td>0</td><td>Integer</td><td>Number of trailing Radar update lines. </td></tr>
<tr><td>Color</td><td>32CD3280</td><td>Color</td><td>Color of the circle and scanner update line. </td></tr>
<tr><td>ContrastColor</td><td>00000060</td><td>Color</td><td>Contrast color of the circle and scanner update line. </td></tr>
</table>

### RenderNameTag
Displays the player name above the unit
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>MaxLength</td><td>10</td><td>Integer</td><td></td></tr>
<tr><td>Font</td><td>TinyBold</td><td>String</td><td></td></tr>
</table>

### RenderRangeCircle
Draw a circle indicating my weapon's range.

Requires trait: [`AttackBase`](#attackbase).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>RangeCircleType</td><td></td><td>String</td><td></td></tr>
<tr><td>FallbackRange</td><td>0c0</td><td>1D World Distance</td><td>Range to draw if no armaments are available </td></tr>
</table>

### RenderSprites
Render trait fundament that won't work without additional With* render traits.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Image</td><td></td><td>String</td><td>The sequence name that defines the actor sprites. Defaults to the actor name. </td></tr>
<tr><td>FactionImages</td><td></td><td>Dictionary<String,String></td><td>A dictionary of faction-specific image overrides. </td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name </td></tr>
<tr><td>PlayerPalette</td><td>player</td><td>String</td><td>Custom PlayerColorPalette: BaseName </td></tr>
<tr><td>Scale</td><td>1</td><td>Real Number</td><td>Change the sprite image size. </td></tr>
</table>

### RenderSpritesEditorOnly
Invisible during games.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Image</td><td></td><td>String</td><td>The sequence name that defines the actor sprites. Defaults to the actor name. </td></tr>
<tr><td>FactionImages</td><td></td><td>Dictionary<String,String></td><td>A dictionary of faction-specific image overrides. </td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name </td></tr>
<tr><td>PlayerPalette</td><td>player</td><td>String</td><td>Custom PlayerColorPalette: BaseName </td></tr>
<tr><td>Scale</td><td>1</td><td>Real Number</td><td>Change the sprite image size. </td></tr>
</table>

### RenderVoxels
Requires trait: [`BodyOrientation`](#bodyorientation).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Image</td><td></td><td>String</td><td>Defaults to the actor name. </td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name </td></tr>
<tr><td>PlayerPalette</td><td>player</td><td>String</td><td>Custom PlayerColorPalette: BaseName </td></tr>
<tr><td>NormalsPalette</td><td>normals</td><td>String</td><td></td></tr>
<tr><td>ShadowPalette</td><td>shadow</td><td>String</td><td></td></tr>
<tr><td>Scale</td><td>10</td><td>Real Number</td><td>Change the image size. </td></tr>
<tr><td>LightPitch</td><td>142</td><td>1D World Angle</td><td></td></tr>
<tr><td>LightYaw</td><td>682</td><td>1D World Angle</td><td></td></tr>
<tr><td>LightAmbientColor</td><td>0.6, 0.6, 0.6</td><td>Multiple Real Number</td><td></td></tr>
<tr><td>LightDiffuseColor</td><td>0.4, 0.4, 0.4</td><td>Multiple Real Number</td><td></td></tr>
</table>

### SelectionDecorations
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Palette</td><td>chrome</td><td>String</td><td></td></tr>
<tr><td>VisualBounds</td><td></td><td>Multiple Integer</td><td>Visual bounds for selection box. If null, it uses AutoSelectionSize. The first two values define the bounds' size, the optional third and fourth values specify the position relative to the actors' center. Defaults to selectable bounds. </td></tr>
<tr><td>RenderSelectionBars</td><td>True</td><td>Boolean</td><td>Health bar, production progress bar etc. </td></tr>
<tr><td>RenderSelectionBox</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>SelectionBoxColor</td><td>FFFFFF</td><td>Color</td><td></td></tr>
<tr><td>Image</td><td>pips</td><td>String</td><td></td></tr>
</table>

### SupportPowerChargeBar
Display the time remaining until the super weapon attached to the actor is ready.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>DisplayStances</td><td>Ally</td><td>Stance</td><td>Defines to which players the bar is to be shown. </td></tr>
<tr><td>Color</td><td>FF00FF</td><td>Color</td><td></td></tr>
</table>

### TimedUpgradeBar
Visualizes the remaining time for an upgrade.

Requires trait: [`UpgradeManager`](#upgrademanager).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Upgrade</td><td><em>(required)</em></td><td>String</td><td>Upgrade that this bar corresponds to </td></tr>
<tr><td>Color</td><td>FF0000</td><td>Color</td><td></td></tr>
</table>

### VeteranProductionIconOverlay
Attach this to the player actor. When attached, enables all actors possessing the LevelupWhenCreated 
trait to have their production queue icons render with an overlay defined in this trait. 
The icon change occurs when LevelupWhenCreated.Prerequisites are met.

Requires trait: [`TechTree`](#techtree).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Image</td><td><em>(required)</em></td><td>String</td><td>Image used for the overlay. </td></tr>
<tr><td>Sequence</td><td></td><td>String</td><td>Sequence used for the overlay (cannot be animated). </td></tr>
<tr><td>Palette</td><td>chrome</td><td>String</td><td>Palette to render the sprite in. Reference the world actor's PaletteFrom* traits. </td></tr>
<tr><td>ReferencePoint</td><td>Top, Left</td><td>ReferencePoints</td><td>Point on the production icon's used as reference for offsetting the overlay.  Possible values are combinations of Center, Top, Bottom, Left, Right. </td></tr>
</table>

### WithAttackAnimation
Requires traits: [`Armament`](#armament), [`AttackBase`](#attackbase), [`WithSpriteBody`](#withspritebody).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Armament</td><td>primary</td><td>String</td><td>Armament name </td></tr>
<tr><td>AttackSequence</td><td></td><td>String</td><td>Displayed while attacking. </td></tr>
<tr><td>AimSequence</td><td></td><td>String</td><td>Displayed while targeting. </td></tr>
<tr><td>ReloadPrefix</td><td></td><td>String</td><td>Shown while reloading. </td></tr>
<tr><td>Delay</td><td>0</td><td>Integer</td><td>Delay in ticks before animation starts, either relative to attack preparation or attack. </td></tr>
<tr><td>DelayRelativeTo</td><td>Preparation</td><td>AttackDelayType</td><td>Should the animation be delayed relative to preparation or actual attack? </td></tr>
</table>

### WithAttackOverlay
Rendered together with an attack.

Requires trait: [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td><em>(required)</em></td><td>String</td><td>Sequence name to use </td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name </td></tr>
<tr><td>IsPlayerPalette</td><td>False</td><td>Boolean</td><td>Custom palette is a player palette BaseName </td></tr>
<tr><td>Delay</td><td>0</td><td>Integer</td><td>Delay in ticks before overlay starts, either relative to attack preparation or attack. </td></tr>
<tr><td>DelayRelativeTo</td><td>Preparation</td><td>AttackDelayType</td><td>Should the overlay be delayed relative to preparation or actual attack? </td></tr>
</table>

### WithBuildingExplosion
Display explosions over the building footprint when it is destroyed.

Requires trait: [`Building`](#building).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Image</td><td>explosion</td><td>String</td><td>'Image' where Sequences are looked up. </td></tr>
<tr><td>Sequences</td><td>building</td><td>Multiple String</td><td>Explosion sequence names to use. </td></tr>
<tr><td>Delay</td><td>0</td><td>Integer</td><td>Delay the explosions by this many ticks. </td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td>Custom palette name. </td></tr>
</table>

### WithBuildingPlacedAnimation
Changes the animation when the actor constructed a building.

Requires trait: [`WithSpriteBody`](#withspritebody).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>build</td><td>String</td><td>Sequence name to use </td></tr>
</table>

### WithBuildingPlacedOverlay
Rendered when the actor constructed a building.

Requires traits: [`BodyOrientation`](#bodyorientation), [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>crane-overlay</td><td>String</td><td>Sequence name to use </td></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td>Position relative to body </td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name </td></tr>
<tr><td>IsPlayerPalette</td><td>False</td><td>Boolean</td><td>Custom palette is a player palette BaseName </td></tr>
</table>

### WithChargeAnimation
This actor displays a charge-up animation before firing.

Requires traits: [`RenderSprites`](#rendersprites), [`WithSpriteBody`](#withspritebody).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ChargeSequence</td><td>active</td><td>String</td><td>Sequence to use for charge animation. </td></tr>
</table>

### WithChargeOverlay
Rendered together with AttackCharge.

Requires trait: [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>active</td><td>String</td><td>Sequence name to use </td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name </td></tr>
<tr><td>IsPlayerPalette</td><td>False</td><td>Boolean</td><td>Custom palette is a player palette BaseName </td></tr>
</table>

### WithCrateBody
Renders crates with both water and land variants.

Requires trait: [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>XmasImages</td><td></td><td>Multiple String</td><td>Easteregg sequences to use in December. </td></tr>
<tr><td>WaterTerrainTypes</td><td>Water</td><td>Set of String</td><td>Terrain types on which to display WaterSequence. </td></tr>
<tr><td>IdleSequence</td><td>idle</td><td>String</td><td></td></tr>
<tr><td>WaterSequence</td><td></td><td>String</td><td></td></tr>
<tr><td>LandSequence</td><td></td><td>String</td><td></td></tr>
</table>

### WithDamageOverlay
Renders an overlay when the actor is taking heavy damage.

Requires trait: [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Image</td><td>smoke_m</td><td>String</td><td></td></tr>
<tr><td>IdleSequence</td><td>idle</td><td>String</td><td></td></tr>
<tr><td>LoopSequence</td><td>loop</td><td>String</td><td></td></tr>
<tr><td>EndSequence</td><td>end</td><td>String</td><td></td></tr>
<tr><td>DamageTypes</td><td></td><td>Set of String</td><td>Damage types that this should be used for (defined on the warheads). Leave empty to disable all filtering. </td></tr>
<tr><td>MinimumDamageState</td><td>Heavy</td><td>DamageState</td><td>Trigger when Undamaged, Light, Medium, Heavy, Critical or Dead. </td></tr>
<tr><td>MaximumDamageState</td><td>Dead</td><td>DamageState</td><td></td></tr>
</table>

### WithDeathAnimation
This actor has a death animation.

Requires trait: [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>DeathSequence</td><td>die</td><td>String</td><td>Sequence prefix to play when this actor is killed by a warhead. </td></tr>
<tr><td>DeathSequencePalette</td><td>player</td><td>String</td><td>The palette used for `DeathSequence`. </td></tr>
<tr><td>DeathPaletteIsPlayerPalette</td><td>True</td><td>Boolean</td><td>Custom death animation palette is a player palette BaseName </td></tr>
<tr><td>UseDeathTypeSuffix</td><td>True</td><td>Boolean</td><td>Should DeathType-specific sequences be used (sequence name = DeathSequence + DeathType). </td></tr>
<tr><td>CrushedSequence</td><td></td><td>String</td><td>Sequence to play when this actor is crushed. </td></tr>
<tr><td>CrushedSequencePalette</td><td>effect</td><td>String</td><td>The palette used for `CrushedSequence`. </td></tr>
<tr><td>CrushedPaletteIsPlayerPalette</td><td>False</td><td>Boolean</td><td>Custom crushed animation palette is a player palette BaseName </td></tr>
<tr><td>DeathTypes</td><td></td><td>Dictionary<String,Multiple String></td><td>Death animations to use for each damage type (defined on the warheads). Is only used if UseDeathTypeSuffix is `True`. </td></tr>
<tr><td>FallbackSequence</td><td></td><td>String</td><td>Sequence to use when the actor is killed by some non-standard means (e.g. suicide). </td></tr>
</table>

### WithDecoration
Displays a custom UI overlay relative to the selection box.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Image</td><td></td><td>String</td><td>Image used for this decoration. Defaults to the actor's type. </td></tr>
<tr><td>Sequence</td><td></td><td>String</td><td>Sequence used for this decoration (can be animated). </td></tr>
<tr><td>Palette</td><td>chrome</td><td>String</td><td>Palette to render the sprite in. Reference the world actor's PaletteFrom* traits. </td></tr>
<tr><td>ReferencePoint</td><td>Top, Left</td><td>ReferencePoints</td><td>Point in the actor's selection box used as reference for offsetting the decoration image. Possible values are combinations of Center, Top, Bottom, Left, Right. </td></tr>
<tr><td>ZOffset</td><td>1</td><td>Integer</td><td>The Z offset to apply when rendering this decoration. </td></tr>
<tr><td>ValidStances</td><td>Ally</td><td>Stance</td><td>Player stances who can view the decoration. </td></tr>
<tr><td>RequiresSelection</td><td>False</td><td>Boolean</td><td>Should this be visible only when selected? </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### WithDockedOverlay
Rendered when a harvester is docked.

Requires traits: [`BodyOrientation`](#bodyorientation), [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>docking-overlay</td><td>String</td><td>Sequence name to use </td></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td>Position relative to body </td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name </td></tr>
<tr><td>IsPlayerPalette</td><td>False</td><td>Boolean</td><td>Custom palette is a player palette BaseName </td></tr>
</table>

### WithDockingAnimation
Requires traits: [`Harvester`](#harvester), [`WithSpriteBody`](#withspritebody).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>DockSequence</td><td>dock</td><td>String</td><td>Displayed when docking to refinery. </td></tr>
<tr><td>DockLoopSequence</td><td>dock-loop</td><td>String</td><td>Looped while unloading at refinery. </td></tr>
</table>

### WithFacingSpriteBody

Requires traits: [`BodyOrientation`](#bodyorientation), [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>StartSequence</td><td></td><td>String</td><td>Animation to play when the actor is created. </td></tr>
<tr><td>Sequence</td><td>idle</td><td>String</td><td>Animation to play when the actor is idle. </td></tr>
<tr><td>PauseAnimationWhenDisabled</td><td>False</td><td>Boolean</td><td>Pause animation when actor is disabled. </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### WithGateSpriteBody

Requires traits: [`Gate`](#gate), [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>WallConnections</td><td></td><td>Multiple 2D Cell Vector</td><td>Cells (outside the gate footprint) that contain wall cells that can connect to the gate </td></tr>
<tr><td>Type</td><td>wall</td><td>String</td><td>Wall type for connections </td></tr>
<tr><td>OpenSequence</td><td></td><td>String</td><td>Override sequence to use when fully open. </td></tr>
<tr><td>StartSequence</td><td></td><td>String</td><td>Animation to play when the actor is created. </td></tr>
<tr><td>Sequence</td><td>idle</td><td>String</td><td>Animation to play when the actor is idle. </td></tr>
<tr><td>PauseAnimationWhenDisabled</td><td>False</td><td>Boolean</td><td>Pause animation when actor is disabled. </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### WithHarvestAnimation
Requires traits: [`Harvester`](#harvester), [`WithSpriteBody`](#withspritebody).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>PrefixByFullness</td><td></td><td>Multiple String</td><td>Prefix added to idle and harvest sequences depending on fullness of harvester. </td></tr>
<tr><td>HarvestSequence</td><td>harvest</td><td>String</td><td>Displayed while harvesting. </td></tr>
</table>

### WithHarvestOverlay
Displays an overlay whenever resources are harvested by the actor.

Requires traits: [`BodyOrientation`](#bodyorientation), [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>harvest</td><td>String</td><td>Sequence name to use </td></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td>Position relative to body </td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td></td></tr>
</table>

### WithIdleAnimation
Periodically plays an idle animation, replacing the default body animation.

Requires trait: [`WithSpriteBody`](#withspritebody).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequences</td><td>active</td><td>Multiple String</td><td>Sequence names to use. </td></tr>
<tr><td>Interval</td><td>750</td><td>Integer</td><td></td></tr>
<tr><td>PauseOnLowPower</td><td>False</td><td>Boolean</td><td>Pause when the actor is disabled.  Deprecated.  Use upgrades instead. </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### WithIdleOverlay
Renders a decorative animation on units and buildings.

Requires traits: [`BodyOrientation`](#bodyorientation), [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>StartSequence</td><td></td><td>String</td><td>Animation to play when the actor is created. </td></tr>
<tr><td>Sequence</td><td>idle-overlay</td><td>String</td><td>Sequence name to use </td></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td>Position relative to body </td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name </td></tr>
<tr><td>IsPlayerPalette</td><td>False</td><td>Boolean</td><td>Custom palette is a player palette BaseName </td></tr>
<tr><td>PauseOnLowPower</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### WithInfantryBody
Requires trait: [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>MinIdleDelay</td><td>30</td><td>Integer</td><td></td></tr>
<tr><td>MaxIdleDelay</td><td>110</td><td>Integer</td><td></td></tr>
<tr><td>MoveSequence</td><td>run</td><td>String</td><td></td></tr>
<tr><td>AttackSequence</td><td></td><td>String</td><td></td></tr>
<tr><td>IdleSequences</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>StandSequences</td><td>stand</td><td>Multiple String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### WithMakeAnimation
Replaces the sprite during construction.

Requires trait: [`WithSpriteBody`](#withspritebody).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>make</td><td>String</td><td>Sequence name to use </td></tr>
</table>

### WithMoveAnimation
Requires trait: [`WithSpriteBody`](#withspritebody).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>MoveSequence</td><td>move</td><td>String</td><td>Displayed while moving. </td></tr>
</table>

### WithMuzzleOverlay
Renders the MuzzleSequence from the Armament trait.

Requires traits: [`Armament`](#armament), [`AttackBase`](#attackbase), [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>IgnoreOffset</td><td>False</td><td>Boolean</td><td>Ignore the weapon position, and always draw relative to the center of the actor </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### WithParachute
Renders a parachute on units.

Requires traits: [`BodyOrientation`](#bodyorientation), [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Image</td><td></td><td>String</td><td>The image that contains the parachute sequences. </td></tr>
<tr><td>OpeningSequence</td><td></td><td>String</td><td>Parachute opening sequence. </td></tr>
<tr><td>Sequence</td><td></td><td>String</td><td>Parachute idle sequence. </td></tr>
<tr><td>ClosingSequence</td><td></td><td>String</td><td>Parachute closing sequence. Defaults to opening sequence played backwards. </td></tr>
<tr><td>Palette</td><td>player</td><td>String</td><td>Palette used to render the parachute. </td></tr>
<tr><td>IsPlayerPalette</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>Offset</td><td>0,0,384</td><td>3D World Vector</td><td>Parachute position relative to the paradropped unit. </td></tr>
<tr><td>ShadowImage</td><td></td><td>String</td><td>The image that contains the shadow sequence for the paradropped unit. </td></tr>
<tr><td>ShadowSequence</td><td></td><td>String</td><td>Paradropped unit's shadow sequence. </td></tr>
<tr><td>ShadowPalette</td><td>shadow</td><td>String</td><td>Palette used to render the paradropped unit's shadow. </td></tr>
<tr><td>ShadowOffset</td><td>0,128,0</td><td>3D World Vector</td><td>Shadow position relative to the paradropped unit's intended landing position. </td></tr>
<tr><td>ShadowZOffset</td><td>0</td><td>Integer</td><td>Z-offset to apply on the shadow sequence. </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### WithProductionDoorOverlay
Play an animation when a unit exits or blocks the exit after production finished.

Requires traits: [`BodyOrientation`](#bodyorientation), [`Building`](#building), [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>build-door</td><td>String</td><td></td></tr>
</table>

### WithProductionOverlay
Renders an animation when the Production trait of the actor is activated.
Works both with per player ClassicProductionQueue and per building ProductionQueue, but needs any of these.

Requires traits: [`BodyOrientation`](#bodyorientation), [`Production`](#production), [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>production-overlay</td><td>String</td><td>Sequence name to use </td></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td>Position relative to body </td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name </td></tr>
<tr><td>IsPlayerPalette</td><td>False</td><td>Boolean</td><td>Custom palette is a player palette BaseName </td></tr>
</table>

### WithRangeCircle
Renders an arbitrary circle when selected or placing a structure
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Type</td><td></td><td>String</td><td>Type of range circle. used to decide which circles to draw on other structures during building placement. </td></tr>
<tr><td>Color</td><td>FFFFFF80</td><td>Color</td><td>Color of the circle </td></tr>
<tr><td>UsePlayerColor</td><td>False</td><td>Boolean</td><td>If set, the color of the owning player will be used instead of `Color`. </td></tr>
<tr><td>ValidStances</td><td>Ally</td><td>Stance</td><td>Stances of players which will be able to see the circle. Valid values are combinations of `None`, `Ally`, `Enemy` and `Neutral`. </td></tr>
<tr><td>Visible</td><td>WhenSelected</td><td>RangeCircleVisibility</td><td>When to show the range circle. Valid values are `Always`, and `WhenSelected` </td></tr>
<tr><td>Range</td><td>0c0</td><td>1D World Distance</td><td>Range of the circle </td></tr>
</table>

### WithRankDecoration
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Image</td><td></td><td>String</td><td>Image used for this decoration. Defaults to the actor's type. </td></tr>
<tr><td>Sequence</td><td></td><td>String</td><td>Sequence used for this decoration (can be animated). </td></tr>
<tr><td>Palette</td><td>chrome</td><td>String</td><td>Palette to render the sprite in. Reference the world actor's PaletteFrom* traits. </td></tr>
<tr><td>ReferencePoint</td><td>Top, Left</td><td>ReferencePoints</td><td>Point in the actor's selection box used as reference for offsetting the decoration image. Possible values are combinations of Center, Top, Bottom, Left, Right. </td></tr>
<tr><td>ZOffset</td><td>1</td><td>Integer</td><td>The Z offset to apply when rendering this decoration. </td></tr>
<tr><td>ValidStances</td><td>Ally</td><td>Stance</td><td>Player stances who can view the decoration. </td></tr>
<tr><td>RequiresSelection</td><td>False</td><td>Boolean</td><td>Should this be visible only when selected? </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### WithRearmAnimation
Replaces the building animation when it rearms a unit.

Requires trait: [`WithSpriteBody`](#withspritebody).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>active</td><td>String</td><td>Sequence name to use </td></tr>
<tr><td>PauseOnLowPower</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### WithRepairAnimation
Replaces the building animation when it repairs a unit.

Requires trait: [`WithSpriteBody`](#withspritebody).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>active</td><td>String</td><td>Sequence name to use </td></tr>
<tr><td>PauseOnLowPower</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### WithRepairOverlay
Displays an overlay when the building is being repaired by the player.

Requires traits: [`BodyOrientation`](#bodyorientation), [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>active</td><td>String</td><td>Sequence name to use </td></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td>Position relative to body </td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name </td></tr>
<tr><td>IsPlayerPalette</td><td>False</td><td>Boolean</td><td>Custom palette is a player palette BaseName </td></tr>
<tr><td>PauseOnLowPower</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### WithResources
Displays the fill status of PlayerResources with an extra sprite overlay on the actor.

Requires traits: [`RenderSprites`](#rendersprites), [`WithSpriteBody`](#withspritebody).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>resources</td><td>String</td><td>Sequence name to use </td></tr>
</table>

### WithShadow
Clones the actor sprite with another palette below it.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Palette</td><td>shadow</td><td>String</td><td></td></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td>Shadow position offset relative to actor position (ground level). </td></tr>
<tr><td>ZOffset</td><td>-5</td><td>Integer</td><td>Shadow Z offset relative to actor sprite. </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### WithSiloAnimation
Render trait for buildings that change the sprite according to the remaining resource storage capacity across all depots.

Requires traits: [`RenderSprites`](#rendersprites), [`WithSpriteBody`](#withspritebody).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>stages</td><td>String</td><td>Sequence to use for resources-dependent 'stages'. </td></tr>
<tr><td>Stages</td><td>10</td><td>Integer</td><td>Internal resource stages. Does not have to match number of sequence frames. </td></tr>
</table>

### WithSpriteBarrel
Renders barrels for units with the Turreted trait.

Requires traits: [`Armament`](#armament), [`BodyOrientation`](#bodyorientation), [`RenderSprites`](#rendersprites), [`Turreted`](#turreted).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>barrel</td><td>String</td><td>Sequence name to use. </td></tr>
<tr><td>Armament</td><td>primary</td><td>String</td><td>Armament to use for recoil. </td></tr>
<tr><td>LocalOffset</td><td>0,0,0</td><td>3D World Vector</td><td>Visual offset. </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### WithSpriteBody
Default trait for rendering sprite-based actors.

Requires trait: [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>StartSequence</td><td></td><td>String</td><td>Animation to play when the actor is created. </td></tr>
<tr><td>Sequence</td><td>idle</td><td>String</td><td>Animation to play when the actor is idle. </td></tr>
<tr><td>PauseAnimationWhenDisabled</td><td>False</td><td>Boolean</td><td>Pause animation when actor is disabled. </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### WithSpriteControlGroupDecoration
Renders Ctrl groups using pixel art.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Palette</td><td>chrome</td><td>String</td><td></td></tr>
<tr><td>Image</td><td>pips</td><td>String</td><td></td></tr>
<tr><td>GroupSequence</td><td>groups</td><td>String</td><td>Sprite sequence used to render the control group 0-9 numbers. </td></tr>
<tr><td>ReferencePoint</td><td>Top, Left</td><td>ReferencePoints</td><td>Point in the actor's selection box used as reference for offsetting the decoration image. Possible values are combinations of Center, Top, Bottom, Left, Right. </td></tr>
</table>

### WithSpriteTurret
Renders turrets for units with the Turreted trait.

Requires traits: [`Armament`](#armament), [`BodyOrientation`](#bodyorientation), [`RenderSprites`](#rendersprites), [`Turreted`](#turreted).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>turret</td><td>String</td><td>Sequence name to use </td></tr>
<tr><td>AimSequence</td><td></td><td>String</td><td>Sequence name to use when prepared to fire </td></tr>
<tr><td>Turret</td><td>primary</td><td>String</td><td>Turreted 'Turret' key to display </td></tr>
<tr><td>Recoils</td><td>True</td><td>Boolean</td><td>Render recoil </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### WithTextControlGroupDecoration
Renders Ctrl groups using typeface.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Font</td><td>TinyBold</td><td>String</td><td></td></tr>
<tr><td>Color</td><td>FFFFFF</td><td>Color</td><td>Display in this color when not using the player color. </td></tr>
<tr><td>UsePlayerColor</td><td>False</td><td>Boolean</td><td>Use the player color of the current owner. </td></tr>
<tr><td>ZOffset</td><td>1</td><td>Integer</td><td>The Z offset to apply when rendering this decoration. </td></tr>
<tr><td>ReferencePoint</td><td>Bottom, Left</td><td>ReferencePoints</td><td>Point in the actor's selection box used as reference for offsetting the decoration image. Possible values are combinations of Center, Top, Bottom, Left, Right. </td></tr>
<tr><td>ScreenOffset</td><td>2,-2</td><td>2D Integer</td><td>Manual offset in screen pixel. </td></tr>
</table>

### WithTextDecoration
Displays a text overlay relative to the selection box.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Text</td><td><em>(required)</em></td><td>String</td><td></td></tr>
<tr><td>Font</td><td>TinyBold</td><td>String</td><td></td></tr>
<tr><td>Color</td><td>FFFFFF</td><td>Color</td><td>Display in this color when not using the player color. </td></tr>
<tr><td>UsePlayerColor</td><td>False</td><td>Boolean</td><td>Use the player color of the current owner. </td></tr>
<tr><td>ReferencePoint</td><td>Top, Left</td><td>ReferencePoints</td><td>Point in the actor's selection box used as reference for offsetting the decoration image. Possible values are combinations of Center, Top, Bottom, Left, Right. </td></tr>
<tr><td>ZOffset</td><td>1</td><td>Integer</td><td>The Z offset to apply when rendering this decoration. </td></tr>
<tr><td>ValidStances</td><td>Ally</td><td>Stance</td><td>Player stances who can view the decoration. </td></tr>
<tr><td>RequiresSelection</td><td>False</td><td>Boolean</td><td>Should this be visible only when selected? </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### WithTurretedSpriteBody
This actor has turret art with facings baked into the sprite.

Requires traits: [`BodyOrientation`](#bodyorientation), [`RenderSprites`](#rendersprites), [`Turreted`](#turreted).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>StartSequence</td><td></td><td>String</td><td>Animation to play when the actor is created. </td></tr>
<tr><td>Sequence</td><td>idle</td><td>String</td><td>Animation to play when the actor is idle. </td></tr>
<tr><td>PauseAnimationWhenDisabled</td><td>False</td><td>Boolean</td><td>Pause animation when actor is disabled. </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### WithVoxelBarrel
Requires traits: [`Armament`](#armament), [`RenderVoxels`](#rendervoxels), [`Turreted`](#turreted).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>barrel</td><td>String</td><td>Voxel sequence name to use </td></tr>
<tr><td>Armament</td><td>primary</td><td>String</td><td>Armament to use for recoil </td></tr>
<tr><td>LocalOffset</td><td>0,0,0</td><td>3D World Vector</td><td>Visual offset </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### WithVoxelBody
Also returns a default selection size that is calculated automatically from the voxel dimensions.

Requires trait: [`RenderVoxels`](#rendervoxels).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>idle</td><td>String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### WithVoxelTurret
Requires traits: [`RenderVoxels`](#rendervoxels), [`Turreted`](#turreted).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>turret</td><td>String</td><td>Voxel sequence name to use </td></tr>
<tr><td>Turret</td><td>primary</td><td>String</td><td>Turreted 'Turret' key to display </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### WithWallSpriteBody
Render trait for actors that change sprites if neighbors with the same trait are present.

Requires traits: [`Building`](#building), [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Type</td><td>wall</td><td>String</td><td></td></tr>
<tr><td>StartSequence</td><td></td><td>String</td><td>Animation to play when the actor is created. </td></tr>
<tr><td>Sequence</td><td>idle</td><td>String</td><td>Animation to play when the actor is idle. </td></tr>
<tr><td>PauseAnimationWhenDisabled</td><td>False</td><td>Boolean</td><td>Pause animation when actor is disabled. </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

## OpenRA.Mods.Common.Traits.Sound

### ActorLostNotification
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Notification</td><td>UnitLost</td><td>String</td><td></td></tr>
<tr><td>NotifyAll</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### AmbientSound
Plays a looping audio file at the actor position. Attach this to the `World` actor to cover the whole map.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>SoundFile</td><td><em>(required)</em></td><td>String</td><td></td></tr>
<tr><td>Interval</td><td>0</td><td>Integer</td><td>Interval between playing the sound (in ticks). </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### AnnounceOnBuild
Play the Build voice of this actor when trained.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Voice</td><td>Build</td><td>String</td><td>Voice to use when built/trained. </td></tr>
</table>

### AnnounceOnKill
Play the Kill voice of this actor when eliminating enemies.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Interval</td><td>5</td><td>Integer</td><td>Minimum duration (in seconds) between sound events. </td></tr>
<tr><td>Voice</td><td>Kill</td><td>String</td><td>Voice to use when killing something. </td></tr>
</table>

### AnnounceOnSeen
Players will be notified when this actor becomes visible to them.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>PingRadar</td><td>False</td><td>Boolean</td><td>Should there be a radar ping on enemies' radar at the actor's location when they see him </td></tr>
<tr><td>Notification</td><td></td><td>String</td><td></td></tr>
<tr><td>AnnounceNeutrals</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### AttackSounds
Played when preparing for an attack or attacking.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sounds</td><td></td><td>Multiple String</td><td>Play a randomly selected sound from this list when preparing for an attack or attacking. </td></tr>
<tr><td>Delay</td><td>0</td><td>Integer</td><td>Delay in ticks before sound starts, either relative to attack preparation or attack. </td></tr>
<tr><td>DelayRelativeTo</td><td>Preparation</td><td>AttackDelayType</td><td>Should the sound be delayed relative to preparation or actual attack? </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### CaptureNotification
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Notification</td><td>BuildingCaptured</td><td>String</td><td>The speech notification to play to the new owner. </td></tr>
<tr><td>NewOwnerVoice</td><td>True</td><td>Boolean</td><td>Specifies if Notification is played with the voice of the new owners faction. </td></tr>
<tr><td>LoseNotification</td><td></td><td>String</td><td>The speech notification to play to the old owner. </td></tr>
<tr><td>LoseNewOwnerVoice</td><td>False</td><td>Boolean</td><td>Specifies if LoseNotification is played with the voice of the new owners faction. </td></tr>
</table>

### DeathSounds
Sounds to play when killed.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Voice</td><td>Die</td><td>String</td><td>Death notification voice. </td></tr>
<tr><td>VolumeMultiplier</td><td>1</td><td>Real Number</td><td>Multiply volume with this factor. </td></tr>
<tr><td>DeathTypes</td><td></td><td>Set of String</td><td>Damage types that this should be used for (defined on the warheads). If empty, this will be used as the default sound for all death types. </td></tr>
</table>

### SoundOnDamageTransition
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>DamagedSounds</td><td></td><td>Multiple String</td><td>Play a random sound from this list when damaged. </td></tr>
<tr><td>DestroyedSounds</td><td></td><td>Multiple String</td><td>Play a random sound from this list when destroyed. </td></tr>
</table>

## OpenRA.Mods.D2k.Traits

### AttackSwallow
Sandworms use this attack model.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ReturnDelay</td><td>60</td><td>Integer</td><td>The number of ticks it takes to return underground. </td></tr>
<tr><td>AttackDelay</td><td>30</td><td>Integer</td><td>The number of ticks it takes to get in place under the target to attack. </td></tr>
<tr><td>AttackingUpgrades</td><td>attacking</td><td>Multiple String</td><td>The upgrades to grant while attacking. </td></tr>
<tr><td>WormAttackSound</td><td>WORM.WAV</td><td>String</td><td></td></tr>
<tr><td>WormAttackNotification</td><td>WormAttack</td><td>String</td><td></td></tr>
<tr><td>FacingTolerance</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>Armaments</td><td>primary, secondary</td><td>Multiple String</td><td>Armament names </td></tr>
<tr><td>Cursor</td><td></td><td>String</td><td></td></tr>
<tr><td>OutsideRangeCursor</td><td></td><td>String</td><td></td></tr>
<tr><td>AttackRequiresEnteringCell</td><td>False</td><td>Boolean</td><td>Does the attack type require the attacker to enter the target's cell? </td></tr>
<tr><td>IgnoresVisibility</td><td>False</td><td>Boolean</td><td>Does not care about shroud or fog. Enables the actor to launch an attack against a target even if he has no visibility of it. </td></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### AttractsWorms
This actor makes noise, which causes them to be targeted by actors with the Sandworm trait.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Intensity</td><td>0</td><td>Integer</td><td>How much noise this actor produces. </td></tr>
<tr><td>Falloff</td><td>100, 100, 25, 11, 6, 4, 3, 2, 1, 0</td><td>Multiple Integer</td><td>Noise percentage at Range step away from the actor. </td></tr>
<tr><td>Spread</td><td>3c0</td><td>1D World Distance</td><td>Range between falloff steps. </td></tr>
<tr><td>Range</td><td></td><td>Multiple 1D World Distance</td><td>Ranges at which each Falloff step is defined. Overrides Spread. </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### LaysTerrain
Requires trait: [`Building`](#building).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Template</td><td>0</td><td>UInt16</td><td>The terrain template to place. If the template is PickAny, then the actor footprint will be filled with this tile. </td></tr>
<tr><td>TerrainTypes</td><td><em>(required)</em></td><td>Set of String</td><td>The terrain types that this template will be placed on </td></tr>
<tr><td>Offset</td><td>0,0</td><td>2D Cell Vector</td><td>Offset relative to the actor TopLeft. Not used if the template is PickAny </td></tr>
</table>

### HarvesterInsurance
A player with this trait will receive a free harvester when his last one gets eaten by a sandworm, provided he has at least one refinery.

### Sandworm

Requires traits: [`AttackBase`](#attackbase), [`Mobile`](#mobile).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>TargetRescanInterval</td><td>125</td><td>Integer</td><td>Time between rescanning for targets (in ticks). </td></tr>
<tr><td>MaxSearchRadius</td><td>20c0</td><td>1D World Distance</td><td>The radius in which the worm "searches" for targets. </td></tr>
<tr><td>IgnoreNoiseAttackRange</td><td>3c0</td><td>1D World Distance</td><td>The range at which the worm launches an attack regardless of noise levels. </td></tr>
<tr><td>ChanceToDisappear</td><td>100</td><td>Integer</td><td>The chance this actor has of disappearing after it attacks (in %). </td></tr>
<tr><td>WanderMoveRadius</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>ReduceMoveRadiusDelay</td><td>5</td><td>Integer</td><td>Number of ticks to wait before decreasing the effective move radius. </td></tr>
<tr><td>MinMoveDelay</td><td>0</td><td>Integer</td><td>Minimum amount of ticks the actor will sit idly before starting to wander. </td></tr>
<tr><td>MaxMoveDelay</td><td>0</td><td>Integer</td><td>Maximum amount of ticks the actor will sit idly before starting to wander. </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### SpiceBloom
Seeds resources by explosive eruptions after accumulation times.

Requires trait: [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>SpawnActor</td><td>spicebloom.spawnpoint</td><td>String</td><td></td></tr>
<tr><td>GrowthSequences</td><td>grow1, grow2, grow3</td><td>Multiple String</td><td></td></tr>
<tr><td>RespawnDelay</td><td>1500, 2500</td><td>Multiple Integer</td><td>The range of time (in ticks) that the spicebloom will take to respawn. </td></tr>
<tr><td>GrowthDelay</td><td>1000, 3000</td><td>Multiple Integer</td><td>The range of time (in ticks) that the spicebloom will take to grow. </td></tr>
<tr><td>ResourceType</td><td>Spice</td><td>String</td><td></td></tr>
<tr><td>GrowthTerrainTypes</td><td></td><td>Set of String</td><td>Spice blooms only grow on these terrain types. </td></tr>
<tr><td>Weapon</td><td></td><td>String</td><td>The weapon to use for spice creation. </td></tr>
<tr><td>Pieces</td><td>2, 12</td><td>Multiple Integer</td><td>The amount of spice to expel. </td></tr>
<tr><td>Range</td><td>5</td><td>Integer</td><td>The maximum distance in cells that spice may be expelled. </td></tr>
</table>

### TemporaryOwnerManager
Interacts with the ChangeOwner warhead.
Displays a bar how long this actor is affected and reverts back to the old owner on temporary changes.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>BarColor</td><td>FFA500</td><td>Color</td><td></td></tr>
</table>

### BuildableTerrainLayer
Attach this to the world actor. Required for LaysTerrain to work.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Palette</td><td>terrain</td><td>String</td><td>Palette to render the layer sprites in. </td></tr>
</table>

### D2kEditorResourceLayer
Used to render spice with round borders.

Requires trait: [`ResourceType`](#resourcetype).

### D2kResourceLayer
Used to render spice with round borders.

Requires traits: [`BuildingInfluence`](#buildinginfluence), [`ResourceType`](#resourcetype).

### FogPaletteFromR8
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td><em>(required)</em></td><td>String</td><td>Internal palette name </td></tr>
<tr><td>Filename</td><td><em>(required)</em></td><td>String</td><td>Filename to load </td></tr>
<tr><td>Offset</td><td>0</td><td>Int64</td><td>Palette byte offset </td></tr>
<tr><td>AllowModifiers</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>InvertColor</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### PaletteFromR8
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td><em>(required)</em></td><td>String</td><td>Internal palette name </td></tr>
<tr><td>Filename</td><td><em>(required)</em></td><td>String</td><td>Filename to load </td></tr>
<tr><td>Offset</td><td>0</td><td>Int64</td><td>Palette byte offset </td></tr>
<tr><td>AllowModifiers</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>InvertColor</td><td>False</td><td>Boolean</td><td></td></tr>
</table>

### PaletteFromScaledPalette
Create a palette by applying a scale and offset to the colors in another palette.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td><em>(required)</em></td><td>String</td><td>Internal palette name </td></tr>
<tr><td>BasePalette</td><td><em>(required)</em></td><td>String</td><td>The name of the palette to base off. </td></tr>
<tr><td>AllowModifiers</td><td>True</td><td>Boolean</td><td>Allow palette modifiers to change the palette. </td></tr>
<tr><td>Scale</td><td>1</td><td>Real Number</td><td>Amount to scale the base palette colors by. </td></tr>
<tr><td>Offset</td><td>0</td><td>Integer</td><td>Amount to offset the base palette colors by. </td></tr>
</table>

### WormManager
Controls the spawning of sandworms. Attach this to the world actor.

Requires trait: [`MapCreeps`](#mapcreeps).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Minimum</td><td>0</td><td>Integer</td><td>Minimum number of worms </td></tr>
<tr><td>Maximum</td><td>4</td><td>Integer</td><td>Maximum number of worms </td></tr>
<tr><td>SpawnInterval</td><td>6000</td><td>Integer</td><td>Time (in ticks) between worm spawn. </td></tr>
<tr><td>WormSignature</td><td>sandworm</td><td>String</td><td>Name of the actor that will be spawned. </td></tr>
<tr><td>WormSignNotification</td><td>WormSign</td><td>String</td><td></td></tr>
<tr><td>WormOwnerPlayer</td><td>Creeps</td><td>String</td><td></td></tr>
</table>

### WormSpawner
An actor with this trait indicates a valid spawn point for sandworms.

## OpenRA.Mods.D2k.Traits.Render

### WithCrumbleOverlay
Rendered together with the "make" animation.

Requires trait: [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>crumble-overlay</td><td>String</td><td>Sequence name to use </td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name </td></tr>
<tr><td>IsPlayerPalette</td><td>False</td><td>Boolean</td><td>Custom palette is a player palette BaseName </td></tr>
</table>

### WithDecorationCarryable
Displays a sprite when the carryable actor is waiting for pickup.

Requires trait: [`Carryable`](#carryable).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Image</td><td></td><td>String</td><td>Image used for this decoration. Defaults to the actor's type. </td></tr>
<tr><td>Sequence</td><td></td><td>String</td><td>Sequence used for this decoration (can be animated). </td></tr>
<tr><td>Palette</td><td>chrome</td><td>String</td><td>Palette to render the sprite in. Reference the world actor's PaletteFrom* traits. </td></tr>
<tr><td>ReferencePoint</td><td>Top, Left</td><td>ReferencePoints</td><td>Point in the actor's selection box used as reference for offsetting the decoration image. Possible values are combinations of Center, Top, Bottom, Left, Right. </td></tr>
<tr><td>ZOffset</td><td>1</td><td>Integer</td><td>The Z offset to apply when rendering this decoration. </td></tr>
<tr><td>ValidStances</td><td>Ally</td><td>Stance</td><td>Player stances who can view the decoration. </td></tr>
<tr><td>RequiresSelection</td><td>False</td><td>Boolean</td><td>Should this be visible only when selected? </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### WithDeliveryOverlay
Rendered when ProductionAirdrop is in progress.

Requires traits: [`BodyOrientation`](#bodyorientation), [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>active</td><td>String</td><td>Sequence name to use </td></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td>Position relative to body </td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name </td></tr>
<tr><td>IsPlayerPalette</td><td>False</td><td>Boolean</td><td>Custom palette is a player palette BaseName </td></tr>
</table>

## OpenRA.Mods.RA.Effects

### GpsDot
Attach this to actors to render pictograms while hidden.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Image</td><td>gpsdot</td><td>String</td><td>Sprite collection for symbols. </td></tr>
<tr><td>String</td><td>Infantry</td><td>String</td><td>Sprite used for this actor. </td></tr>
<tr><td>IndicatorPalettePrefix</td><td>player</td><td>String</td><td></td></tr>
</table>

## OpenRA.Mods.RA.Traits

### AttackLeap
Dogs use this attack model.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Speed</td><td>0c426</td><td>1D World Distance</td><td>Leap speed (in units/tick). </td></tr>
<tr><td>Angle</td><td>56</td><td>1D World Angle</td><td></td></tr>
<tr><td>FacingTolerance</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>Armaments</td><td>primary, secondary</td><td>Multiple String</td><td>Armament names </td></tr>
<tr><td>Cursor</td><td></td><td>String</td><td></td></tr>
<tr><td>OutsideRangeCursor</td><td></td><td>String</td><td></td></tr>
<tr><td>AttackRequiresEnteringCell</td><td>False</td><td>Boolean</td><td>Does the attack type require the attacker to enter the target's cell? </td></tr>
<tr><td>IgnoresVisibility</td><td>False</td><td>Boolean</td><td>Does not care about shroud or fog. Enables the actor to launch an attack against a target even if he has no visibility of it. </td></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### ClonesProducedUnits
Creates a free duplicate of produced units.

Requires traits: [`Exit`](#exit), [`Production`](#production).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>CloneableTypes</td><td><em>(required)</em></td><td>Set of String</td><td>Uses the "Cloneable" trait to determine whether or not we should clone a produced unit. </td></tr>
</table>

### Chronoshiftable
Can be teleported via Chronoshift power.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ExplodeInstead</td><td>False</td><td>Boolean</td><td>Should the actor die instead of being teleported? </td></tr>
<tr><td>ChronoshiftSound</td><td>chrono2.aud</td><td>String</td><td></td></tr>
<tr><td>ReturnToOrigin</td><td>True</td><td>Boolean</td><td>Should the actor return to its previous location after the chronoshift wore out? </td></tr>
<tr><td>TimeBarColor</td><td>FFFFFF</td><td>Color</td><td>The color the bar of the 'return-to-origin' logic has. </td></tr>
</table>

### Cloneable
Actors with the "ClonesProducedUnits" trait will produce a free duplicate of me.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Types</td><td><em>(required)</em></td><td>Set of String</td><td>This unit's cloneable type is: </td></tr>
</table>

### DisguiseToolTip
Overrides the default ToolTip when this actor is disguised (aids in deceiving enemy players).

Requires trait: [`Disguise`](#disguise).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>GenericName</td><td></td><td>String</td><td>An optional generic name (i.e. "Soldier" or "Structure")to be shown to chosen players. </td></tr>
<tr><td>GenericStancePrefix</td><td>True</td><td>Boolean</td><td>Prefix generic tooltip name with 'Enemy' or 'Allied'. </td></tr>
<tr><td>GenericVisibility</td><td>None</td><td>Stance</td><td>Player stances that the generic name should be shown to. </td></tr>
<tr><td>ShowOwnerRow</td><td>True</td><td>Boolean</td><td>Show the actor's owner and their faction flag </td></tr>
<tr><td>Icon</td><td>icon</td><td>String</td><td>Sequence of the actor that contains the cameo. </td></tr>
<tr><td>Description</td><td></td><td>String</td><td></td></tr>
<tr><td>Name</td><td></td><td>String</td><td></td></tr>
</table>

### Disguise
Provides access to the disguise command, which makes the actor appear to be another player's actor.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
<tr><td>Upgrades</td><td>disguise</td><td>Multiple String</td><td>Upgrades to grant when disguised. </td></tr>
</table>

### FrozenUnderFogUpdatedByGps
Updates frozen actors of actors that change owners, are sold or die whilst having an active GPS power.

Requires trait: [`FrozenUnderFog`](#frozenunderfog).

### GpsWatcher
Required for `GpsPower`. Attach this to the player actor.

### HarvesterHuskModifier
Requires trait: [`Harvester`](#harvester).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>FullHuskActor</td><td></td><td>String</td><td></td></tr>
<tr><td>FullnessThreshold</td><td>50</td><td>Integer</td><td></td></tr>
</table>

### InfiltrateForCash
This structure can be infiltrated causing funds to be stolen.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Percentage</td><td>100</td><td>Integer</td><td>Percentage of the victim's resources that will be stolen. </td></tr>
<tr><td>Minimum</td><td>-1</td><td>Integer</td><td>Amount of guaranteed funds to claim when the victim does not have enough resources. When negative, the production price of the infiltrating actor will be used instead. </td></tr>
<tr><td>Maximum</td><td>2147483647</td><td>Integer</td><td>Maximum amount of funds which will be stolen. </td></tr>
<tr><td>Notification</td><td></td><td>String</td><td>Sound the victim will hear when they get robbed. </td></tr>
</table>

### InfiltrateForDecoration
Reveals a decoration sprite to the indicated players when infiltrated.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Image</td><td></td><td>String</td><td>Image used for this decoration. Defaults to the actor's type. </td></tr>
<tr><td>Sequence</td><td></td><td>String</td><td>Sequence used for this decoration (can be animated). </td></tr>
<tr><td>Palette</td><td>chrome</td><td>String</td><td>Palette to render the sprite in. Reference the world actor's PaletteFrom* traits. </td></tr>
<tr><td>ReferencePoint</td><td>Top, Left</td><td>ReferencePoints</td><td>Point in the actor's selection box used as reference for offsetting the decoration image. Possible values are combinations of Center, Top, Bottom, Left, Right. </td></tr>
<tr><td>ZOffset</td><td>1</td><td>Integer</td><td>The Z offset to apply when rendering this decoration. </td></tr>
<tr><td>ValidStances</td><td>Ally</td><td>Stance</td><td>Player stances who can view the decoration. </td></tr>
<tr><td>RequiresSelection</td><td>False</td><td>Boolean</td><td>Should this be visible only when selected? </td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### InfiltrateForExploration
Steal and reset the owner's exploration.

### InfiltrateForPowerOutage
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Duration</td><td>500</td><td>Integer</td><td></td></tr>
</table>

### InfiltrateForSupportPower
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Proxy</td><td><em>(required)</em></td><td>String</td><td></td></tr>
</table>

### Infiltrates
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Types</td><td></td><td>Set of String</td><td></td></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
<tr><td>ValidStances</td><td>Enemy, Neutral</td><td>Stance</td><td>What diplomatic stances can be infiltrated by this actor. </td></tr>
<tr><td>EnterBehaviour</td><td>Dispose</td><td>EnterBehaviour</td><td>Behaviour when entering the structure. Possible values are Exit, Suicide, Dispose. </td></tr>
<tr><td>Notification</td><td>BuildingInfiltrated</td><td>String</td><td>Notification to play when a building is infiltrated. </td></tr>
<tr><td>PlayerExperience</td><td>0</td><td>Integer</td><td>Experience to grant to the infiltrating player. </td></tr>
</table>

### MadTank
Requires traits: [`Explodes`](#explodes), [`WithFacingSpriteBody`](#withfacingspritebody).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ThumpSequence</td><td>piston</td><td>String</td><td></td></tr>
<tr><td>ThumpInterval</td><td>8</td><td>Integer</td><td></td></tr>
<tr><td>ThumpDamageWeapon</td><td>MADTankThump</td><td>String</td><td></td></tr>
<tr><td>ThumpShakeIntensity</td><td>3</td><td>Integer</td><td></td></tr>
<tr><td>ThumpShakeMultiplier</td><td>1,0</td><td>2D Real Number</td><td></td></tr>
<tr><td>ThumpShakeTime</td><td>10</td><td>Integer</td><td></td></tr>
<tr><td>ChargeDelay</td><td>96</td><td>Integer</td><td>Measured in ticks. </td></tr>
<tr><td>ChargeSound</td><td>madchrg2.aud</td><td>String</td><td></td></tr>
<tr><td>DetonationDelay</td><td>42</td><td>Integer</td><td>Measured in ticks. </td></tr>
<tr><td>DetonationSound</td><td>madexplo.aud</td><td>String</td><td></td></tr>
<tr><td>DetonationWeapon</td><td>MADTankDetonate</td><td>String</td><td></td></tr>
<tr><td>DriverActor</td><td>e1</td><td>String</td><td></td></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
</table>

### Mine
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>CrushClasses</td><td></td><td>Set of String</td><td></td></tr>
<tr><td>AvoidFriendly</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>DetonateClasses</td><td></td><td>Set of String</td><td></td></tr>
</table>

### MineImmune
Tag trait for stuff that should not trigger mines.

### Minelayer
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Mine</td><td>minv</td><td>String</td><td></td></tr>
<tr><td>RearmBuildings</td><td>fix</td><td>Set of String</td><td></td></tr>
<tr><td>AmmoPoolName</td><td>primary</td><td>String</td><td></td></tr>
<tr><td>MinefieldDepth</td><td>1c512</td><td>1D World Distance</td><td></td></tr>
</table>

### ChronoshiftPaletteEffect
Apply palette full screen rotations during chronoshifts. Add this to the world actor.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ChronoEffectLength</td><td>60</td><td>Integer</td><td>Measured in ticks. </td></tr>
</table>

### LightPaletteRotator
Palette effect used for blinking "animations" on actors.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ExcludePalettes</td><td></td><td>Set of String</td><td></td></tr>
</table>

### PortableChrono
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ChargeDelay</td><td>500</td><td>Integer</td><td>Cooldown in ticks until the unit can teleport. </td></tr>
<tr><td>HasDistanceLimit</td><td>True</td><td>Boolean</td><td>Can the unit teleport only a certain distance? </td></tr>
<tr><td>MaxDistance</td><td>12</td><td>Integer</td><td>The maximum distance in cells this unit can teleport (only used if HasDistanceLimit = true). </td></tr>
<tr><td>ChronoshiftSound</td><td>chrotnk1.aud</td><td>String</td><td>Sound to play when teleporting. </td></tr>
<tr><td>DeployCursor</td><td>deploy</td><td>String</td><td>Cursor to display when able to deploy the actor. </td></tr>
<tr><td>DeployBlockedCursor</td><td>deploy-blocked</td><td>String</td><td>Cursor to display when unable to deploy the actor. </td></tr>
<tr><td>TargetCursor</td><td>chrono-target</td><td>String</td><td>Cursor to display when targeting a teleport location. </td></tr>
<tr><td>TargetBlockedCursor</td><td>move-blocked</td><td>String</td><td>Cursor to display when the targeted location is blocked. </td></tr>
<tr><td>Voice</td><td>Action</td><td>String</td><td></td></tr>
</table>

### RenderJammerCircle

### RenderShroudCircle

### ChronoshiftPower
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Range</td><td>1</td><td>Integer</td><td>Target actor selection radius in cells. </td></tr>
<tr><td>Duration</td><td>30</td><td>Integer</td><td>Seconds until returning after teleportation. </td></tr>
<tr><td>TargetOverlayPalette</td><td>terrain</td><td>String</td><td></td></tr>
<tr><td>OverlaySpriteGroup</td><td>overlay</td><td>String</td><td></td></tr>
<tr><td>ValidTileSequencePrefix</td><td>target-valid-</td><td>String</td><td></td></tr>
<tr><td>InvalidTileSequence</td><td>target-invalid</td><td>String</td><td></td></tr>
<tr><td>SourceTileSequence</td><td>target-select</td><td>String</td><td></td></tr>
<tr><td>KillCargo</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>SelectionCursor</td><td>chrono-select</td><td>String</td><td>Cursor sequence to use when selecting targets for the chronoshift. </td></tr>
<tr><td>TargetCursor</td><td>chrono-target</td><td>String</td><td>Cursor sequence to use when targeting an area for the chronoshift. </td></tr>
<tr><td>TargetBlockedCursor</td><td>move-blocked</td><td>String</td><td>Cursor sequence to use when the targeted area is blocked. </td></tr>
<tr><td>ChargeTime</td><td>0</td><td>Integer</td><td>Measured in seconds. </td></tr>
<tr><td>Icon</td><td></td><td>String</td><td></td></tr>
<tr><td>Description</td><td></td><td>String</td><td></td></tr>
<tr><td>LongDesc</td><td></td><td>String</td><td></td></tr>
<tr><td>AllowMultiple</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>OneShot</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>Cursor</td><td>ability</td><td>String</td><td>Cursor to display for using this support power. </td></tr>
<tr><td>StartFullyCharged</td><td>False</td><td>Boolean</td><td>If set to true, the support power will be fully charged when it becomes available. Normal rules apply for subsequent charges. </td></tr>
<tr><td>Prerequisites</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>BeginChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>BeginChargeSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSound</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSound</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSound</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSound</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>DisplayTimerStances</td><td>None</td><td>Stance</td><td>Defines to which players the timer is shown. </td></tr>
<tr><td>IconPalette</td><td>chrome</td><td>String</td><td>Palette used for the icon. </td></tr>
<tr><td>DisplayBeacon</td><td>False</td><td>Boolean</td><td>Beacons are only supported on the Airstrike, Paratroopers, and Nuke powers </td></tr>
<tr><td>BeaconPaletteIsPlayerPalette</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>BeaconPalette</td><td>player</td><td>String</td><td></td></tr>
<tr><td>BeaconImage</td><td>beacon</td><td>String</td><td></td></tr>
<tr><td>BeaconPoster</td><td></td><td>String</td><td></td></tr>
<tr><td>BeaconPosterPalette</td><td>chrome</td><td>String</td><td></td></tr>
<tr><td>ClockSequence</td><td>clock</td><td>String</td><td></td></tr>
<tr><td>ArrowSequence</td><td>arrow</td><td>String</td><td></td></tr>
<tr><td>CircleSequence</td><td>circles</td><td>String</td><td></td></tr>
<tr><td>DisplayRadarPing</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>RadarPingDuration</td><td>125</td><td>Integer</td><td>Measured in ticks. </td></tr>
<tr><td>OrderName</td><td>ChronoshiftPowerInfoOrder</td><td>String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### GpsPower
Requires `GpsWatcher` on the player actor.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>RevealDelay</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>DoorImage</td><td>atek</td><td>String</td><td></td></tr>
<tr><td>DoorSequence</td><td>active</td><td>String</td><td></td></tr>
<tr><td>DoorPalette</td><td>player</td><td>String</td><td>Palette to use for rendering the launch animation </td></tr>
<tr><td>DoorPaletteIsPlayerPalette</td><td>True</td><td>Boolean</td><td>Custom palette is a player palette BaseName </td></tr>
<tr><td>SatelliteImage</td><td>sputnik</td><td>String</td><td></td></tr>
<tr><td>SatelliteSequence</td><td>idle</td><td>String</td><td></td></tr>
<tr><td>SatellitePalette</td><td>player</td><td>String</td><td>Palette to use for rendering the satellite projectile </td></tr>
<tr><td>SatellitePaletteIsPlayerPalette</td><td>True</td><td>Boolean</td><td>Custom palette is a player palette BaseName </td></tr>
<tr><td>RequiresActiveRadar</td><td>True</td><td>Boolean</td><td>Requires an actor with an online `ProvidesRadar` to show GPS dots. </td></tr>
<tr><td>ChargeTime</td><td>0</td><td>Integer</td><td>Measured in seconds. </td></tr>
<tr><td>Icon</td><td></td><td>String</td><td></td></tr>
<tr><td>Description</td><td></td><td>String</td><td></td></tr>
<tr><td>LongDesc</td><td></td><td>String</td><td></td></tr>
<tr><td>AllowMultiple</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>OneShot</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>Cursor</td><td>ability</td><td>String</td><td>Cursor to display for using this support power. </td></tr>
<tr><td>StartFullyCharged</td><td>False</td><td>Boolean</td><td>If set to true, the support power will be fully charged when it becomes available. Normal rules apply for subsequent charges. </td></tr>
<tr><td>Prerequisites</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>BeginChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>BeginChargeSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSound</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSound</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSound</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSound</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>DisplayTimerStances</td><td>None</td><td>Stance</td><td>Defines to which players the timer is shown. </td></tr>
<tr><td>IconPalette</td><td>chrome</td><td>String</td><td>Palette used for the icon. </td></tr>
<tr><td>DisplayBeacon</td><td>False</td><td>Boolean</td><td>Beacons are only supported on the Airstrike, Paratroopers, and Nuke powers </td></tr>
<tr><td>BeaconPaletteIsPlayerPalette</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>BeaconPalette</td><td>player</td><td>String</td><td></td></tr>
<tr><td>BeaconImage</td><td>beacon</td><td>String</td><td></td></tr>
<tr><td>BeaconPoster</td><td></td><td>String</td><td></td></tr>
<tr><td>BeaconPosterPalette</td><td>chrome</td><td>String</td><td></td></tr>
<tr><td>ClockSequence</td><td>clock</td><td>String</td><td></td></tr>
<tr><td>ArrowSequence</td><td>arrow</td><td>String</td><td></td></tr>
<tr><td>CircleSequence</td><td>circles</td><td>String</td><td></td></tr>
<tr><td>DisplayRadarPing</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>RadarPingDuration</td><td>125</td><td>Integer</td><td>Measured in ticks. </td></tr>
<tr><td>OrderName</td><td>GpsPowerInfoOrder</td><td>String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### ParatroopersPower
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>UnitType</td><td>badr</td><td>String</td><td></td></tr>
<tr><td>SquadSize</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>SquadOffset</td><td>-1536,1536,0</td><td>3D World Vector</td><td></td></tr>
<tr><td>QuantizedFacings</td><td>32</td><td>Integer</td><td>Number of facings that the delivery aircraft may approach from. </td></tr>
<tr><td>Cordon</td><td>5c0</td><td>1D World Distance</td><td>Spawn and remove the plane this far outside the map. </td></tr>
<tr><td>DropItems</td><td></td><td>Multiple String</td><td>Troops to be delivered.  They will be distributed between the planes if SquadSize > 1. </td></tr>
<tr><td>AllowImpassableCells</td><td>False</td><td>Boolean</td><td>Risks stuck units when they don't have the Paratrooper trait. </td></tr>
<tr><td>CameraActor</td><td></td><td>String</td><td>Actor to spawn when the paradrop starts. </td></tr>
<tr><td>CameraRemoveDelay</td><td>85</td><td>Integer</td><td>Amount of time (in ticks) to keep the camera alive while the passengers drop. </td></tr>
<tr><td>BeaconDistanceOffset</td><td>4c0</td><td>1D World Distance</td><td>Weapon range offset to apply during the beacon clock calculation. </td></tr>
<tr><td>ChargeTime</td><td>0</td><td>Integer</td><td>Measured in seconds. </td></tr>
<tr><td>Icon</td><td></td><td>String</td><td></td></tr>
<tr><td>Description</td><td></td><td>String</td><td></td></tr>
<tr><td>LongDesc</td><td></td><td>String</td><td></td></tr>
<tr><td>AllowMultiple</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>OneShot</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>Cursor</td><td>ability</td><td>String</td><td>Cursor to display for using this support power. </td></tr>
<tr><td>StartFullyCharged</td><td>False</td><td>Boolean</td><td>If set to true, the support power will be fully charged when it becomes available. Normal rules apply for subsequent charges. </td></tr>
<tr><td>Prerequisites</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>BeginChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>BeginChargeSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSound</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSound</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSound</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSound</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>DisplayTimerStances</td><td>None</td><td>Stance</td><td>Defines to which players the timer is shown. </td></tr>
<tr><td>IconPalette</td><td>chrome</td><td>String</td><td>Palette used for the icon. </td></tr>
<tr><td>DisplayBeacon</td><td>False</td><td>Boolean</td><td>Beacons are only supported on the Airstrike, Paratroopers, and Nuke powers </td></tr>
<tr><td>BeaconPaletteIsPlayerPalette</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>BeaconPalette</td><td>player</td><td>String</td><td></td></tr>
<tr><td>BeaconImage</td><td>beacon</td><td>String</td><td></td></tr>
<tr><td>BeaconPoster</td><td></td><td>String</td><td></td></tr>
<tr><td>BeaconPosterPalette</td><td>chrome</td><td>String</td><td></td></tr>
<tr><td>ClockSequence</td><td>clock</td><td>String</td><td></td></tr>
<tr><td>ArrowSequence</td><td>arrow</td><td>String</td><td></td></tr>
<tr><td>CircleSequence</td><td>circles</td><td>String</td><td></td></tr>
<tr><td>DisplayRadarPing</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>RadarPingDuration</td><td>125</td><td>Integer</td><td>Measured in ticks. </td></tr>
<tr><td>OrderName</td><td>ParatroopersPowerInfoOrder</td><td>String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

## OpenRA.Mods.RA.Traits.Render

### WithDisguisingInfantryBody
Requires traits: [`Disguise`](#disguise), [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>MinIdleDelay</td><td>30</td><td>Integer</td><td></td></tr>
<tr><td>MaxIdleDelay</td><td>110</td><td>Integer</td><td></td></tr>
<tr><td>MoveSequence</td><td>run</td><td>String</td><td></td></tr>
<tr><td>AttackSequence</td><td></td><td>String</td><td></td></tr>
<tr><td>IdleSequences</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>StandSequences</td><td>stand</td><td>Multiple String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### WithLandingCraftAnimation
Requires traits: [`Cargo`](#cargo), [`WithSpriteBody`](#withspritebody).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>OpenTerrainTypes</td><td>Clear</td><td>Set of String</td><td></td></tr>
<tr><td>OpenSequence</td><td>open</td><td>String</td><td></td></tr>
<tr><td>CloseSequence</td><td>close</td><td>String</td><td></td></tr>
<tr><td>UnloadSequence</td><td>unload</td><td>String</td><td></td></tr>
</table>

## OpenRA.Mods.TS.Traits

### PlaceSimpleBeacon
A beacon that consists of a single sprite that can be animated.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Duration</td><td>750</td><td>Integer</td><td></td></tr>
<tr><td>NotificationType</td><td>Sounds</td><td>String</td><td></td></tr>
<tr><td>Notification</td><td>Beacon</td><td>String</td><td></td></tr>
<tr><td>IsPlayerPalette</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>Palette</td><td>effect</td><td>String</td><td></td></tr>
<tr><td>BeaconImage</td><td>beacon</td><td>String</td><td></td></tr>
<tr><td>BeaconSequence</td><td>idle</td><td>String</td><td></td></tr>
</table>

### LowBridge
Bridge actor that can't be passed underneath.

Requires trait: [`Building`](#building).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>TerrainType</td><td>Road</td><td>String</td><td></td></tr>
</table>

### TiberianSunRefinery
Requires trait: [`WithSpriteBody`](#withspritebody).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>DockAngle</td><td>0</td><td>Integer</td><td>Actual harvester facing when docking, 0-255 counter-clock-wise. </td></tr>
<tr><td>DockOffset</td><td>0,0</td><td>2D Cell Vector</td><td>Docking cell relative to top-left cell. </td></tr>
<tr><td>IsDragRequired</td><td>False</td><td>Boolean</td><td>Does the refinery require the harvester to be dragged in? </td></tr>
<tr><td>DragOffset</td><td>0,0,0</td><td>3D World Vector</td><td>Vector by which the harvester will be dragged when docking. </td></tr>
<tr><td>DragLength</td><td>0</td><td>Integer</td><td>In how many steps to perform the dragging? </td></tr>
<tr><td>DiscardExcessResources</td><td>False</td><td>Boolean</td><td>Discard resources once silo capacity has been reached. </td></tr>
<tr><td>ShowTicks</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>TickLifetime</td><td>30</td><td>Integer</td><td></td></tr>
<tr><td>TickVelocity</td><td>2</td><td>Integer</td><td></td></tr>
<tr><td>TickRate</td><td>10</td><td>Integer</td><td></td></tr>
</table>

### AttackOrderPower
Requires trait: [`AttackBase`](#attackbase).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>ChargeTime</td><td>0</td><td>Integer</td><td>Measured in seconds. </td></tr>
<tr><td>Icon</td><td></td><td>String</td><td></td></tr>
<tr><td>Description</td><td></td><td>String</td><td></td></tr>
<tr><td>LongDesc</td><td></td><td>String</td><td></td></tr>
<tr><td>AllowMultiple</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>OneShot</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>Cursor</td><td>ability</td><td>String</td><td>Cursor to display for using this support power. </td></tr>
<tr><td>StartFullyCharged</td><td>False</td><td>Boolean</td><td>If set to true, the support power will be fully charged when it becomes available. Normal rules apply for subsequent charges. </td></tr>
<tr><td>Prerequisites</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>BeginChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>BeginChargeSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSound</td><td></td><td>String</td><td></td></tr>
<tr><td>EndChargeSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSound</td><td></td><td>String</td><td></td></tr>
<tr><td>SelectTargetSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSound</td><td></td><td>String</td><td></td></tr>
<tr><td>InsufficientPowerSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSound</td><td></td><td>String</td><td></td></tr>
<tr><td>LaunchSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSound</td><td></td><td>String</td><td></td></tr>
<tr><td>IncomingSpeechNotification</td><td></td><td>String</td><td></td></tr>
<tr><td>DisplayTimerStances</td><td>None</td><td>Stance</td><td>Defines to which players the timer is shown. </td></tr>
<tr><td>IconPalette</td><td>chrome</td><td>String</td><td>Palette used for the icon. </td></tr>
<tr><td>DisplayBeacon</td><td>False</td><td>Boolean</td><td>Beacons are only supported on the Airstrike, Paratroopers, and Nuke powers </td></tr>
<tr><td>BeaconPaletteIsPlayerPalette</td><td>True</td><td>Boolean</td><td></td></tr>
<tr><td>BeaconPalette</td><td>player</td><td>String</td><td></td></tr>
<tr><td>BeaconImage</td><td>beacon</td><td>String</td><td></td></tr>
<tr><td>BeaconPoster</td><td></td><td>String</td><td></td></tr>
<tr><td>BeaconPosterPalette</td><td>chrome</td><td>String</td><td></td></tr>
<tr><td>ClockSequence</td><td>clock</td><td>String</td><td></td></tr>
<tr><td>ArrowSequence</td><td>arrow</td><td>String</td><td></td></tr>
<tr><td>CircleSequence</td><td>circles</td><td>String</td><td></td></tr>
<tr><td>DisplayRadarPing</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>RadarPingDuration</td><td>125</td><td>Integer</td><td>Measured in ticks. </td></tr>
<tr><td>OrderName</td><td>AttackOrderPowerInfoOrder</td><td>String</td><td></td></tr>
<tr><td>UpgradeTypes</td><td></td><td>Set of String</td><td>The upgrade types which can enable or disable this trait. </td></tr>
<tr><td>UpgradeMinEnabledLevel</td><td>0</td><td>Integer</td><td>The minimum upgrade level at which this trait is enabled. Defaults to 0 (enabled by default). </td></tr>
<tr><td>UpgradeMaxEnabledLevel</td><td>2147483647</td><td>Integer</td><td>The maximum upgrade level at which the trait is enabled. Defaults to UpgradeMaxAcceptedLevel (enabled for all levels greater than UpgradeMinEnabledLevel). Set this to a value smaller than UpgradeMaxAcceptedLevel to disable the trait at higher levels. Use UpgradeMaxAcceptedLevel: 2 (1 more) to be able to extend upgrade time. </td></tr>
<tr><td>UpgradeMaxAcceptedLevel</td><td>1</td><td>Integer</td><td>The maximum upgrade level that this trait will accept. </td></tr>
</table>

### TSShroudPalette
Adds the hard-coded shroud palette to the game
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td><em>(required)</em></td><td>String</td><td>Internal palette name </td></tr>
</table>

## OpenRA.Mods.TS.Traits.Render

### WithDockingOverlay
Rendered on the refinery when a voxel harvester is docking and undocking.

Requires traits: [`BodyOrientation`](#bodyorientation), [`RenderSprites`](#rendersprites).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>unload-overlay</td><td>String</td><td>Sequence name to use </td></tr>
<tr><td>Offset</td><td>0,0,0</td><td>3D World Vector</td><td>Position relative to body </td></tr>
<tr><td>Palette</td><td></td><td>String</td><td>Custom palette name </td></tr>
<tr><td>IsPlayerPalette</td><td>False</td><td>Boolean</td><td>Custom palette is a player palette BaseName </td></tr>
</table>

### WithPermanentInjury
Change the sprite after a certain amount of damage is taken, even when the hitpoints are regenerated.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>TriggeringDamageStage</td><td>Critical</td><td>DamageState</td><td></td></tr>
<tr><td>InjuredSequencePrefix</td><td>crippled-</td><td>String</td><td></td></tr>
</table>

### WithVoxelUnloadBody
Requires trait: [`RenderVoxels`](#rendervoxels).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>UnloadSequence</td><td>unload</td><td>String</td><td>Voxel sequence name to use when docked to a refinery. </td></tr>
<tr><td>IdleSequence</td><td>idle</td><td>String</td><td>Voxel sequence name to use when undocked from a refinery. </td></tr>
</table>

### WithVoxelWalkerBody
Requires trait: [`RenderVoxels`](#rendervoxels).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>TickRate</td><td>5</td><td>Integer</td><td></td></tr>
</table>

## OpenRA.Traits

### DebugPauseState
Checks for pause related desyncs. Attach this to the world actor.

### DeveloperMode
Attach this to the player actor.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Enabled</td><td>False</td><td>Boolean</td><td>Default value of the developer mode checkbox in the lobby. </td></tr>
<tr><td>Locked</td><td>False</td><td>Boolean</td><td>Prevent the developer mode state from being changed in the lobby. </td></tr>
<tr><td>Cash</td><td>20000</td><td>Integer</td><td>Default cash bonus granted by the give cash cheat. </td></tr>
<tr><td>ResourceGrowth</td><td>100</td><td>Integer</td><td>Growth steps triggered by the grow resources button. </td></tr>
<tr><td>FastBuild</td><td>False</td><td>Boolean</td><td>Enable the fast build cheat by default. </td></tr>
<tr><td>FastCharge</td><td>False</td><td>Boolean</td><td>Enable the fast support powers cheat by default. </td></tr>
<tr><td>DisableShroud</td><td>False</td><td>Boolean</td><td>Enable the disable visibility cheat by default. </td></tr>
<tr><td>UnlimitedPower</td><td>False</td><td>Boolean</td><td>Enable the unlimited power cheat by default. </td></tr>
<tr><td>BuildAnywhere</td><td>False</td><td>Boolean</td><td>Enable the build anywhere cheat by default. </td></tr>
<tr><td>PathDebug</td><td>False</td><td>Boolean</td><td>Enable the path debug overlay by default. </td></tr>
<tr><td>ShowCombatGeometry</td><td>False</td><td>Boolean</td><td>Enable the combat geometry overlay by default. </td></tr>
<tr><td>ShowDebugGeometry</td><td>False</td><td>Boolean</td><td>Enable the debug geometry overlay by default. </td></tr>
<tr><td>ShowDepthPreview</td><td>False</td><td>Boolean</td><td>Enable the depth buffer overlay by default. </td></tr>
<tr><td>ShowActorTags</td><td>False</td><td>Boolean</td><td>Enable the actor tags overlay by default. </td></tr>
</table>

### FixedColorPalette
Add this to the World actor definition.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Base</td><td>terrain</td><td>String</td><td>The name of the palette to base off. </td></tr>
<tr><td>Name</td><td>resources</td><td>String</td><td>The name of the resulting palette </td></tr>
<tr><td>RemapIndex</td><td></td><td>Multiple Integer</td><td>Remap these indices to pre-defined colors. </td></tr>
<tr><td>Color</td><td>00000000</td><td>Color</td><td>The fixed color to remap. </td></tr>
<tr><td>Ramp</td><td>0.05</td><td>Real Number</td><td>Luminosity range to span. </td></tr>
<tr><td>AllowModifiers</td><td>True</td><td>Boolean</td><td>Allow palette modifiers to change the palette. </td></tr>
</table>

### FrozenActorLayer
Required for FrozenUnderFog to work. Attach this to the player actor.

Requires trait: [`Shroud`](#shroud).
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>BinSize</td><td>10</td><td>Integer</td><td>Size of partition bins (cells) </td></tr>
</table>

### IndexedPlayerPalette
Define a player palette by swapping palette indices.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>BasePalette</td><td></td><td>String</td><td>The name of the palette to base off. </td></tr>
<tr><td>BaseName</td><td>player</td><td>String</td><td>The prefix for the resulting player palettes </td></tr>
<tr><td>RemapIndex</td><td></td><td>Multiple Integer</td><td>Remap these indices to player colors. </td></tr>
<tr><td>AllowModifiers</td><td>True</td><td>Boolean</td><td>Allow palette modifiers to change the palette. </td></tr>
<tr><td>PlayerIndex</td><td></td><td>Dictionary<String,Multiple Integer></td><td></td></tr>
</table>

### PlayerColorPalette
Add this to the Player actor definition.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>BasePalette</td><td></td><td>String</td><td>The name of the palette to base off. </td></tr>
<tr><td>BaseName</td><td>player</td><td>String</td><td>The prefix for the resulting player palettes </td></tr>
<tr><td>RemapIndex</td><td></td><td>Multiple Integer</td><td>Remap these indices to player colors. </td></tr>
<tr><td>Ramp</td><td>0.05</td><td>Real Number</td><td>Luminosity range to span. </td></tr>
<tr><td>AllowModifiers</td><td>True</td><td>Boolean</td><td>Allow palette modifiers to change the palette. </td></tr>
</table>

### PlayerHighlightPalette
Add this to the Player actor definition.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>BaseName</td><td>highlight</td><td>String</td><td>The prefix for the resulting player palettes </td></tr>
</table>

### PlayerResources
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>SelectableCash</td><td>2500, 5000, 10000, 20000</td><td>Multiple Integer</td><td>Starting cash options that are available in the lobby options. </td></tr>
<tr><td>DefaultCash</td><td>5000</td><td>Integer</td><td>Default starting cash option: should be one of the SelectableCash options. </td></tr>
<tr><td>DefaultCashLocked</td><td>False</td><td>Boolean</td><td>Force the DefaultCash option by disabling changes in the lobby. </td></tr>
<tr><td>InsufficientFundsNotification</td><td></td><td>String</td><td>Speech notification to play when the player does not have any funds. </td></tr>
<tr><td>InsufficientFundsNotificationDelay</td><td>750</td><td>Integer</td><td>Delay (in ticks) during which warnings will be muted. </td></tr>
</table>

### Selectable
This actor is selectable. Defines bounds of selectable area, selection class and selection priority.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Priority</td><td>10</td><td>Integer</td><td></td></tr>
<tr><td>Bounds</td><td></td><td>Multiple Integer</td><td>Bounds for the selectable area. </td></tr>
<tr><td>Class</td><td></td><td>String</td><td>All units having the same selection class specified will be selected with select-by-type commands (e.g. double-click). Defaults to the actor name when not defined or inherited. </td></tr>
<tr><td>Voice</td><td>Select</td><td>String</td><td></td></tr>
</table>

### ActorMap
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>BinSize</td><td>10</td><td>Integer</td><td>Size of partition bins (cells) </td></tr>
</table>

### Faction
Attach this to the `World` actor.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Name</td><td></td><td>String</td><td>This is the name exposed to the players. </td></tr>
<tr><td>InternalName</td><td></td><td>String</td><td>This is the internal name for owner checks. </td></tr>
<tr><td>RandomFactionMembers</td><td></td><td>Set of String</td><td>Pick a random faction as the player's faction out of this list. </td></tr>
<tr><td>Side</td><td></td><td>String</td><td>The side that the faction belongs to. For example, England belongs to the 'Allies' side. </td></tr>
<tr><td>Description</td><td></td><td>String</td><td></td></tr>
<tr><td>Selectable</td><td>True</td><td>Boolean</td><td></td></tr>
</table>

### ResourceType
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>Sequence</td><td>resources</td><td>String</td><td></td></tr>
<tr><td>Variants</td><td></td><td>Multiple String</td><td></td></tr>
<tr><td>Palette</td><td>terrain</td><td>String</td><td></td></tr>
<tr><td>ResourceType</td><td>1</td><td>Integer</td><td></td></tr>
<tr><td>ValuePerUnit</td><td>0</td><td>Integer</td><td></td></tr>
<tr><td>MaxDensity</td><td>10</td><td>Integer</td><td></td></tr>
<tr><td>Name</td><td></td><td>String</td><td></td></tr>
<tr><td>TerrainType</td><td>Ore</td><td>String</td><td></td></tr>
<tr><td>AllowedTerrainTypes</td><td></td><td>Set of String</td><td></td></tr>
<tr><td>AllowUnderActors</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>AllowUnderBuildings</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>AllowOnRamps</td><td>False</td><td>Boolean</td><td></td></tr>
<tr><td>PipColor</td><td>Yellow</td><td>PipType</td><td></td></tr>
</table>

### ScreenMap
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>BinSize</td><td>250</td><td>Integer</td><td>Size of partition bins (world pixels) </td></tr>
</table>

### ScreenShaker
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>MinMultiplier</td><td>-3,-3</td><td>2D Real Number</td><td></td></tr>
<tr><td>MaxMultiplier</td><td>3,3</td><td>2D Real Number</td><td></td></tr>
</table>

### Shroud
Required for shroud and fog visibility checks. Add this to the player actor.
<table>
<tr><th>Property</th><th>Default Value</th><th>Type</th><th>Description</th></tr>
<tr><td>FogEnabled</td><td>True</td><td>Boolean</td><td>Default value of the fog checkbox in the lobby. </td></tr>
<tr><td>FogLocked</td><td>False</td><td>Boolean</td><td>Prevent the fog enabled state from being changed in the lobby. </td></tr>
<tr><td>ExploredMapEnabled</td><td>False</td><td>Boolean</td><td>Default value of the explore map checkbox in the lobby. </td></tr>
<tr><td>ExploredMapLocked</td><td>False</td><td>Boolean</td><td>Prevent the explore map enabled state from being changed in the lobby. </td></tr>
</table>
