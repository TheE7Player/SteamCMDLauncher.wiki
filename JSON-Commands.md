# JSON Commands for SteamCMDLauncher

> These commands are valid as of version 0.5+

# General Structure

SteamCMDLauncher relies on JSON files to let the user set commands or settings to modify their server needs. There are 2 files that must be added before they can be added officially:

- The Game Settings file (game_setting_`game_appid`.json)

- The Game Settings Localisation file (game_setting_`game_appid`_`culture_lang`.json)

> There must be a game_setting_<appid>_en.json by default (en_GB, en_US etc)

# Schema

There is no fixed schema required for the files, but ideally the file structure should be straight-forward with consistent naming's for each dynamic entity available.

Ideally the JSON Game Setting file should contain the following keys:

- `setup` key (Not necessary but if the application requires arguments, best to implement it into the json)

- At least 1 or more tabs with Localisation support (prefixed with `#` in front)

## Part A: `Setup` Key

If required, the first key pair group should be the `Setup`:

> A command as first line will help the user to know what game it is

```json
// Game Settings for Garrys Mod (4020 - Parent 4000)
{
    "setup": {
        "target": "srcds.exe",
        "precommands": "-console -game garrysmod +clientport 27006 +r_hunkalloclightmaps 0 -ip $IP4",
        "server_join_command": "connect $IP;password $P;"
    },
```

For `Setup` contains the following children-keys:

- `target`  - The application to target (Ideally placed in root server folder)

- `precommands` - Any arguments used at the start of the program, this will save the user for using it/remembering to do so.

- `server_join_command` - Use ideally, this shows a dialog to save the connection command to the users clipboard, without this, an unexperienced user configurating the server may have difficulties to access their server.

The `Setup` keys have some certain `parse-keywords` to make configuring easier:

> Each `parse-keyword` has a prefix of `$`

- `$IP4` - Holds the current machines `IPv4`, assuming the user is running it from the first internet driver available.

- `$IP` - Just like `$IP4` but contains the port information as well.

> Example:
> 
> $IP4 : 192.168.0.4 (Returns IP address only)
> 
> $IP (Assuming port is selected as `27016`) : 192.168.0.4:27016

- `$P` - Holds the servers auto-generated - or user created - password if set

## Note

All the `parse-keywords` - a part from `$IP4` depends on the configuration of the game file. 

`$IP` depends on `PORT` attribute value using the `tag` key on a dynamic entity which controls the port.

`$P` depends on `PASS` attribute value using the `tag` key on a dynamic entity which controls the password to connect to the server.

Lets look at `Garry's Mod` configuration file, to see the `tag` key

> This is a shorten version, with the controls in question in full details

```json
"Server_Name": {},
"Password_SVR": {
      "text": "#Server_Pass",
      "type": "pass",
      "tag": "PASS",
      "can_leave_blank": true,
      "hint": "#Server_Pass_Hint",
      "width": 200,
      "command": "sv_password $",
      "command_prefix": "+",
      "alert": "#Server_Pass_Alert",
      "placeholder": "#Server_Pass_PlaceHolder"
},
"Auth_Token": {},
"Server-Port": {
    "text": "#ServerPort",
    "type": "combo",
    "tag":  "PORT",
    "default": "27015",
    "combo-range": "27010-27030",
    "command": "port $",
    "command_prefix": "-"
},
```

Notice that `Password_SVR` contains a key value called `tag` with value `PASS`, `$P` `parse-keyword` will use this controls value to get the password value to the server.

Notice that `Server-Port` contains a key value called `tag` with value `PORT`, `$IP` `parse-keyword` will use this controls value to get the port to the server, remember the program can fetch the IP address without any control dependency.

## Toggle Tab Enable State

```json
"#SourceMod": {
    "validate-folder": [
      "\\csgo\\addons\\metamod\\sourcemod.vdf",
      "\\csgo\\addons\\sourcemod\\"
  ],
}
```

From the `CS:GO` config example above, you can toggle the enable state of a tab based on what files or folders are available.

In this case, this `SourceMod` tab will only be enabled if the users have the following files () in a string array). If the user doesn't have these files, the tab will not be accessible to the user.

The example makes usage of folder finding and file finding to validate if they have it installed or not.

# Part B: Controls

As of version 0.5, there are 4 controls available:

- `GSInput` - A TextBox field, used for settings that require custom text or naming

- `GSPass` - A Password-Protected field to sensitive information. The program when saving will encrypt the value based on `UUID` of the computer its saved from. This control if stated (`can_leave_blank` will need to be assigned to `true`) will make the control be able to generate passwords for the user.

- `GSCombo` - A ComboBox control which allows a force-collection of options to make, this isn't restricted to just strings (can be used with number ranges). This control has abilities such as reading files from a server folder with a certain file extension.

- `GSCheck` - A CheckBox control which holds 2 possible states: `true` or `false`

Here is a table of which default controls each entity can operate with:

> Excluding the following keys: "text", "type", "command", "command_prefix", "default", "hint", "alert"
> 
> This is due to them being needed/optional as well as being self explanatory.

|         | can_leave_blank | placeholder | width | returns | blank_alert |
| ------- | --------------- | ----------- | ----- | ------- | ----------- |
| GSINPUT | ✔               | ✔           | ✔     | ❌       | ✔           |
| GSPASS  | ✔               | ✔           | ✔     | ❌       | ✔           |
| GSCHECK | ❌               | ❌           | ❌     | ✔       | ❌           |
| GSCOMBO | ❌               | ❌           | ❌     | ❌       | ❌           |

> `can_leave_blank`: Accepts `true` or `false`
> 
> `placeholder`: Accepts `string` quotes only (`""`)
> 
> `width`: Accepts an `integer` only, no `floats `or `double`
> 
> `returns`: Accepts `string` quotes only (`""`) with 2 possible outputs from delimiter `comma` (`,`)
> 
> `returns` can ignore a certain result if a `ignore wildcard` is used (`_`), the string just contain 2 possible values. Left side is `false`, Right side is `true`.
> 
> Example:
> 
> `"returns": "0, 1"` - Value is `0` if `checkbox` is `not checked`, else its `1`.
> 
> `"returns": "disable, _"` - Value is `"disable"` if `checkbox` is `not checked`, else its ignored and not included.

## Specific Keys to Controls

Certain controls contain more functionality than others due to its nature or goal.

### `GSInput`/`GSPass`

#### blank_alert

If the field contains a `can_leave_blank` key set to `false`, then its best practice to include a `blank_alert` key as well - this instructs the program which string to push to the UI dialog to alert the user, as this field is required.

```json
"Auth_Token": {
  "text": "#Server_Auth",
  "type": "pass",
  "can_leave_blank": false,
  "hint": "#Server_Auth_Hint",
  "width": 200,
  "command": "sv_setsteamaccount $",
  "command_prefix": "+",
  "alert": "#Server_Auth_Alert",
  "blank_alert": "#Server_Auth_Empty"
},
```

Evaluating this dynamic control element from `CS:GO` configuration, it tells the program which string to return back to the user if the field is not attended/used.

> Note: When using `alert` key, this instructs the program to create a information box below the element to alert them or notify how to use it etc

#### 

#### write_to

The `GSInput` control has the ability to write to a file.

```json
"SM_Admins": {
  "text": "#SM-Admins",
  "type": "input",
  "can_leave_blank": true,
  "placeholder": "\"STEAM_0:1:XXXXXXXX\" \"99:z\";\"STEAM_0:1:XXXXXXXX\" \"99:z\"",
  "hint": "#SM-Admins-Hint",
  "width": 600,
  "write_to": "\\csgo\\addons\\sourcemod\\configs\\admins_simple.ini"
}
```

This example from `CS:GO` config file shows how you can perform an write operation to assign a file for `SourceMod` to allow the user to select who are admins in their server.

If control has the ability to be left blank, the file will not be overwritten, only if it contains a value.

#### `GSCombo`

This control has access to I/O operations, as well as functioning as a number range box.

```json
"Server-Port": {
  "text": "#ServerPort",
  "type": "combo",
  "tag": "PORT",
  "default": "27015",
  "combo-range": "27010-27030",
  "command": "port $",
  "command_prefix": "-"
},
```

Evaluating this dynamic control element from `CS:GO` configuration, it lets the user select which port to use for the server. 

Notice `tag` is used here, this is needed so the application knows what port it used to allow the user to get a copy of the connection command.

You can use the `default` key if you have a default value, `CS:GO`'s port by default is `27015`. Make sure the `default value` is in range with the items available in the control.

`combo-range` key is used to turn it into a `number range` control. This is determined by the delimiter dash (`-`), which is the MIN number and MAX number to iterate to.

```json
"Server_Map": {
  "text": "#Svr-Map",
  "type": "combo",
  "can_leave_blank": false,
  "carry-dir": true,
  "combo-target": "\\csgo\\maps;*.bsp",
  "hint": "#Svr-Map-Hint",
  "command": "map $",
  "command_prefix": "+"
},
```

Here we see 2 new `keys`: `carry-dir` and `combo-target`.

Both keys tell the program that we require to read folders or files from the server root folder. `carry-dir` is needed in order for `combo-target` to be used.

> `carry-dir` instructs the program the control is needed for I/O operations, any I/O operation without this may be discarded or will achieve unwanted results.

`combo-target` has 2 features: Reading certain file names or Reading folder names

The example above (`"combo-target": "\\csgo\\maps;*.bsp"`) instructs the program to locate the `CS:GO` map folder, and filter files that are the `bsp` extension.

> Note: For now, this process isn't recursive, so it will read what files are not in folders.

To instruct it to read folder names, we don't include the file filter section:

```json
"Server_Gamemode": {
  "text": "#Svr-Gm",
  "type": "combo",
  "can_leave_blank": false,
  "default": "sandbox",
  "carry-dir": true,
  "combo-target": "\\garrysmod\\gamemodes;",
  "hint": "#Svr-Gm-Hint",
  "command": "gamemode $",
  "command_prefix": "+"
}
```

This example uses `Garry's Mod` to read the game mode folders. This lets the program see what game modes the user can run based on the folders available.

Remember to include the `;` as its the delimiter, even if you don't use the file filter.

`combo-strict` can be used to force certain values for the user to pick, these are usually `key-pairs`:

```json
"Server_GameMode": {
  "text": "#SVR_GameMode",
  "type": "combo",
  "default": "Casual",
  "combo-strict": {
      "Casual": "game_type 0 +game_mode 0",
      "Competitve": "game_type 0 +game_mode 1",
      "Wingman": "game_type 0 +game_mode 2",
      "Weapon Expert": "game_type 0 +game_mode 3",
      "Arms Race": "game_type 1 +game_mode 0",
      "Demolition": "game_type 1 +game_mode 1",
      "Deathmatch": "game_type 1 +game_mode 2",
      "Danger Zone": "game_type 6 +game_mode 0"
  },
  "command": "$",
  "command_prefix": "+"
},
```

Notice `combo-strict` is used with `CS:GO` config with pre-configured arguments to make the user has easier control over the game mode for the server.

Each key will be the visual representation of the value, which will be used once the user runs the server.

> Note: Be careful, the example above doesn't contain the prefix, as this is done with `command_prefix`, any command afterwards needs it applied manually

#### `GSCheck`

```json
"Server_Vac": {
  "text": "#Is_Vac",
  "type": "check",
  "default": true,
  "hint": "#Is_Vac_Hint",
  "returns": "insecure, _",
  "command": "$",
  "command_prefix": "-"
}
```

Although explained from above, `GSCheck` requires the `returns` key.

This control helps the user make their `CS:GO` run in `secure` or `insecure` mode based on the value of the `CheckBox`.

If the user unchecks it, then it will input the `-insecure` argument in the launch settings.

If the user has checked it (`default` is set to `true`, so its enabled by default), then the command is ignored, as `returns` states it should ignore `true` values. Remember, this is due to using the `ignore wildcard` for the `true` value (`_`).



Safe dynamic control handling! Try not the break it please, Thank you.


