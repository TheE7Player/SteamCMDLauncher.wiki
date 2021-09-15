## Developement Wiki

__Guide is accurate as of update: Alpha v0.5.1__

> It is recommend to use `LiteDB Studio` to look at the `data.db` encase of a fault in the database, you can install the program [here](https://github.com/mbdavid/LiteDB.Studio).

***

### Sections

* [Debugging](#debugging)
* [Components](#components)
  * [ISettingConstruct](#depth-look-into-isettingconstruct-interface)
  * [ISettingControl](#depth-look-into-isettingcontrol-interface)
  * [Views](#views)
* [Configurations](#configurations)
  * [Creating Configuration File](#creating-configuration-file)
  * [Creating Configuration File Language](#creating-configuration-file-language)
* [Notes](#notes)

# Debugging

The program makes usage of a `vlang` script to get each files `SHA-256 checksums`. This makes the process easier to manage as its now automated to get the latest checksums for each release.

`vlang` is required to be linked from `symlink` (windows) to ensure no problems while building. Environment Path to the `v.exe` is also recommended.

The program uses 7z to package all the files, its best as well to put the path into Enironmental Path Variables as well, but this is not needed if your not planning to distribute it (Please notify if you distributing the project into your own version).

Here is the batch (`.bat`) file to generate the `.rar` automatically:

```batch
@echo off
ECHO Please state the version.
set /p version=Version:

7z a -t7z -mx9 steamcmd_alpha_"%version%".rar -xr!logs -xr!stderr -x!data.db -x!*.pdb -x!*.bat -xr!.due_update -xr!.update_check
```

The file does:

- Gets input (`set /p`) to get what version of the program to store

- Then it archives it at maximum compression (`-mx9`)

- Names the file (`steamcmd_alpha_"%version%.rar"`)

- Recursively ignores all files from `/logs` (`-xr!logs`)

- Recursively ignores all files from `/stderr` (`-xr!stderr`)

- Ignores the `data.db` file (`-x!data.db`)

- Ignores the `pdb` file (`-x!*.pdb`)

- Ignores any bat files (`-x!*.bat`)

- Recursively ignore private/hidden files for being included (`-xr!.due_update -xr!.update_c`)

# Components

The program is built *loosely*, a little bit of **MVVM** and **Standardised layouts**.
When viewing the project in VS2019 (or any other IDE), you'll see 2 namespaces/folders:

- `Component`
  - This describes that the object holds logic to bind UI Components or any other logic which makes the process easier to manage
- `UIComponents`
  - This describes that the object is to be shown in the UI window, this could also be a control of itself to be used.

### Component Folder

Contains:

| File                     | Goal/Logic                                                                                                                    |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| Encryption.cs            | To encrypt/decrypt sensitive information                                                                                      |
| Extensions.cs            | Extensions hooked (added) to other data types                                                                                 |
| GameSettingManager.cs    | Main manager controller to handle dynamic controls                                                                            |
| ServerAliasValidation.cs | Used for TextBox Validation - Designed for `ServerView.xaml`                                                                  |
| SteamCMD.cs              | Handles the logic to run, install or update game using `steamcmd.exe`                                                         |
| Config.cs                | Handles the overall logic of `Caching` and storing to the `Database`                                                          |
| AutoFlushQueue.cs        | Queue with set max items which dequeues when timelimit is hit                                                                 |
| EventHooks.cs            | Handles global events to hook onto to take control over what events are hooked too. (Prevents lots of unwanted subscriptions) |

#### Struct Folder

The `Struct` folder contains smaller purpose `struct` or `classes`:

| File                | Goal/Logic                                                                                                        |
| ------------------- | ----------------------------------------------------------------------------------------------------------------- |
| ServerCardInfo.cs   | Struct which holds information for generating the `Server Card` `UI Component`                                    |
| ServerLog.cs        | Struct which holds the selected servers information (Type, Date and Action) as DOD (`Data-Oriented Design`) style |
| ServerLogBinding.cs | Holds how the information will be displayed to the user to show the information (Binded to a `DataGrid`)          |



### UIComponents Folder

Contains:

| File                  | Goal/Logic                                                         |
| --------------------- | ------------------------------------------------------------------ |
| DialogHost.cs         | Main logic to create dynamic dialogs to show to the User UI        |
| GameSettingControl.cs | Main object container to handle the dynamic controls               |
| ISettingConstruct.cs  | Interface with strict logic for each dynamic control to apply      |
| ISettingControl.cs    | Interface with strict logic for each `GameSettingControl` to apply |
| ServerCard.cs         | UI Card that almost acts like a Bootstrap Card (MaterialDesign)    |

In the folder/namespace "GameSettingComponent" contains:

> All Dynamic Controls inherit `ISettingConstruct`

| File       | Goal/Logic                     |
| ---------- | ------------------------------ |
| GSCheck.cs | Dynamic control of CheckBox    |
| GSCombo.cs | Dynamic control of ComboBox    |
| GSInput.cs | Dynamic control of TextBox     |
| GSPass.cs  | Dynamic control of PasswordBox |

> The objects inheritor/user will inherit `ISettingControl`, which helps the initialisation of these controls 

***

### Depth look into `ISettingConstruct` Interface

The interface/contract ensures that the following properties and methods are implemented for each object:

- `GameSettingControl` : `self`
  
  - It is important that each dynamic control can access its meta-data which is stored into the GSC object - Look into `ISettingControl` to see what default values are _also_ required.

- `Control` : `GetComponent()`
  
  - A function which returns a `Control` type - just like `TextBox`, `CheckBox`, `StackPanel` etc - to show to the UI - used from GSM (GameSettingManager) to construct each object to display

- `void` : `Discard()`
  
  - Method which just deference's the `self` property for `GCC` to collect the recycled object

- `string` : `GetParam(string: info [optional])`
  
  - Returns back a string of the param it handles
  - 0.3 Introduced an optional string, so far used for `GSInput` to get the folder of the server

- `bool` : `IsEmpty`
  
  - Returns true if the component was never assigned or changed
  - Always returns `false` on controls where there are only 2 states or value cannot be manually changed

- `string` : `SaveValue`
  
  - Returns the stored value of the control to save to a configuration of the users choice
  - Returns `string.Empty` if the control is still on default value (not changed)
  - Returns `Base64` protected string if control is `GSPass`

- `void` : `LoadValue(string: value)`
  
  - Loads the config value to the actual control
  - [`GSPass`] Decrypts `Base64` string to protected password control

- `string` : `GetControlType`
  
  - turns the objects name in lower case ("gsinput", "gscombo" etc)

### Depth look into `ISettingControl` Interface

The interface/contract ensures that the following properties and methods are implemented for each object:

- `string` : `Heading`
  - **Required/Suggested**
  - The control description - as TextBlock - which is already presented to the left side
  - With localisation, this will be presented with `#` prefix and translated if supported
- `string` : `Hint`
  - Optional
  - A button on the far right of the control will appear, once clicked a message stating what the control does will be shown to the UI
  - With localisation, this will be presented with `#` prefix and translated if supported
- `string` : `Command`
  - **Required/Suggested**
    - Contains the parameter to generate once the server runs the application
    - **Requires `command` and `command_prefix` in game configuration file to function properly** 
- `string` : `defaultValue`
  - Optional
    - Sets the default value (if used) to the control
- `string` : `PlaceHolder`
  - Optional
  - Sets a Placeholder in `GSInput` only, this will be grey highlight text if the `GSInput` has no text assigned
  - With localisation, this will be presented with `#` prefix and translated if supported
- `bool` : `canBeBlank`
  - Optional
  - If the control requires an input, this will throw an error if left blank if the user attempts to run without this being assigned/change
- `double` : `Width`
  - Optional
  - Assigns the controls width if supported by the control type, most controls are auto-sized by default

***

## Views

As of `Alpha 0.3`, the program contains 6 (5) views:

- `App.xaml`
  - Although not a view, contains the `EntryPoint` of the program, if the user holds `RIGHT SHIFT` while booting the program - the `extra.xaml` view will appear with options to delete, clear program files it uses for caching.
- `extra.xaml`
  - This window will show options to the user that are possible to do with Caching. This can be the details of server location, steamexe location, server aliases and server loggings (When server started, ended etc)
- `main_view.xaml`
  - The main view of the application if the user already has servers assigned and ready to go. From here the user can select a server to manage, or add a new one from this window.
- `ServerView.xaml`
  - This is the Server View - where the user can assign their aliases for them to remember what the server will be used for. From here they can update or validate their files, change some arguments and able to save or load configs they made.
- `setup.xaml`
  - This window is the used for selecting the steamexe location or new server. This will be the main window if the user boots the program for the first time. If steamexe is allocated, the user doesn't need to reallocate the location if they want to add another server in the future. From here, they can use to select an already installed server folder or choose from 59 available games to install the dedicated server for. In **4 clicks**, your already installing a **new dedicated server**! 
- `exception.xaml`
  - This window appears if running on `RELEASE` on from `0.2` onwards, it shows what type of exception is raised during execution. The file logs the exception into a folder near the executable path called `stderr`.

# Configurations

## Creating Configuration File

> These JSON events are accurate as of `0.3` under, up to date version is [here](https://github.com/TheE7Player/SteamCMDLauncher/wiki/JSON-Commands).

In order to support a game, its important to follow the structure provided to avoid any issues.

The `JSON` file will require the following naming convention:
game_setting_[app_id].json

And its language support file:
game_setting_[app_id]_[Lang(2)].json ( Where lang is only 2 characters max: `en`, `fr` etc )

Here are the following rules:

It's recommend to create a `setup` key-pair, as this instructs the program to find the correct exe to run, as well as supporting any extra arguments that the user doesn't need to worry about.

```json
{
  "setup": {
  "target": "<insert your exe to run here, relative pathing only!>",
  "precommands": "<insert any arguments here to used first before the other arguments>"
  }
}
```

Lets use the already created config for `Counter Strike: Global Offsensive` as an example:

```json
"setup": {
    "target": "srcds.exe",
    "precommands": "-game csgo -console"
},
```

Comments are supported but please do not use them inside objects as this may confuse the parser, keep comments as first character of the line!

Each section (key-pair) after this (setup) key-pair will be dynamically created into a `Tab`.

Start with a Hashtag (#) prefix to allow the program to translate this into other languages.
Consider the following:

```json
"#General": {
    "Server_Name": {},
    "Password_SVR": {},
    "Auth_Token": {},
    "Server_VAC": {},
}
```

This would create a tab called "General" - remember, this will be translated due to # prefix to the users own language - with 4 available controls with named aliases. These aliases don't require any prefix as these help the configuration file know what to call the control when saving or loading them.

We then have another Tab we can create, "Misc":

```json
"#Misc": {
    "Server_Map": {},
    "Server_GameMode": {},
    "Max-Players": {},
    "Server_Tick": {},
    "Server_Lan": {},
}
```

Based on the given information, it creates a new tab for the user to customise what the server should go in terms of what map to load, how many players can join the server, what tick rate the server should run at etc.

That's all in terms for creating `Dynamic Tab`'s, but we haven't went over the controls!

For now, lets just go over one control to get the hang of things:

```json
"Server_Name": {
  "text": "#Server_Name",
  "type": "input",
  "can_leave_blank": true,
  "placeholder": "Counter-Strike: Global Offsensive",
  "width": 300,
  "command": "hostname $",
  "command_prefix": "+"
},
```

So we have a control of an alias called "Server_Name". This will let the configuration file know what its called to save or load for the user later on.

So the text attribute contains what the label of the control is. In this case, it relies on the language file to get the text (due to the hashtag (#) prefix)... lets see what that is:

```json
// game_setting_740_en.json
"#General": "General",
"#Misc": "Misc",
"#Server_Name": "Server Name", // <-- This is what the label's value will be!
"#Is_128_Tick": "Is 128 Tick",
"#Is_128_Tick_Hint": "If true, it will run the server on 128 tick - 64 tick if unchecked.",
```

Everything here seems simple, we know its output type, its width - but what about the `command` and `command_prefix`?

Good scripted question! This helps the program to know what the command should be, you may use it without the `command_prefix`    attribute, but it makes it slightly more manageable.

What about the `$` sign?
Another interesting scripted question. This dollar sign symbol instructs the program to replace it with the value of the control.

So in this case, it means it will replace the text in the quotes to whatever the user inserts into the program.
So `hostname $` if the user inserts "cool-server" will produce the following argument on launched: 
```-hostname cool-server```.

If the user leaves this field blank - `can_leave_blank` is `true` in this case - this command will not be added to the final argument list once the user runs the server.

***

Cool - what other `type`'s are their?
For now (Alpha 0.1) there are 4 controls available:
"input", "pass", "check" and  "combo"

***

## "pass" control

This is a creditional-sensitive control, which hides the user input from plain characters. This is necessary for security reasons, such as protecting your `Authorisation Token` to run the server, or its `Password`.

If `can_leave_blank` field is used for this control, it will generate a save random password to ensure no one can access your server without permission! For now this is forced, but may be relaxed in later versions.

## "check" control

This is a CheckBox in plain-sight.

The "check" control supports `ignore wildcards` to ignore states if the command is only needed for one state. Consider the following:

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

Using the `returns` attribute, returns values based on if its checked or not.

> 'returns' uses notation: " false ,  true " with possible wildcard "_"

So when the user runs the program, the argument is only added to the final list if the checkbox is not checked. If the user wants to make the server secure, the argument is ignored as the game has it in secure mode.

Another example of "check" controls "returns" property:

```json
"Server_Tick": {
  "text": "#Is_128_Tick",
  "type": "check",
  "default": false,
  "hint": "#Is_128_Tick_Hint",
  "returns": "64, 128",
  "command": "tickrate $",
  "command_prefix": "-"
},
```

So if the user has this checkbox not checked (false) then it will produce `-tickrate 64`, if true will instead produce  `-tickrate 128`. Remember left side is the `false` value and right side being `true` value.

## "combo" control

This control is more complex due to what it has to offer.

Lets look at the first attribute available called `combo-struct`:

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

`combo-strict` tells the dynamic control to force the following elements into the list with its required values.

Each "key" is what is shown to the user with each "value" being the corresponding command to use.

This goes along side the `command` attribute, which makes selecting a game mode more easier for the user - as they don't need to remember the following numbers from above!

Note that the `command` attribute is only just the symbol, this is so we only get the command.

***

Lets now looking into ranges with `combo-range`:

```json
"Max-Players": {
  "text": "#MaxP",
  "type": "combo",
  "default": "1",
  "combo-range": "1-50",
  "command": "maxplayers_override $",
  "command_prefix": "+"
},
```

Its important to ensure that styling for `combo-range` is exact.

> styling rule consists of: ( Lowest Number ) - ( Highest number )

So if you wanted a range of 1 to 10, you'd use: `"combo-range": "1-10"`.
The range only supports numbers, using string or any other type may crash the program - hurray!

***

Lets look into the most advanced feature available currently: `carry-dir` with `combo-target`

These 2 attributes instructs the program that we require to read specific files from the server folder.

Consider the following:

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

This key-pair looks into the `maps` folder inside `csgo`.

For now, it only supports `one-way directory` and `single file filtering` - more support will be available in later builds.

> Styling consists of: [folder];*.[file-extension]
> Also note "\\\\" is important as this is how the program links directories!

So lets say, we want to load workshop maps only - we'll change it to this instead:

```json
"combo-target": "\\csgo\\maps\\workshop;*.bsp"
```

As of now, the program doesn't support without file extension filtering - this may break as this isn't intended.

> Ensure that the end of the folder path doesn't contain double backslashes

## New from 0.3

### Toggle the tab state based on folders/files

From `0.3`, it introduced a new property called `validate-folder`. This is an `string array` of `folders` or `files` to find to change the enable state of the tab.

```json
"#SourceMod": {
    "validate-folder": [
      "\\csgo\\addons\\metamod\\sourcemod.vdf",
      "\\csgo\\addons\\sourcemod\\"
    ],
    ...
  }
```

So based on `validate-folder`, the tab will be enabled if the file has been found or the `sourcemod` folder exists inside the server directory of the game files.

### Write to file

In the case of `Sourcemod` for `CS:GO`, there is a file called `admins_simple.ini` which holds admin rules for players to gain access to certain commands. The new attribute - which is only available for `GSInput` control - is `write_to`. Which takes a relative path to where the file should be written.

> For now, the file will be overwritten if there is already content in the file, be safe and create a backup before running.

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

If the input - given above - is empty, the file will be ignored. But if there is content in the input field, whatever is written will be applied to the file.

The default separator is `;`, as stated from the `placeholder` attribute.

## Creating Configuration File Language

From `0.3` the program can now support different languages... ensure you know your languages first 2 characters, as this is how the program identities what language your running.

# Notes

For now they are no extra notes to consider, take time to analyses what each section does to take full advantage of what this program has to offer.

If you have experience with `.Net Core` for `Linux` or `Mac OS`, much help with `contributions` will be apricated and rightfully credited. 