### Location
* Windows: `My Documents\OpenRA\settings.yaml`
* Mac OSX: `~/Library/Application Support/OpenRA/settings.yaml`
* Linux: `~/.openra/settings.yaml`

If you create the folder `Support` relative to the OpenRA main directory, everything including settings gets stored there to aid portable installations.

### Default settings.yaml values
As of playtest-20121104, the following settings.yaml values were supported and had the specified defaults:

```yaml
Player:
	Name: Newbie
	ColorRamp: 75,255,180,25
	LastServer: localhost:1234

Game:
	Mods: ra
	TeamChatToggle: False
	ShowShellmap: True
	ViewportEdgeScroll: True
	MouseScroll: Standard
	ViewportEdgeScrollStep: 10
	Timestep: 40
	ConnectTo:

Sound:
	SoundVolume: 0.5
	MusicVolume: 0.5
	VideoVolume: 0.5
	Shuffle: False
	Repeat: False
	ShellmapMusic: True
	Engine: AL
	SoundCashTickType: Extreme

Graphics:
	Renderer: Gl
	Mode: PseudoFullscreen
	FullscreenSize: 0,0
	WindowedSize: 1024,768
	PixelDouble: False
	CapFramerate: False
	MaxFramerate: 60
	BatchSize: 8192
	NumTempBuffers: 8
	SheetSize: 2048

Server:
	Name: OpenRA Game
	ListenPort: 1234
	ExternalPort: 1234
	AdvertiseOnline: True
	MasterServer: http://master.open-ra.org/
	AllowUPnP: False
	AllowCheats: False
	Map:
	Ban:
	TimeOut: 0
	Dedicated: False
	DedicatedLoop: True
	DedicatedMOTD:

Debug:
	BotDebug: False
	PerfText: False
	PerfGraph: False
	LongTickThreshold: 0.001
	SanityCheckUnsyncedCode: False
	Samples: 25
```

### Setting a custom fullscreen resolution
```yaml
	Graphics:
		Mode: Fullscreen
		FullscreenSize: <CUSTOM WIDTH>,<CUSTOM HEIGHT>
```

### Using the Cg Renderer
```yaml
	Graphics:
		Renderer: Cg
```