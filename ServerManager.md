### [Download](https://github.com/cjshmyr/OpenRAServerManager)

### About
OpenRAServerManager was built to easily manage multiple OpenRA dedicated server instances. Dedicated servers are defined in a `settings.json` file and started with a `start` command.

### Features
- Control servers via console input or an IRC channel.
- Live output (stdout) capture from a server.
- Start or stop batches of servers with varying configurations.
- Hot-reloading: updating settings.json and reloading the configuration will apply setting changes upon restart.
- View state of online and offline servers.

### Planned features:
- Easier server setup through generating or updating the settings.json.
- Automatically restart servers that crash.
- A global ban-list.
- Gracefully shutting down servers (waiting for all players to finish before stopping).
- Using the resource.openra.net API for map syncing.

### Requirements
As long as your machine can run OpenRA, it can run this!

### Setup
- Modify the `settings.json` file with this project. A blank template is also provided. 
- Run `OpenRAServerManager.exe` (on Linux/Mac, use `mono OpenRAServerManager.exe`)). Commands can be input through the console or optionally through IRC.

`settings.json` example:
```json
{
  "IRCConfiguration": {
    "UseIRC": true,
    "CommandPrefix": ".",
    "Nickname": "serverbot",
    "Realname": "my dedicated server bot",
    "Username": "serverbot",
    "Server": "irc.openra.net",
    "Port": 6667,
    "Channel": "#myserverbot",
    "TrustedNicknames": [ "admin1", "admin2" ]
  },
  "ServerConfigurations": [
    {
      "ExecutablePath": "C:\\Path\\To\\OpenRA\\",
      "Mod": "ra",
      "Name": "Awesome Dedicated RA Server #1",
      "Port": 1234,
      "AdvertiseOnline": true,
      "LockBots": true,
      "Bans": [ "155.1.2.3", "155.1.2.3" ],
      "DedicatedLoop": true
    },
    {
      "ExecutablePath": "/usr/lib/openra",
      "Mod": "ts",
      "Name": "Private TS Server",
      "Port": 1235,
      "Password": "pwd",
      "AdvertiseOnline": false,
      "LockBots": false,
      "Bans": [ "155.1.2.3", "155.1.2.3" ],
      "DedicatedLoop": true
    }
  ]
}
```

A detailed list of fields can be found [on the wiki](https://github.com/cjshmyr/OpenRAServerManager/wiki/Settings).

### Commands
- `help` - lists all commands.
- `reload` - reloads settings.json - if you make changes to a server's settings while running, they will be applied on restart.
- `start <port>` - starts all servers, or the server belonging to specified port.
- `stop <port>` - stops all servers, or the server belonging to specified port.
- `status` - displays status of all online/offline servers.