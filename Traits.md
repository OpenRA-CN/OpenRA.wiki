## Documentation
This documentation is aimed at modders and contributers of OpenRA. Please do not edit it directly, but add new `[Desc("String")]` tags to the source code. This file has been automatically generated on 20.03.2013 17:41:39.

```yaml


	EditorAppearance: # Trait documentation is missing.
		RelativeToTopLeft: False  # Type: Boolean, No description provided.
		UseTerrainPalette: False  # Type: Boolean, No description provided.
	Selectable: # Trait documentation is missing.
		Priority: 10  # Type: Int32, No description provided.
		Bounds:   # Type: Int32[], No description provided.
		Voice:   # Type: String, No description provided.
	PlayerColorPalette: # Trait documentation is missing.
		BasePalette:   # Type: String, No description provided.
		BaseName: player  # Type: String, No description provided.
		RemapIndex:   # Type: Int32[], No description provided.
		AllowModifiers: True  # Type: Boolean, No description provided.
	ResourceLayer: # Trait documentation is missing.
	SpatialBins: # Trait documentation is missing.
		BinSize: 8  # Type: Int32, No description provided.
	ResourceType: # Trait documentation is missing.
		SpriteNames:   # Type: String[], No description provided.
		Palette: terrain  # Type: String, No description provided.
		ResourceType: 1  # Type: Int32, No description provided.
		ValuePerUnit: 0  # Type: Int32, No description provided.
		Name:   # Type: String, No description provided.
		TerrainType: Ore  # Type: String, No description provided.
		AllowedTerrainTypes:   # Type: String[], No description provided.
		AllowUnderActors: False  # Type: Boolean, No description provided.
		Sprites:   # Type: Sprite[][], No description provided.
		PaletteRef:   # Type: PaletteReference, No description provided.
		PipColor: Yellow  # Type: PipType, No description provided.
	ScreenShaker: # Trait documentation is missing.
	Fog: # Trait documentation is missing.
	Country: # Trait documentation is missing.
		Name:   # Type: String, No description provided.
		Race:   # Type: String, No description provided.
		Selectable: True  # Type: Boolean, No description provided.
	Shroud: # Trait documentation is missing.
	CreatesShroud: # Trait documentation is missing.
		Range: 0  # Type: Int32, No description provided.
	DrawLineToTarget: # Trait documentation is missing.
		Ticks: 60  # Type: Int32, No description provided.
	RenderSimple: # Trait documentation is missing.
		Image:   # Type: String, No description provided.
		Palette:   # Type: String, No description provided.
		PlayerPalette: player  # Type: String, No description provided.
		Scale: 1  # Type: Single, No description provided.
	EditorTilesetFilter: # Trait documentation is missing.
		RequireTilesets:   # Type: String[], No description provided.
		ExcludeTilesets:   # Type: String[], No description provided.
	RevealsShroud: # Trait documentation is missing.
		Range: 0  # Type: Int32, No description provided.
	Waypoint: # Trait documentation is missing.
	Health: # Trait documentation is missing.
		HP: 0  # Type: Int32, No description provided.
		Radius: 10  # Type: Single, No description provided.
	Armor: # Trait documentation is missing.
		Type:   # Type: String, No description provided.
	SelectionDecorations: # Trait documentation is missing.
	PlayerResources: # Trait documentation is missing.
		InitialCash: 10000  # Type: Int32, No description provided.
		InitialOre: 0  # Type: Int32, No description provided.
		AdviceInterval: 250  # Type: Int32, No description provided.
	DebugResourceCash: # Trait documentation is missing.
	DebugResourceOre: # Trait documentation is missing.
	DebugResourceOreCapacity: # Trait documentation is missing.
	DeveloperMode: # Trait documentation is missing.
		Cash: 20000  # Type: Int32, No description provided.
		FastBuild: False  # Type: Boolean, No description provided.
		FastCharge: False  # Type: Boolean, No description provided.
		DisableShroud: False  # Type: Boolean, No description provided.
		PathDebug: False  # Type: Boolean, No description provided.
		UnlimitedPower: False  # Type: Boolean, No description provided.
		BuildAnywhere: False  # Type: Boolean, No description provided.
	ValidateOrder: # Trait documentation is missing.
	CaptureNotification: # Trait documentation is missing.
		Race:   # Type: String, No description provided.
		Notification:   # Type: String, No description provided.
	HackyAI: # Trait documentation is missing.
		Name: Unnamed Bot  # Type: String, No description provided.
		SquadSize: 8  # Type: Int32, No description provided.
		AssignRolesInterval: 20  # Type: Int32, No description provided.
		RushInterval: 600  # Type: Int32, No description provided.
		AttackForceInterval: 30  # Type: Int32, No description provided.
		RallypointTestBuilding: fact  # Type: String, No description provided.
		UnitQueues: Vehicle,Infantry,Plane,Ship,Aircraft  # Type: String[], No description provided.
		ShouldRepairBuildings: True  # Type: Boolean, No description provided.
		UnitsToBuild:   # Type: Dictionary<String,Single>, No description provided.
		BuildingFractions:   # Type: Dictionary<String,Single>, No description provided.
		UnitsCommonNames:   # Type: Dictionary<String,String[]>, No description provided.
		BuildingCommonNames:   # Type: Dictionary<String,String[]>, No description provided.
		BuildingLimits:   # Type: Dictionary<String,Int32>, No description provided.
	AcceptsSupplies: # Trait documentation is missing.
	ActorLostNotification: # Trait documentation is missing.
		Race:   # Type: String, No description provided.
		Notification:   # Type: String, No description provided.
		NotifyAll: False  # Type: Boolean, No description provided.
	DebugAircraftFacing: # Trait documentation is missing.
	DebugAircraftSubPxX: # Trait documentation is missing.
	DebugAircraftSubPxY: # Trait documentation is missing.
	DebugAircraftAltitude: # Trait documentation is missing.
	Aircraft: # Trait documentation is missing.
		CruiseAltitude: 30  # Type: Int32, No description provided.
		RepairBuildings: fix  # Type: String[], No description provided.
		RearmBuildings: hpad,afld  # Type: String[], No description provided.
		InitialFacing: 128  # Type: Int32, No description provided.
		ROT: 255  # Type: Int32, No description provided.
		Speed: 1  # Type: Int32, No description provided.
		LandableTerrainTypes:   # Type: String[], No description provided.
	AttackHeli: # Trait documentation is missing.
		FacingTolerance: 1  # Type: Int32, No description provided.
		PrimaryWeapon:   # Type: String, No description provided.
		SecondaryWeapon:   # Type: String, No description provided.
		PrimaryRecoil: 0  # Type: Int32, No description provided.
		SecondaryRecoil: 0  # Type: Int32, No description provided.
		PrimaryRecoilRecovery: 0.2  # Type: Single, No description provided.
		SecondaryRecoilRecovery: 0.2  # Type: Single, No description provided.
		PrimaryLocalOffset:   # Type: Int32[], No description provided.
		SecondaryLocalOffset:   # Type: Int32[], No description provided.
		PrimaryOffset: 0,0  # Type: Int32[], No description provided.
		SecondaryOffset:   # Type: Int32[], No description provided.
		FireDelay: 0  # Type: Int32, No description provided.
		AlignIdleTurrets: False  # Type: Boolean, No description provided.
		CanAttackGround: True  # Type: Boolean, No description provided.
		MinimumScanTimeInterval: 30  # Type: Int32, No description provided.
		MaximumScanTimeInterval: 60  # Type: Int32, No description provided.
	AttackPlane: # Trait documentation is missing.
		FacingTolerance: 1  # Type: Int32, No description provided.
		PrimaryWeapon:   # Type: String, No description provided.
		SecondaryWeapon:   # Type: String, No description provided.
		PrimaryRecoil: 0  # Type: Int32, No description provided.
		SecondaryRecoil: 0  # Type: Int32, No description provided.
		PrimaryRecoilRecovery: 0.2  # Type: Single, No description provided.
		SecondaryRecoilRecovery: 0.2  # Type: Single, No description provided.
		PrimaryLocalOffset:   # Type: Int32[], No description provided.
		SecondaryLocalOffset:   # Type: Int32[], No description provided.
		PrimaryOffset: 0,0  # Type: Int32[], No description provided.
		SecondaryOffset:   # Type: Int32[], No description provided.
		FireDelay: 0  # Type: Int32, No description provided.
		AlignIdleTurrets: False  # Type: Boolean, No description provided.
		CanAttackGround: True  # Type: Boolean, No description provided.
		MinimumScanTimeInterval: 30  # Type: Int32, No description provided.
		MaximumScanTimeInterval: 60  # Type: Int32, No description provided.
	EjectOnDeath: # Trait documentation is missing.
		PilotActor: E1  # Type: String, No description provided.
		SuccessRate: 50  # Type: Int32, No description provided.
		ChuteSound: chute1.aud  # Type: String, No description provided.
	FallsToEarth: # Trait documentation is missing.
		Explosion:   # Type: String, No description provided.
		Spins: True  # Type: Boolean, No description provided.
		Moves: False  # Type: Boolean, No description provided.
	Helicopter: # Trait documentation is missing.
		IdealSeparation: 40  # Type: Int32, No description provided.
		LandWhenIdle: True  # Type: Boolean, No description provided.
		MinimalLandAltitude: 0  # Type: Int32, No description provided.
		CruiseAltitude: 30  # Type: Int32, No description provided.
		RepairBuildings: fix  # Type: String[], No description provided.
		RearmBuildings: hpad,afld  # Type: String[], No description provided.
		InitialFacing: 128  # Type: Int32, No description provided.
		ROT: 255  # Type: Int32, No description provided.
		Speed: 1  # Type: Int32, No description provided.
		LandableTerrainTypes:   # Type: String[], No description provided.
	Plane: # Trait documentation is missing.
		CruiseAltitude: 30  # Type: Int32, No description provided.
		RepairBuildings: fix  # Type: String[], No description provided.
		RearmBuildings: hpad,afld  # Type: String[], No description provided.
		InitialFacing: 128  # Type: Int32, No description provided.
		ROT: 255  # Type: Int32, No description provided.
		Speed: 1  # Type: Int32, No description provided.
		LandableTerrainTypes:   # Type: String[], No description provided.
	ReturnOnIdle: # Trait documentation is missing.
	FlyAwayOnIdle: # Trait documentation is missing.
	TargetableAircraft: # Trait documentation is missing.
		GroundedTargetTypes:   # Type: String[], No description provided.
		TargetTypes:   # Type: String[], No description provided.
	AnnounceOnBuild: # Trait documentation is missing.
	AnnounceOnKill: # Trait documentation is missing.
	AppearsOnRadar: # Trait documentation is missing.
		UseLocation: False  # Type: Boolean, No description provided.
	AttackMove: # Trait documentation is missing.
		JustMove: False  # Type: Boolean, No description provided.
	AttackFrontal: # Trait documentation is missing.
		FacingTolerance: 1  # Type: Int32, No description provided.
		PrimaryWeapon:   # Type: String, No description provided.
		SecondaryWeapon:   # Type: String, No description provided.
		PrimaryRecoil: 0  # Type: Int32, No description provided.
		SecondaryRecoil: 0  # Type: Int32, No description provided.
		PrimaryRecoilRecovery: 0.2  # Type: Single, No description provided.
		SecondaryRecoilRecovery: 0.2  # Type: Single, No description provided.
		PrimaryLocalOffset:   # Type: Int32[], No description provided.
		SecondaryLocalOffset:   # Type: Int32[], No description provided.
		PrimaryOffset: 0,0  # Type: Int32[], No description provided.
		SecondaryOffset:   # Type: Int32[], No description provided.
		FireDelay: 0  # Type: Int32, No description provided.
		AlignIdleTurrets: False  # Type: Boolean, No description provided.
		CanAttackGround: True  # Type: Boolean, No description provided.
		MinimumScanTimeInterval: 30  # Type: Int32, No description provided.
		MaximumScanTimeInterval: 60  # Type: Int32, No description provided.
	AttackLeap: # Trait documentation is missing.
		FacingTolerance: 1  # Type: Int32, No description provided.
		PrimaryWeapon:   # Type: String, No description provided.
		SecondaryWeapon:   # Type: String, No description provided.
		PrimaryRecoil: 0  # Type: Int32, No description provided.
		SecondaryRecoil: 0  # Type: Int32, No description provided.
		PrimaryRecoilRecovery: 0.2  # Type: Single, No description provided.
		SecondaryRecoilRecovery: 0.2  # Type: Single, No description provided.
		PrimaryLocalOffset:   # Type: Int32[], No description provided.
		SecondaryLocalOffset:   # Type: Int32[], No description provided.
		PrimaryOffset: 0,0  # Type: Int32[], No description provided.
		SecondaryOffset:   # Type: Int32[], No description provided.
		FireDelay: 0  # Type: Int32, No description provided.
		AlignIdleTurrets: False  # Type: Boolean, No description provided.
		CanAttackGround: True  # Type: Boolean, No description provided.
		MinimumScanTimeInterval: 30  # Type: Int32, No description provided.
		MaximumScanTimeInterval: 60  # Type: Int32, No description provided.
	AttackLoyalty: # Trait documentation is missing.
		FacingTolerance: 1  # Type: Int32, No description provided.
		PrimaryWeapon:   # Type: String, No description provided.
		SecondaryWeapon:   # Type: String, No description provided.
		PrimaryRecoil: 0  # Type: Int32, No description provided.
		SecondaryRecoil: 0  # Type: Int32, No description provided.
		PrimaryRecoilRecovery: 0.2  # Type: Single, No description provided.
		SecondaryRecoilRecovery: 0.2  # Type: Single, No description provided.
		PrimaryLocalOffset:   # Type: Int32[], No description provided.
		SecondaryLocalOffset:   # Type: Int32[], No description provided.
		PrimaryOffset: 0,0  # Type: Int32[], No description provided.
		SecondaryOffset:   # Type: Int32[], No description provided.
		FireDelay: 0  # Type: Int32, No description provided.
		AlignIdleTurrets: False  # Type: Boolean, No description provided.
		CanAttackGround: True  # Type: Boolean, No description provided.
		MinimumScanTimeInterval: 30  # Type: Int32, No description provided.
		MaximumScanTimeInterval: 60  # Type: Int32, No description provided.
	AttackMedic: # Trait documentation is missing.
		FacingTolerance: 1  # Type: Int32, No description provided.
		PrimaryWeapon:   # Type: String, No description provided.
		SecondaryWeapon:   # Type: String, No description provided.
		PrimaryRecoil: 0  # Type: Int32, No description provided.
		SecondaryRecoil: 0  # Type: Int32, No description provided.
		PrimaryRecoilRecovery: 0.2  # Type: Single, No description provided.
		SecondaryRecoilRecovery: 0.2  # Type: Single, No description provided.
		PrimaryLocalOffset:   # Type: Int32[], No description provided.
		SecondaryLocalOffset:   # Type: Int32[], No description provided.
		PrimaryOffset: 0,0  # Type: Int32[], No description provided.
		SecondaryOffset:   # Type: Int32[], No description provided.
		FireDelay: 0  # Type: Int32, No description provided.
		AlignIdleTurrets: False  # Type: Boolean, No description provided.
		CanAttackGround: True  # Type: Boolean, No description provided.
		MinimumScanTimeInterval: 30  # Type: Int32, No description provided.
		MaximumScanTimeInterval: 60  # Type: Int32, No description provided.
	AttackOmni: # Trait documentation is missing.
		PrimaryWeapon:   # Type: String, No description provided.
		SecondaryWeapon:   # Type: String, No description provided.
		PrimaryRecoil: 0  # Type: Int32, No description provided.
		SecondaryRecoil: 0  # Type: Int32, No description provided.
		PrimaryRecoilRecovery: 0.2  # Type: Single, No description provided.
		SecondaryRecoilRecovery: 0.2  # Type: Single, No description provided.
		PrimaryLocalOffset:   # Type: Int32[], No description provided.
		SecondaryLocalOffset:   # Type: Int32[], No description provided.
		PrimaryOffset: 0,0  # Type: Int32[], No description provided.
		SecondaryOffset:   # Type: Int32[], No description provided.
		FireDelay: 0  # Type: Int32, No description provided.
		AlignIdleTurrets: False  # Type: Boolean, No description provided.
		CanAttackGround: True  # Type: Boolean, No description provided.
		MinimumScanTimeInterval: 30  # Type: Int32, No description provided.
		MaximumScanTimeInterval: 60  # Type: Int32, No description provided.
	AttackPopupTurreted: # Trait documentation is missing.
		CloseDelay: 125  # Type: Int32, No description provided.
		DefaultFacing: 0  # Type: Int32, No description provided.
		ClosedDamageMultiplier: 0.5  # Type: Single, No description provided.
		PrimaryWeapon:   # Type: String, No description provided.
		SecondaryWeapon:   # Type: String, No description provided.
		PrimaryRecoil: 0  # Type: Int32, No description provided.
		SecondaryRecoil: 0  # Type: Int32, No description provided.
		PrimaryRecoilRecovery: 0.2  # Type: Single, No description provided.
		SecondaryRecoilRecovery: 0.2  # Type: Single, No description provided.
		PrimaryLocalOffset:   # Type: Int32[], No description provided.
		SecondaryLocalOffset:   # Type: Int32[], No description provided.
		PrimaryOffset: 0,0  # Type: Int32[], No description provided.
		SecondaryOffset:   # Type: Int32[], No description provided.
		FireDelay: 0  # Type: Int32, No description provided.
		AlignIdleTurrets: False  # Type: Boolean, No description provided.
		CanAttackGround: True  # Type: Boolean, No description provided.
		MinimumScanTimeInterval: 30  # Type: Int32, No description provided.
		MaximumScanTimeInterval: 60  # Type: Int32, No description provided.
	AttackTesla: # Trait documentation is missing.
		MaxCharges: 3  # Type: Int32, No description provided.
		ReloadTime: 120  # Type: Int32, No description provided.
		PrimaryWeapon:   # Type: String, No description provided.
		SecondaryWeapon:   # Type: String, No description provided.
		PrimaryRecoil: 0  # Type: Int32, No description provided.
		SecondaryRecoil: 0  # Type: Int32, No description provided.
		PrimaryRecoilRecovery: 0.2  # Type: Single, No description provided.
		SecondaryRecoilRecovery: 0.2  # Type: Single, No description provided.
		PrimaryLocalOffset:   # Type: Int32[], No description provided.
		SecondaryLocalOffset:   # Type: Int32[], No description provided.
		PrimaryOffset: 0,0  # Type: Int32[], No description provided.
		SecondaryOffset:   # Type: Int32[], No description provided.
		FireDelay: 0  # Type: Int32, No description provided.
		AlignIdleTurrets: False  # Type: Boolean, No description provided.
		CanAttackGround: True  # Type: Boolean, No description provided.
		MinimumScanTimeInterval: 30  # Type: Int32, No description provided.
		MaximumScanTimeInterval: 60  # Type: Int32, No description provided.
	AttackTurreted: # Trait documentation is missing.
		PrimaryWeapon:   # Type: String, No description provided.
		SecondaryWeapon:   # Type: String, No description provided.
		PrimaryRecoil: 0  # Type: Int32, No description provided.
		SecondaryRecoil: 0  # Type: Int32, No description provided.
		PrimaryRecoilRecovery: 0.2  # Type: Single, No description provided.
		SecondaryRecoilRecovery: 0.2  # Type: Single, No description provided.
		PrimaryLocalOffset:   # Type: Int32[], No description provided.
		SecondaryLocalOffset:   # Type: Int32[], No description provided.
		PrimaryOffset: 0,0  # Type: Int32[], No description provided.
		SecondaryOffset:   # Type: Int32[], No description provided.
		FireDelay: 0  # Type: Int32, No description provided.
		AlignIdleTurrets: False  # Type: Boolean, No description provided.
		CanAttackGround: True  # Type: Boolean, No description provided.
		MinimumScanTimeInterval: 30  # Type: Int32, No description provided.
		MaximumScanTimeInterval: 60  # Type: Int32, No description provided.
	AttackWander: # Trait documentation is missing.
		MoveRadius: 4  # Type: Int32, No description provided.
	AutoHeal: # Trait documentation is missing.
	AutoTarget: # Trait documentation is missing.
		AllowMovement: True  # Type: Boolean, No description provided.
		ScanRadius: -1  # Type: Int32, No description provided.
		InitialStance: AttackAnything  # Type: UnitStance, No description provided.
	AutoTargetIgnore: # Trait documentation is missing.
	BaseBuilding: # Trait documentation is missing.
	BelowUnits: # Trait documentation is missing.
	Bridge: # Trait documentation is missing.
		Long: False  # Type: Boolean, No description provided.
		Template: 0  # Type: UInt16, No description provided.
		DamagedTemplate: 0  # Type: UInt16, No description provided.
		DestroyedTemplate: 0  # Type: UInt16, No description provided.
		DestroyedPlusNorthTemplate: 0  # Type: UInt16, No description provided.
		DestroyedPlusSouthTemplate: 0  # Type: UInt16, No description provided.
		DestroyedPlusBothTemplate: 0  # Type: UInt16, No description provided.
		ShorePieces: br1,br2  # Type: String[], No description provided.
		NorthOffset:   # Type: Int32[], No description provided.
		SouthOffset:   # Type: Int32[], No description provided.
	BridgeLayer: # Trait documentation is missing.
		Bridges: bridge1,bridge2  # Type: String[], No description provided.
	Buildable: # Trait documentation is missing.
		Prerequisites:   # Type: String[], No description provided.
		BuiltAt:   # Type: String[], No description provided.
		Owner:   # Type: String[], No description provided.
		Queue:   # Type: String, No description provided.
		Hidden: False  # Type: Boolean, No description provided.
		BuildLimit: 0  # Type: Int32, No description provided.
		BuildPaletteOrder: 9999  # Type: Int32, No description provided.
		Hotkey:   # Type: String, No description provided.
	CaptureNotification: # Trait documentation is missing.
		Race:   # Type: String, No description provided.
		Notification:   # Type: String, No description provided.
	BibLayer: # Trait documentation is missing.
		BibTypes: bib3,bib2,bib1  # Type: String[], No description provided.
		BibWidths: 2,3,4  # Type: Int32[], No description provided.
	Bib: # Trait documentation is missing.
	GivesBuildableArea: # Trait documentation is missing.
	Building: # Trait documentation is missing.
		Power: 0  # Type: Int32, No description provided.
		TerrainTypes:   # Type: String[], No description provided.
		Adjacent: 2  # Type: Int32, No description provided.
		Footprint: x  # Type: String, No description provided.
		Dimensions: 1,1  # Type: int2, No description provided.
		BuildSounds: placbldg.aud,build5.aud  # Type: String[], No description provided.
		SellSounds: cashturn.aud  # Type: String[], No description provided.
	BuildingInfluence: # Trait documentation is missing.
	CanPowerDown: # Trait documentation is missing.
	CustomSellValue: # Trait documentation is missing.
		Value: 0  # Type: Int32, No description provided.
	CustomBuildTimeValue: # Trait documentation is missing.
		Value: 0  # Type: Int32, No description provided.
	DeadBuildingState: # Trait documentation is missing.
		LingerTime: 20  # Type: Int32, No description provided.
	LineBuild: # Trait documentation is missing.
		Range: 5  # Type: Int32, No description provided.
	PowerManager: # Trait documentation is missing.
		AdviceInterval: 250  # Type: Int32, No description provided.
	RepairableBuilding: # Trait documentation is missing.
		RepairPercent: 20  # Type: Int32, No description provided.
		RepairInterval: 24  # Type: Int32, No description provided.
		RepairStep: 7  # Type: Int32, No description provided.
		IndicatorPalettePrefix: player  # Type: String, No description provided.
	RequiresPower: # Trait documentation is missing.
	ShakeOnDeath: # Trait documentation is missing.
		Intensity: 10  # Type: Int32, No description provided.
	SoundOnDamageTransition: # Trait documentation is missing.
		DamagedSound:   # Type: String, No description provided.
		DestroyedSound:   # Type: String, No description provided.
	Wall: # Trait documentation is missing.
		CrushClasses:   # Type: String[], No description provided.
		CrushSound:   # Type: String, No description provided.
	Burns: # Trait documentation is missing.
		Anim: 1  # Type: String, No description provided.
		Damage: 1  # Type: Int32, No description provided.
		Interval: 8  # Type: Int32, No description provided.
	C4Demolition: # Trait documentation is missing.
		C4Delay: 45  # Type: Int32, No description provided.
	C4Demolishable: # Trait documentation is missing.
	Capturable: # Trait documentation is missing.
		Type: building  # Type: String, No description provided.
		AllowAllies: False  # Type: Boolean, No description provided.
		AllowNeutral: True  # Type: Boolean, No description provided.
		AllowEnemies: True  # Type: Boolean, No description provided.
		CaptureCompleteTime: 10  # Type: Int32, No description provided.
	CapturableBar: # Trait documentation is missing.
	Captures: # Trait documentation is missing.
		CaptureTypes: building  # Type: String[], No description provided.
		WastedAfterwards: True  # Type: Boolean, No description provided.
		Sabotage: False  # Type: Boolean, No description provided.
	Cargo: # Trait documentation is missing.
		MaxWeight: 0  # Type: Int32, No description provided.
		PipCount: 0  # Type: Int32, No description provided.
		Types:   # Type: String[], No description provided.
		UnloadFacing: 0  # Type: Int32, No description provided.
		InitialUnits:   # Type: String[], No description provided.
		minimalUnloadAltitude: 0  # Type: Int32, No description provided.
	CarpetBomb: # Trait documentation is missing.
		Weapon:   # Type: String, No description provided.
		Range: 3  # Type: Int32, No description provided.
	CashTrickler: # Let's the object generate cash in a set periodic time.
		Period: 50  # Type: Int32, Amount of money to give each time.
		Amount: 15  # Type: Int32, Number of ticks to wait between giving money.
		ShowTicks: True  # Type: Boolean, Whether to show the cash tick indicators (+$10 rising from actor).
		TickLifetime: 30  # Type: Int32, How long the cash tick indicator should be shown for.
		TickVelocity: 1  # Type: Int32, Pixels/tick upward movement of the cash tick indicator.
	ChronoshiftDeploy: # Trait documentation is missing.
		ChargeTime: 30  # Type: Int32, No description provided.
		JumpDistance: 10  # Type: Int32, No description provided.
	ChronoshiftPaletteEffect: # Trait documentation is missing.
	Chronoshiftable: # Trait documentation is missing.
		ExplodeInstead: False  # Type: Boolean, No description provided.
	Cloak: # Trait documentation is missing.
		InitialDelay: 10  # Type: Int32, No description provided.
		CloakDelay: 30  # Type: Int32, No description provided.
		CloakSound: subshow1.aud  # Type: String, No description provided.
		UncloakSound: subshow1.aud  # Type: String, No description provided.
		Palette: cloak  # Type: String, No description provided.
		UncloakOnMove: False  # Type: Boolean, No description provided.
	ConquestVictoryConditions: # Trait documentation is missing.
		NotificationDelay: 1500  # Type: Int32, No description provided.
	MustBeDestroyed: # Trait documentation is missing.
	ConquestObjectivesPanel: # Trait documentation is missing.
		ObjectivesPanel:   # Type: String, No description provided.
	ContainsCrate: # Trait documentation is missing.
	Crate: # Trait documentation is missing.
		Lifetime: 5  # Type: Int32, No description provided.
		TerrainTypes:   # Type: String[], No description provided.
	CrateAction: # Trait documentation is missing.
		SelectionShares: 10  # Type: Int32, No description provided.
		Effect:   # Type: String, No description provided.
		Notification:   # Type: String, No description provided.
		ExcludedActorTypes:   # Type: String[], No description provided.
	CrateDrop: # Trait documentation is missing.
		Minimum: 1  # Type: Int32, No description provided.
		Maximum: 255  # Type: Int32, No description provided.
		ValidGround: Clear,Rough,Road,Ore,Beach  # Type: String[], No description provided.
		ValidWater: Water  # Type: String[], No description provided.
		SpawnInterval: 180  # Type: Int32, No description provided.
		WaterChance: 0.2  # Type: Single, No description provided.
	CrateSpawner: # Trait documentation is missing.
		Minimum: 1  # Type: Int32, No description provided.
		Maximum: 255  # Type: Int32, No description provided.
		ValidGround: Clear,Rough,Road,Ore,Beach  # Type: String[], No description provided.
		ValidWater: Water  # Type: String[], No description provided.
		SpawnInterval: 180  # Type: Int32, No description provided.
		WaterChance: 0.2  # Type: Single, No description provided.
	CloakCrateAction: # Trait documentation is missing.
		InitialDelay: 10  # Type: Int32, No description provided.
		CloakDelay: 30  # Type: Int32, No description provided.
		CloakSound: subshow1.aud  # Type: String, No description provided.
		UncloakSound: subshow1.aud  # Type: String, No description provided.
		SelectionShares: 10  # Type: Int32, No description provided.
		Effect:   # Type: String, No description provided.
		Notification:   # Type: String, No description provided.
		ExcludedActorTypes:   # Type: String[], No description provided.
	AcceptsCloakCrate: # Trait documentation is missing.
	ExplodeCrateAction: # Trait documentation is missing.
		Weapon:   # Type: String, No description provided.
		SelectionShares: 10  # Type: Int32, No description provided.
		Effect:   # Type: String, No description provided.
		Notification:   # Type: String, No description provided.
		ExcludedActorTypes:   # Type: String[], No description provided.
	GiveCashCrateAction: # Trait documentation is missing.
		Amount: 2000  # Type: Int32, No description provided.
		UseCashTick: False  # Type: Boolean, No description provided.
		SelectionShares: 10  # Type: Int32, No description provided.
		Effect:   # Type: String, No description provided.
		Notification:   # Type: String, No description provided.
		ExcludedActorTypes:   # Type: String[], No description provided.
	GiveMcvCrateAction: # Trait documentation is missing.
		NoBaseSelectionShares: 1000  # Type: Int32, No description provided.
		Unit:   # Type: String, No description provided.
		Owner:   # Type: String, No description provided.
		SelectionShares: 10  # Type: Int32, No description provided.
		Effect:   # Type: String, No description provided.
		Notification:   # Type: String, No description provided.
		ExcludedActorTypes:   # Type: String[], No description provided.
	GiveUnitCrateAction: # Trait documentation is missing.
		Unit:   # Type: String, No description provided.
		Owner:   # Type: String, No description provided.
		SelectionShares: 10  # Type: Int32, No description provided.
		Effect:   # Type: String, No description provided.
		Notification:   # Type: String, No description provided.
		ExcludedActorTypes:   # Type: String[], No description provided.
	HealUnitsCrateAction: # Trait documentation is missing.
		SelectionShares: 10  # Type: Int32, No description provided.
		Effect:   # Type: String, No description provided.
		Notification:   # Type: String, No description provided.
		ExcludedActorTypes:   # Type: String[], No description provided.
	HideMapCrateAction: # Trait documentation is missing.
		SelectionShares: 10  # Type: Int32, No description provided.
		Effect:   # Type: String, No description provided.
		Notification:   # Type: String, No description provided.
		ExcludedActorTypes:   # Type: String[], No description provided.
	LevelUpCrateAction: # Trait documentation is missing.
		Levels: 1  # Type: Int32, No description provided.
		SelectionShares: 10  # Type: Int32, No description provided.
		Effect:   # Type: String, No description provided.
		Notification:   # Type: String, No description provided.
		ExcludedActorTypes:   # Type: String[], No description provided.
	RevealMapCrateAction: # Trait documentation is missing.
		IncludeAllies: False  # Type: Boolean, No description provided.
		SelectionShares: 10  # Type: Int32, No description provided.
		Effect:   # Type: String, No description provided.
		Notification:   # Type: String, No description provided.
		ExcludedActorTypes:   # Type: String[], No description provided.
	SupportPowerCrateAction: # Trait documentation is missing.
		Proxy:   # Type: String, No description provided.
		SelectionShares: 10  # Type: Int32, No description provided.
		Effect:   # Type: String, No description provided.
		Notification:   # Type: String, No description provided.
		ExcludedActorTypes:   # Type: String[], No description provided.
	CreateMPPlayers: # Trait documentation is missing.
	CrushableInfantry: # Trait documentation is missing.
		CrushSound: squish2.aud  # Type: String, No description provided.
		CorpseSequence: die-crushed  # Type: String, No description provided.
		CrushClasses: infantry  # Type: String[], No description provided.
		WarnProbability: 75  # Type: Int32, No description provided.
	DemoTruck: # Trait documentation is missing.
	DetectCloaked: # Trait documentation is missing.
		Range: 5  # Type: Int32, No description provided.
	Contrail: # Trait documentation is missing.
		ContrailOffset: 0,0  # Type: Int32[], No description provided.
		TrailLength: 25  # Type: Int32, No description provided.
		Color: 255,255,255,255  # Type: Color, No description provided.
		UsePlayerColor: True  # Type: Boolean, No description provided.
	GpsDot: # Trait documentation is missing.
		String: Infantry  # Type: String, No description provided.
		IndicatorPalettePrefix: player  # Type: String, No description provided.
	EmitCargoOnSell: # Trait documentation is missing.
	EmitInfantryOnSell: # Trait documentation is missing.
		ValuePercent: 40  # Type: Single, No description provided.
		MinHpPercent: 30  # Type: Single, No description provided.
		ActorTypes: e1  # Type: String[], No description provided.
	EngineerRepair: # Trait documentation is missing.
	EngineerRepairable: # Trait documentation is missing.
	Explodes: # Trait documentation is missing.
		Weapon: UnitExplode  # Type: String, No description provided.
		EmptyWeapon: UnitExplode  # Type: String, No description provided.
		Chance: 100  # Type: Int32, No description provided.
		InfDeath:   # Type: Int32[], No description provided.
	Fake: # Trait documentation is missing.
	FreeActor: # Trait documentation is missing.
		Actor:   # Type: String, No description provided.
		InitialActivity:   # Type: String, No description provided.
		SpawnOffset: 0,0  # Type: int2, No description provided.
		Facing: 0  # Type: Int32, No description provided.
	GainsExperience: # Trait documentation is missing.
		CostThreshold: 2,4,8,16  # Type: Single[], No description provided.
		FirepowerModifier: 1,1,1,15,1,2,1,5  # Type: Single[], No description provided.
		ArmorModifier: 1,1,1,2,1,3,1,5  # Type: Single[], No description provided.
		SpeedModifier: 1,1,1,15,1,2,1,5  # Type: Decimal[], No description provided.
	GivesBounty: # Trait documentation is missing.
		Percentage: 10  # Type: Int32, No description provided.
		LevelMod: 125  # Type: Int32, No description provided.
		Stances: Neutral,Enemy  # Type: Stance[], No description provided.
	GivesExperience: # Trait documentation is missing.
		Experience: -1  # Type: Int32, No description provided.
	Harvester: # Trait documentation is missing.
		Capacity: 28  # Type: Int32, No description provided.
		UnloadTicksPerBale: 4  # Type: Int32, No description provided.
		PipCount: 7  # Type: Int32, No description provided.
		Resources:   # Type: String[], No description provided.
		FullyLoadedSpeed: 0,85  # Type: Decimal, No description provided.
		SearchFromProcRadius: 24  # Type: Int32, No description provided.
		SearchFromOrderRadius: 12  # Type: Int32, No description provided.
	HarvesterHuskModifier: # Trait documentation is missing.
		FullHuskActor:   # Type: String, No description provided.
		FullnessThreshold: 50  # Type: Int32, No description provided.
	Husk: # Trait documentation is missing.
	InfiltrateForSupportPower: # Trait documentation is missing.
		Proxy:   # Type: String, No description provided.
	InvisibleToEnemy: # Trait documentation is missing.
	Invulnerable: # Trait documentation is missing.
	IronCurtainable: # Trait documentation is missing.
	LeavesHusk: # Trait documentation is missing.
		HuskActor:   # Type: String, No description provided.
	LightPaletteRotator: # Trait documentation is missing.
	LimitedAmmo: # Trait documentation is missing.
		Ammo: 0  # Type: Int32, No description provided.
		PipCount: 0  # Type: Int32, No description provided.
		ReloadTicks: 50  # Type: Int32, No description provided.
	MPStartLocations: # Trait documentation is missing.
		InitialExploreRange: 5  # Type: Int32, No description provided.
	Mine: # Trait documentation is missing.
		CrushClasses:   # Type: String[], No description provided.
		Weapon: ATMine  # Type: String, No description provided.
		AvoidFriendly: True  # Type: Boolean, No description provided.
		DetonateClasses:   # Type: String[], No description provided.
	MineImmune: # Trait documentation is missing.
	Minelayer: # Trait documentation is missing.
		Mine: minv  # Type: String, No description provided.
		RearmBuildings: fix  # Type: String[], No description provided.
		MinefieldDepth: 1.5  # Type: Single, No description provided.
	Allies01Script: # Trait documentation is missing.
	Allies02Script: # Trait documentation is missing.
	Allies03Script: # Trait documentation is missing.
	Allies04Script: # Trait documentation is missing.
	Allies04Hijackable: # Trait documentation is missing.
	Allies04RenderHijacked: # Trait documentation is missing.
		Image:   # Type: String, No description provided.
		Palette:   # Type: String, No description provided.
		PlayerPalette: player  # Type: String, No description provided.
		Scale: 1  # Type: Single, No description provided.
	Allies04TrivialBuilding: # Trait documentation is missing.
	Allies04MaintainBuilding: # Trait documentation is missing.
		Player:   # Type: String, No description provided.
	Allies04TransformOnLabInfiltrate: # Trait documentation is missing.
		ToActor:   # Type: String, No description provided.
	Allies04HazyPaletteEffect: # Trait documentation is missing.
	DefaultShellmapScript: # Trait documentation is missing.
	MonsterTankMadnessScript: # Trait documentation is missing.
		FirstStartUnits:   # Type: String[], No description provided.
		SecondStartUnits:   # Type: String[], No description provided.
		ThirdStartUnits:   # Type: String[], No description provided.
		FirstBaseUnits:   # Type: String[], No description provided.
		CivilianEvacuees:   # Type: String[], No description provided.
	MissionObjectivesPanel: # Trait documentation is missing.
		ObjectivesPanel:   # Type: String, No description provided.
	Soviet01ClassicScript: # Trait documentation is missing.
	Soviet01ClassicContainsActors: # Trait documentation is missing.
		Actors:   # Type: String[], No description provided.
	Survival01Script: # Trait documentation is missing.
	FrozenUnderFog: # Trait documentation is missing.
	HiddenUnderFog: # Trait documentation is missing.
	Mobile: # Trait documentation is missing.
		TerrainSpeeds:   # Type: Dictionary<String,TerrainInfo>, No description provided.
		Crushes:   # Type: String[], No description provided.
		WaitAverage: 60  # Type: Int32, No description provided.
		WaitSpread: 20  # Type: Int32, No description provided.
		InitialFacing: 128  # Type: Int32, No description provided.
		ROT: 255  # Type: Int32, No description provided.
		Speed: 1  # Type: Int32, No description provided.
		OnRails: False  # Type: Boolean, No description provided.
		SharesCell: False  # Type: Boolean, No description provided.
		Altitude: 0  # Type: Int32, No description provided.
		SubCellOffsets: System.Collections.Generic.Dictionary`2[OpenRA.SubCell,OpenRA.PVecInt]  # Type: Dictionary<SubCell,PVecInt>, No description provided.
	PathFinder: # Trait documentation is missing.
	NukePaletteEffect: # Trait documentation is missing.
	OpenWidgetAtGameStart: # Trait documentation is missing.
		Widget: INGAME_ROOT  # Type: String, No description provided.
		ObserverWidget:   # Type: String, No description provided.
	LoadWidgetAtGameStart: # Trait documentation is missing.
		Widget:   # Type: String, No description provided.
		ClearRoot: True  # Type: Boolean, No description provided.
	OreRefinery: # Trait documentation is missing.
		DockOffset: 1,2  # Type: int2, No description provided.
		ShowTicks: True  # Type: Boolean, No description provided.
		TickLifetime: 30  # Type: Int32, No description provided.
		TickVelocity: 2  # Type: Int32, No description provided.
		TickRate: 10  # Type: Int32, No description provided.
		DockAngle: 64  # Type: Int32, No description provided.
	PlayerPaletteFromCurrentTileset: # Trait documentation is missing.
		Name:   # Type: String, No description provided.
		ShadowIndex:   # Type: Int32[], No description provided.
		AllowModifiers: True  # Type: Boolean, No description provided.
	PaletteFromCurrentTileset: # Trait documentation is missing.
		Name:   # Type: String, No description provided.
		ShadowIndex:   # Type: Int32[], No description provided.
		AllowModifiers: True  # Type: Boolean, No description provided.
	PaletteFromFile: # Trait documentation is missing.
		Name:   # Type: String, No description provided.
		Tileset:   # Type: String, No description provided.
		Filename:   # Type: String, No description provided.
		ShadowIndex:   # Type: Int32[], No description provided.
		AllowModifiers: True  # Type: Boolean, No description provided.
	PaletteFromRGBA: # Trait documentation is missing.
		Name:   # Type: String, No description provided.
		Tileset:   # Type: String, No description provided.
		R: 0  # Type: Int32, No description provided.
		G: 0  # Type: Int32, No description provided.
		B: 0  # Type: Int32, No description provided.
		A: 255  # Type: Int32, No description provided.
		AllowModifiers: True  # Type: Boolean, No description provided.
	ParaDrop: # Trait documentation is missing.
		LZRange: 4  # Type: Int32, No description provided.
		ChuteSound: chute1.aud  # Type: String, No description provided.
	ParachuteAttachment: # Trait documentation is missing.
		ParachuteSprite: parach  # Type: String, No description provided.
		Offset: 0,0  # Type: int2, No description provided.
	Passenger: # Trait documentation is missing.
		CargoType:   # Type: String, No description provided.
		PipType: Green  # Type: PipType, No description provided.
		Weight: 1  # Type: Int32, No description provided.
	PlayerStatistics: # Trait documentation is missing.
	UpdatesPlayerStatistics: # Trait documentation is missing.
	ActorGroupProxy: # Trait documentation is missing.
	AllyRepair: # Trait documentation is missing.
	ClassicProductionQueue: # Attach this to the world actor (not a building!) to define a new shared build queue. Will only work together with the Production: trait on the actor that actually does the production. You will also want to add PrimaryBuildings: to let the user choose where new units should exit.
		SpeedUp: False  # Type: Boolean, If you build more actors of the same type, the same queue will get it's build time lowered for every actor produced there.
		BuildTimeSpeedUpDivisor: 2  # Type: Int32, Everytime another production building of the same queue is contructed, the build time of all actors in the queue get divided by this value.
		MaxBuildTimeReductionSteps: 6  # Type: Int32, You can still build more production buildings than this value, but the build time won't increase further.
		Type:   # Type: String, States what kind of production will be added (e.g. Building, Infantry, Vehicle, ...)
		Group:   # Type: String, Group queues from separate buildings together. You might created a building which trains special infantry and you want this queue to show up in the infantry tab together with the usual barracks.
		BuildSpeedModifier: 0.4  # Type: Single, This value is used to translate the unit cost into build time.
		LowPowerSlowdown: 3  # Type: Int32, The build time is multiplied with this value on low power to slow it down.
		ReadyAudio: UnitReady  # Type: String, Notification played when production is complete. The filename of the audio is defined per faction in notifications.yaml.
		BlockedAudio: NoBuild  # Type: String, Notification played when you can't train another unit (build limit exceeded or the exit is jammed. The filename of the audio is defined per faction in notifications.yaml.
		QueuedAudio: Training  # Type: String, Notification played when user clicks on the build palette icon. The filename of the audio is defined per faction in notifications.yaml.
		OnHoldAudio: OnHold  # Type: String, Notification played when player right-clicks on the build palette icon. The filename of the audio is defined per faction in notifications.yaml.
		CancelledAudio: Cancelled  # Type: String, Notification played when player right-clicks on a build palette icon that is already on hold. The filename of the audio is defined per faction in notifications.yaml.
	PlaceBuilding: # Trait documentation is missing.
	ProductionQueue: # Attach this to an actor (usually a building) to let it produce units or construct buildings. If one builds another actor of this type, he will get a separate queue to create two actors at the same time. Will only work together with the Production: trait.
		Type:   # Type: String, States what kind of production will be added (e.g. Building, Infantry, Vehicle, ...)
		Group:   # Type: String, Group queues from separate buildings together. You might created a building which trains special infantry and you want this queue to show up in the infantry tab together with the usual barracks.
		BuildSpeedModifier: 0.4  # Type: Single, This value is used to translate the unit cost into build time.
		LowPowerSlowdown: 3  # Type: Int32, The build time is multiplied with this value on low power to slow it down.
		ReadyAudio: UnitReady  # Type: String, Notification played when production is complete. The filename of the audio is defined per faction in notifications.yaml.
		BlockedAudio: NoBuild  # Type: String, Notification played when you can't train another unit (build limit exceeded or the exit is jammed. The filename of the audio is defined per faction in notifications.yaml.
		QueuedAudio: Training  # Type: String, Notification played when user clicks on the build palette icon. The filename of the audio is defined per faction in notifications.yaml.
		OnHoldAudio: OnHold  # Type: String, Notification played when player right-clicks on the build palette icon. The filename of the audio is defined per faction in notifications.yaml.
		CancelledAudio: Cancelled  # Type: String, Notification played when player right-clicks on a build palette icon that is already on hold. The filename of the audio is defined per faction in notifications.yaml.
	TechTree: # Trait documentation is missing.
	ProvidesCustomPrerequisite: # Trait documentation is missing.
		Prerequisite:   # Type: String, No description provided.
	PrimaryBuilding: # Trait documentation is missing.
	Production: # Trait documentation is missing.
		Produces:   # Type: String[], No description provided.
	Exit: # Trait documentation is missing.
		SpawnOffset: 0,0  # Type: int2, No description provided.
		ExitCell: 0,0  # Type: int2, No description provided.
		Facing: -1  # Type: Int32, No description provided.
	ProductionBar: # Trait documentation is missing.
	ProvidesRadar: # Trait documentation is missing.
	JamsRadar: # Trait documentation is missing.
		Range: 0  # Type: Int32, No description provided.
	ProximityCaptor: # Trait documentation is missing.
		Types:   # Type: String[], No description provided.
	ProximityCapturable: # Trait documentation is missing.
		Permanent: False  # Type: Boolean, No description provided.
		Range: 5  # Type: Int32, No description provided.
		MustBeClear: False  # Type: Boolean, No description provided.
		CaptorTypes: Vehicle,Tank,Infantry  # Type: String[], No description provided.
	RadarColorFromTerrain: # Trait documentation is missing.
		Terrain:   # Type: String, No description provided.
	RallyPoint: # Trait documentation is missing.
		RallyPoint: 1,3  # Type: Int32[], No description provided.
		IndicatorPalettePrefix: player  # Type: String, No description provided.
	Reloads: # Trait documentation is missing.
		Count: 0  # Type: Int32, No description provided.
		Period: 50  # Type: Int32, No description provided.
	RenderDetectionCircle: # Trait documentation is missing.
	RenderRangeCircle: # Trait documentation is missing.
		RangeCircleType:   # Type: String, No description provided.
	RenderBuilding: # Trait documentation is missing.
		HasMakeAnimation: True  # Type: Boolean, No description provided.
		Origin: (0,0)  # Type: float2, No description provided.
		Image:   # Type: String, No description provided.
		Palette:   # Type: String, No description provided.
		PlayerPalette: player  # Type: String, No description provided.
		Scale: 1  # Type: Single, No description provided.
	RenderBuildingCharge: # Trait documentation is missing.
		ChargeAudio: tslachg2.aud  # Type: String, No description provided.
		HasMakeAnimation: True  # Type: Boolean, No description provided.
		Origin: (0,0)  # Type: float2, No description provided.
		Image:   # Type: String, No description provided.
		Palette:   # Type: String, No description provided.
		PlayerPalette: player  # Type: String, No description provided.
		Scale: 1  # Type: Single, No description provided.
	RenderBuildingSilo: # Trait documentation is missing.
		FillSteps: 49  # Type: Int32, No description provided.
		HasMakeAnimation: True  # Type: Boolean, No description provided.
		Origin: (0,0)  # Type: float2, No description provided.
		Image:   # Type: String, No description provided.
		Palette:   # Type: String, No description provided.
		PlayerPalette: player  # Type: String, No description provided.
		Scale: 1  # Type: Single, No description provided.
	RenderBuildingTurreted: # Trait documentation is missing.
		HasMakeAnimation: True  # Type: Boolean, No description provided.
		Origin: (0,0)  # Type: float2, No description provided.
		Image:   # Type: String, No description provided.
		Palette:   # Type: String, No description provided.
		PlayerPalette: player  # Type: String, No description provided.
		Scale: 1  # Type: Single, No description provided.
	RenderBuildingSeparateTurret: # Trait documentation is missing.
		HasMakeAnimation: True  # Type: Boolean, No description provided.
		Origin: (0,0)  # Type: float2, No description provided.
		Image:   # Type: String, No description provided.
		Palette:   # Type: String, No description provided.
		PlayerPalette: player  # Type: String, No description provided.
		Scale: 1  # Type: Single, No description provided.
	RenderBuildingWall: # Trait documentation is missing.
		HasMakeAnimation: True  # Type: Boolean, No description provided.
		Origin: (0,0)  # Type: float2, No description provided.
		Image:   # Type: String, No description provided.
		Palette:   # Type: String, No description provided.
		PlayerPalette: player  # Type: String, No description provided.
		Scale: 1  # Type: Single, No description provided.
	RenderBuildingWarFactory: # Trait documentation is missing.
		HasMakeAnimation: True  # Type: Boolean, No description provided.
		Origin: (0,0)  # Type: float2, No description provided.
		Image:   # Type: String, No description provided.
		Palette:   # Type: String, No description provided.
		PlayerPalette: player  # Type: String, No description provided.
		Scale: 1  # Type: Single, No description provided.
	RenderEditorOnly: # Trait documentation is missing.
		Image:   # Type: String, No description provided.
		Palette:   # Type: String, No description provided.
		PlayerPalette: player  # Type: String, No description provided.
		Scale: 1  # Type: Single, No description provided.
	RenderFlare: # Trait documentation is missing.
		Image:   # Type: String, No description provided.
		Palette:   # Type: String, No description provided.
		PlayerPalette: player  # Type: String, No description provided.
		Scale: 1  # Type: Single, No description provided.
	RenderHarvester: # Trait documentation is missing.
		ImagesByFullness: harvempty,harvhalf,harv  # Type: String[], No description provided.
		Image:   # Type: String, No description provided.
		Palette:   # Type: String, No description provided.
		PlayerPalette: player  # Type: String, No description provided.
		Scale: 1  # Type: Single, No description provided.
	RenderInfantry: # Trait documentation is missing.
		MinIdleWaitTicks: 30  # Type: Int32, No description provided.
		MaxIdleWaitTicks: 110  # Type: Int32, No description provided.
		IdleAnimations:   # Type: String[], No description provided.
		Image:   # Type: String, No description provided.
		Palette:   # Type: String, No description provided.
		PlayerPalette: player  # Type: String, No description provided.
		Scale: 1  # Type: Single, No description provided.
	RenderInfantryPanic: # Trait documentation is missing.
		MinIdleWaitTicks: 30  # Type: Int32, No description provided.
		MaxIdleWaitTicks: 110  # Type: Int32, No description provided.
		IdleAnimations:   # Type: String[], No description provided.
		Image:   # Type: String, No description provided.
		Palette:   # Type: String, No description provided.
		PlayerPalette: player  # Type: String, No description provided.
		Scale: 1  # Type: Single, No description provided.
	RenderSpy: # Trait documentation is missing.
		MinIdleWaitTicks: 30  # Type: Int32, No description provided.
		MaxIdleWaitTicks: 110  # Type: Int32, No description provided.
		IdleAnimations:   # Type: String[], No description provided.
		Image:   # Type: String, No description provided.
		Palette:   # Type: String, No description provided.
		PlayerPalette: player  # Type: String, No description provided.
		Scale: 1  # Type: Single, No description provided.
	RenderUnit: # Trait documentation is missing.
		Image:   # Type: String, No description provided.
		Palette:   # Type: String, No description provided.
		PlayerPalette: player  # Type: String, No description provided.
		Scale: 1  # Type: Single, No description provided.
	RenderUnitReload: # Trait documentation is missing.
		Image:   # Type: String, No description provided.
		Palette:   # Type: String, No description provided.
		PlayerPalette: player  # Type: String, No description provided.
		Scale: 1  # Type: Single, No description provided.
	RenderUnitTurretedAim: # Trait documentation is missing.
		Image:   # Type: String, No description provided.
		Palette:   # Type: String, No description provided.
		PlayerPalette: player  # Type: String, No description provided.
		Scale: 1  # Type: Single, No description provided.
	RenderUnitSpinner: # Trait documentation is missing.
		Offset: 0,0  # Type: Int32[], No description provided.
		Image:   # Type: String, No description provided.
		Palette:   # Type: String, No description provided.
		PlayerPalette: player  # Type: String, No description provided.
		Scale: 1  # Type: Single, No description provided.
	RenderUnitTurreted: # Trait documentation is missing.
		Image:   # Type: String, No description provided.
		Palette:   # Type: String, No description provided.
		PlayerPalette: player  # Type: String, No description provided.
		Scale: 1  # Type: Single, No description provided.
	WithBuildingExplosion: # Trait documentation is missing.
	WithMuzzleFlash: # Trait documentation is missing.
	WithRotor: # Trait documentation is missing.
		Id: rotor  # Type: String, No description provided.
		Offset: 0,0  # Type: Int32[], No description provided.
	WithShadow: # Trait documentation is missing.
	WithSmoke: # Trait documentation is missing.
	Repairable: # Trait documentation is missing.
		RepairBuildings: fix  # Type: String[], No description provided.
	RepairableNear: # Trait documentation is missing.
		Buildings: spen,syrd  # Type: String[], No description provided.
		CloseEnough: 4  # Type: Int32, No description provided.
	RepairsUnits: # Trait documentation is missing.
		ValuePercentage: 20  # Type: Int32, No description provided.
		HpPerStep: 10  # Type: Int32, No description provided.
		Interval: 24  # Type: Int32, No description provided.
	Reservable: # Trait documentation is missing.
	ScaredyCat: # Trait documentation is missing.
		PanicLength: 250  # Type: Int32, No description provided.
		PanicSpeedModifier: 2  # Type: Decimal, No description provided.
		AttackPanicChance: 20  # Type: Int32, No description provided.
	SeedsResource: # Trait documentation is missing.
		Interval: 75  # Type: Int32, No description provided.
		ResourceType: Ore  # Type: String, No description provided.
		MaxRange: 100  # Type: Int32, No description provided.
		AnimationInterval: 750  # Type: Int32, No description provided.
	SelfHealing: # Trait documentation is missing.
		Step: 5  # Type: Int32, No description provided.
		Ticks: 5  # Type: Int32, No description provided.
		HealIfBelow: 0.5  # Type: Single, No description provided.
		DamageCooldown: 0  # Type: Int32, No description provided.
	Sellable: # Trait documentation is missing.
		RefundPercent: 50  # Type: Int32, No description provided.
	ShroudPalette: # Trait documentation is missing.
		Name: shroud  # Type: String, No description provided.
	SmokeTrailWhenDamaged: # Trait documentation is missing.
		Offset: 0,0  # Type: Int32[], No description provided.
		Interval: 3  # Type: Int32, No description provided.
	SpawnMPUnits: # Trait documentation is missing.
		InitialUnit: mcv  # Type: String, No description provided.
		Faction:   # Type: String, No description provided.
	SpawnMapActors: # Trait documentation is missing.
	SpyToolTip: # Trait documentation is missing.
		Description:   # Type: String, No description provided.
		Name:   # Type: String, No description provided.
		Icon:   # Type: String, No description provided.
	Spy: # Trait documentation is missing.
	IgnoresDisguise: # Trait documentation is missing.
	DontDestroyWhenInfiltrating: # Trait documentation is missing.
	StoresOre: # Trait documentation is missing.
		PipCount: 0  # Type: Int32, No description provided.
		PipColor: Yellow  # Type: PipType, No description provided.
		Capacity: 0  # Type: Int32, No description provided.
	StrategicPoint: # Trait documentation is missing.
	StrategicVictoryConditions: # Trait documentation is missing.
		TicksToHold: 7500  # Type: Int32, No description provided.
		ResetOnHoldLost: True  # Type: Boolean, No description provided.
		RatioRequired: 0.5  # Type: Single, No description provided.
	SupplyTruck: # Trait documentation is missing.
		Payload: 500  # Type: Int32, No description provided.
	AirstrikePower: # Trait documentation is missing.
		UnitType: badr.bomber  # Type: String, No description provided.
		FlareType:   # Type: String, No description provided.
		FlareTime: 3000  # Type: Int32, No description provided.
		ChargeTime: 0  # Type: Int32, No description provided.
		Image:   # Type: String, No description provided.
		Description:   # Type: String, No description provided.
		LongDesc:   # Type: String, No description provided.
		AllowMultiple: False  # Type: Boolean, No description provided.
		OneShot: False  # Type: Boolean, No description provided.
		BeginChargeSound:   # Type: String, No description provided.
		EndChargeSound:   # Type: String, No description provided.
		SelectTargetSound:   # Type: String, No description provided.
		LaunchSound:   # Type: String, No description provided.
		OrderName: AirstrikePowerInfoOrder  # Type: String, No description provided.
	ChronoshiftPower: # Trait documentation is missing.
		Range: 1  # Type: Int32, No description provided.
		Duration: 30  # Type: Int32, No description provided.
		KillCargo: True  # Type: Boolean, No description provided.
		ChargeTime: 0  # Type: Int32, No description provided.
		Image:   # Type: String, No description provided.
		Description:   # Type: String, No description provided.
		LongDesc:   # Type: String, No description provided.
		AllowMultiple: False  # Type: Boolean, No description provided.
		OneShot: False  # Type: Boolean, No description provided.
		BeginChargeSound:   # Type: String, No description provided.
		EndChargeSound:   # Type: String, No description provided.
		SelectTargetSound:   # Type: String, No description provided.
		LaunchSound:   # Type: String, No description provided.
		OrderName: ChronoshiftPowerInfoOrder  # Type: String, No description provided.
	GpsWatcher: # Trait documentation is missing.
	GpsPower: # Trait documentation is missing.
		RevealDelay: 0  # Type: Int32, No description provided.
		ChargeTime: 0  # Type: Int32, No description provided.
		Image:   # Type: String, No description provided.
		Description:   # Type: String, No description provided.
		LongDesc:   # Type: String, No description provided.
		AllowMultiple: False  # Type: Boolean, No description provided.
		OneShot: False  # Type: Boolean, No description provided.
		BeginChargeSound:   # Type: String, No description provided.
		EndChargeSound:   # Type: String, No description provided.
		SelectTargetSound:   # Type: String, No description provided.
		LaunchSound:   # Type: String, No description provided.
		OrderName: GpsPowerInfoOrder  # Type: String, No description provided.
	IronCurtainPower: # Trait documentation is missing.
		Duration: 10  # Type: Int32, No description provided.
		Range: 1  # Type: Int32, No description provided.
		ChargeTime: 0  # Type: Int32, No description provided.
		Image:   # Type: String, No description provided.
		Description:   # Type: String, No description provided.
		LongDesc:   # Type: String, No description provided.
		AllowMultiple: False  # Type: Boolean, No description provided.
		OneShot: False  # Type: Boolean, No description provided.
		BeginChargeSound:   # Type: String, No description provided.
		EndChargeSound:   # Type: String, No description provided.
		SelectTargetSound:   # Type: String, No description provided.
		LaunchSound:   # Type: String, No description provided.
		OrderName: IronCurtainPowerInfoOrder  # Type: String, No description provided.
	NukePower: # Trait documentation is missing.
		MissileWeapon:   # Type: String, No description provided.
		SpawnOffset: 0,0  # Type: int2, No description provided.
		ChargeTime: 0  # Type: Int32, No description provided.
		Image:   # Type: String, No description provided.
		Description:   # Type: String, No description provided.
		LongDesc:   # Type: String, No description provided.
		AllowMultiple: False  # Type: Boolean, No description provided.
		OneShot: False  # Type: Boolean, No description provided.
		BeginChargeSound:   # Type: String, No description provided.
		EndChargeSound:   # Type: String, No description provided.
		SelectTargetSound:   # Type: String, No description provided.
		LaunchSound:   # Type: String, No description provided.
		OrderName: NukePowerInfoOrder  # Type: String, No description provided.
	ParatroopersPower: # Trait documentation is missing.
		DropItems:   # Type: String[], No description provided.
		UnitType: badr  # Type: String, No description provided.
		FlareType: flare  # Type: String, No description provided.
		FlareTime: 3000  # Type: Int32, No description provided.
		ChargeTime: 0  # Type: Int32, No description provided.
		Image:   # Type: String, No description provided.
		Description:   # Type: String, No description provided.
		LongDesc:   # Type: String, No description provided.
		AllowMultiple: False  # Type: Boolean, No description provided.
		OneShot: False  # Type: Boolean, No description provided.
		BeginChargeSound:   # Type: String, No description provided.
		EndChargeSound:   # Type: String, No description provided.
		SelectTargetSound:   # Type: String, No description provided.
		LaunchSound:   # Type: String, No description provided.
		OrderName: ParatroopersPowerInfoOrder  # Type: String, No description provided.
	SonarPulsePower: # Trait documentation is missing.
		ChargeTime: 0  # Type: Int32, No description provided.
		Image:   # Type: String, No description provided.
		Description:   # Type: String, No description provided.
		LongDesc:   # Type: String, No description provided.
		AllowMultiple: False  # Type: Boolean, No description provided.
		OneShot: False  # Type: Boolean, No description provided.
		BeginChargeSound:   # Type: String, No description provided.
		EndChargeSound:   # Type: String, No description provided.
		SelectTargetSound:   # Type: String, No description provided.
		LaunchSound:   # Type: String, No description provided.
		OrderName: SonarPulsePowerInfoOrder  # Type: String, No description provided.
	SpyPlanePower: # Trait documentation is missing.
		RevealTime: 6  # Type: Int32, No description provided.
		ChargeTime: 0  # Type: Int32, No description provided.
		Image:   # Type: String, No description provided.
		Description:   # Type: String, No description provided.
		LongDesc:   # Type: String, No description provided.
		AllowMultiple: False  # Type: Boolean, No description provided.
		OneShot: False  # Type: Boolean, No description provided.
		BeginChargeSound:   # Type: String, No description provided.
		EndChargeSound:   # Type: String, No description provided.
		SelectTargetSound:   # Type: String, No description provided.
		LaunchSound:   # Type: String, No description provided.
		OrderName: SpyPlanePowerInfoOrder  # Type: String, No description provided.
	SupportPowerChargeBar: # Trait documentation is missing.
	SupportPowerManager: # Trait documentation is missing.
	TakeCover: # Trait documentation is missing.
		ProneTime: 100  # Type: Int32, No description provided.
		ProneDamage: 0.5  # Type: Single, No description provided.
		ProneSpeed: 0,5  # Type: Decimal, No description provided.
		BarrelOffset:   # Type: Int32[], No description provided.
	RenderInfantryProne: # Trait documentation is missing.
		MinIdleWaitTicks: 30  # Type: Int32, No description provided.
		MaxIdleWaitTicks: 110  # Type: Int32, No description provided.
		IdleAnimations:   # Type: String[], No description provided.
		Image:   # Type: String, No description provided.
		Palette:   # Type: String, No description provided.
		PlayerPalette: player  # Type: String, No description provided.
		Scale: 1  # Type: Single, No description provided.
	TargetableBuilding: # Trait documentation is missing.
		TargetTypes:   # Type: String[], No description provided.
	TargetableSubmarine: # Trait documentation is missing.
		CloakedTargetTypes:   # Type: String[], No description provided.
		TargetTypes:   # Type: String[], No description provided.
	TargetableUnit: # Trait documentation is missing.
		TargetTypes:   # Type: String[], No description provided.
	TeslaInstantKills: # Trait documentation is missing.
	ThrowsParticle: # Trait documentation is missing.
		Anim:   # Type: String, No description provided.
		Offset: 0,0,0,0  # Type: Int32[], No description provided.
		Spread: 0,0  # Type: Int32[], No description provided.
		Speed: 20  # Type: Single, No description provided.
		AnimKey:   # Type: String, No description provided.
		ROT: 15  # Type: Single, No description provided.
	TransformOnCapture: # Trait documentation is missing.
		IntoActor:   # Type: String, No description provided.
		ForceHealthPercentage: 0  # Type: Int32, No description provided.
		SkipMakeAnims: True  # Type: Boolean, No description provided.
	TransformOnPassenger: # Trait documentation is missing.
		PassengerTypes:   # Type: String[], No description provided.
		OnEnter:   # Type: String, No description provided.
		OnExit:   # Type: String, No description provided.
		SkipMakeAnims: False  # Type: Boolean, No description provided.
		BecomeNeutral: False  # Type: Boolean, No description provided.
	Transforms: # Trait documentation is missing.
		IntoActor:   # Type: String, No description provided.
		Offset: 0,0  # Type: int2, No description provided.
		Facing: 96  # Type: Int32, No description provided.
		TransformSounds:   # Type: String[], No description provided.
		NoTransformSounds:   # Type: String[], No description provided.
	Turreted: # Trait documentation is missing.
		ROT: 255  # Type: Int32, No description provided.
		InitialFacing: 128  # Type: Int32, No description provided.
	Valued: # Trait documentation is missing.
		Cost: 0  # Type: Int32, No description provided.
	Tooltip: # Trait documentation is missing.
		Description:   # Type: String, No description provided.
		Name:   # Type: String, No description provided.
		Icon:   # Type: String, No description provided.
	WaterPaletteRotation: # Trait documentation is missing.
		ExcludePalettes:   # Type: String[], No description provided.
	ChooseBuildTabOnSelect: # Trait documentation is missing.
	DebugOverlay: # Trait documentation is missing.
	ResourceClaimLayer: # Trait documentation is missing.
	PlayMusicOnMapLoad: # Trait documentation is missing.
		Music:   # Type: String, No description provided.
		Loop: False  # Type: Boolean, No description provided.
	SmudgeLayer: # Trait documentation is missing.
		Type: Scorch  # Type: String, No description provided.
		Types: sc1,sc2,sc3,sc4,sc5,sc6  # Type: String[], No description provided.
		Depths: 1,1,1,1,1,1  # Type: Int32[], No description provided.
		SmokePercentage: 25  # Type: Int32, No description provided.
		SmokeType: smoke_m  # Type: String, No description provided.
	BaseAttackNotifier: # Trait documentation is missing.
		NotifyInterval: 30  # Type: Int32, No description provided.
	HarvesterAttackNotifier: # Trait documentation is missing.
		NotifyInterval: 30  # Type: Int32, No description provided.
	InfiltrateForExploration: # Trait documentation is missing.
	InfiltrateForCash: # Trait documentation is missing.
		Percentage: 50  # Type: Int32, No description provided.
		Minimum: 500  # Type: Int32, No description provided.
		SoundToVictim: credit1.aud  # Type: String, No description provided.
	RenderShroudCircle: # Trait documentation is missing.
	CloakPaletteEffect: # Trait documentation is missing.
	FogPalette: # Trait documentation is missing.
		Name: fog  # Type: String, No description provided.
	Infiltrates: # Trait documentation is missing.
		InfiltrateTypes: Cash,SupportPower,Exploration  # Type: String[], No description provided.
	CncMenuPaletteEffect: # Trait documentation is missing.
		FadeLength: 10  # Type: Int32, No description provided.
	IonCannonPower: # Trait documentation is missing.
		ChargeTime: 0  # Type: Int32, No description provided.
		Image:   # Type: String, No description provided.
		Description:   # Type: String, No description provided.
		LongDesc:   # Type: String, No description provided.
		AllowMultiple: False  # Type: Boolean, No description provided.
		OneShot: False  # Type: Boolean, No description provided.
		BeginChargeSound:   # Type: String, No description provided.
		EndChargeSound:   # Type: String, No description provided.
		SelectTargetSound:   # Type: String, No description provided.
		LaunchSound:   # Type: String, No description provided.
		OrderName: IonCannonPowerInfoOrder  # Type: String, No description provided.
	CncShellmapScript: # Trait documentation is missing.
	Gdi01Script: # Trait documentation is missing.
	Nod01Script: # Trait documentation is missing.
	PoisonedByTiberium: # Trait documentation is missing.
		Weapon: Tiberium  # Type: String, No description provided.
		Resources: Tiberium,BlueTiberium  # Type: String[], No description provided.
	ProductionAirdrop: # Trait documentation is missing.
		ReadyAudio: Reinforce  # Type: String, No description provided.
		ActorType: c17  # Type: String, No description provided.
		Produces:   # Type: String[], No description provided.
	ProductionQueueFromSelection: # Trait documentation is missing.
		ProductionTabsWidget:   # Type: String, No description provided.
	RenderBuildingRefinery: # Trait documentation is missing.
		HasMakeAnimation: True  # Type: Boolean, No description provided.
		Origin: (0,0)  # Type: float2, No description provided.
		Image:   # Type: String, No description provided.
		Palette:   # Type: String, No description provided.
		PlayerPalette: player  # Type: String, No description provided.
		Scale: 1  # Type: Single, No description provided.
	RenderCargo: # Trait documentation is missing.
		RelativeAltitude: 0  # Type: Int32, No description provided.
		PassengerTypes:   # Type: String[], No description provided.
	RenderGunboat: # Trait documentation is missing.
		Image:   # Type: String, No description provided.
		Palette:   # Type: String, No description provided.
		PlayerPalette: player  # Type: String, No description provided.
		Scale: 1  # Type: Single, No description provided.
	SpawnViceroid: # Trait documentation is missing.
		ViceroidActor: vice  # Type: String, No description provided.
		Probability: 10  # Type: Int32, No description provided.
		Owner: Creeps  # Type: String, No description provided.
		InfDeath: 6  # Type: Int32, No description provided.
	TiberiumRefinery: # Trait documentation is missing.
		DockOffset: 1,2  # Type: int2, No description provided.
		ShowTicks: True  # Type: Boolean, No description provided.
		TickLifetime: 30  # Type: Int32, No description provided.
		TickVelocity: 2  # Type: Int32, No description provided.
		TickRate: 10  # Type: Int32, No description provided.
		DockAngle: 64  # Type: Int32, No description provided.
	WithFire: # Trait documentation is missing.
	WithRoof: # Trait documentation is missing.

```
