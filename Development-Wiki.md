
## Developement Wiki
_Guide is accurate as of update: Alpha v0.1_
> It is recommend to use `LiteDB Studio` to look at the `data.db` encase of a fault in the database, you can install the program [here](https://github.com/mbdavid/LiteDB.Studio).
***
### Sections
* [Components](#components)
	* [ISettingConstruct](#depth-look-into-isettingconstruct-interface)
	* [ISettingControl](#depth-look-into-isettingcontrol-interface)
	* [Views](#views)
* [Configurations](#configurations)
	*  [Creating Configuration File](#creating-configuration-file)
	*  [Creating Configuration File Language](#creating-configuration-file-language)
* [Notes](#notes)

# Components
The program is built *loosely*, a little bit of **MVVM** and **Standardised layouts**.
When viewing the project in VS2019 (or any other IDE), you'll see 2 namespaces/folders:

 - `Component`
	 - This describes that the object holds logic to bind UI Components or any other logic which makes the process easier to manage
 - `UIComponents`
	 - This describes that the object is to be shown in the UI window, this could also be a control of itself to be used.

### Component Folder
Contains:
|File|Goal/Logic  |
|--|--|
|Encryption.cs  | To encrypt/decrypt sensitive information |
|Extensions.cs|Extensions hooked (added) to other data types|
|GameSettingManager.cs|Main manager controller to handle dynamic controls|
|ServerAliasValidation.cs|Used for TextBox Validation - Designed for `ServerView.xaml`|
|SteamCMD.cs|Handles the logic to run, install or update game using `steamcmd.exe`|
|Config.cs|Handles the overall logic of `Caching` and storing to the `Database`|

### UIComponents Folder
Contains:
|File|Goal/Logic  |
|--|--|
|DialogHost.cs|Main logic to create dynamic dialogs to show to the User UI|
|GameSettingControl.cs|Main object container to handle the dynamic controls|
|ISettingConstruct.cs|Interface with strict logic for each dynamic control to apply|
|ISettingControl.cs|Interface with strict logic for each `GameSettingControl` to apply|
|ServerCard.cs|UI Card that almost acts like a Bootstrap Card (MaterialDesign)|

In the folder/namespace "GameSettingComponent" contains:
> All Dynamic Controls inherit `ISettingConstruct`

|File|Goal/Logic  |
|--|--|
|GSCheck.cs|Dynamic control of CheckBox|
|GSCombo.cs|Dynamic control of ComboBox|
|GSInput.cs|Dynamic control of TextBox|
|GSPass.cs|Dynamic control of PasswordBox|
> The objects inheritor/user will inherit `ISettingControl`, which helps the initialisation of these controls 
***
### Depth look into `ISettingConstruct` Interface
The interface/contract ensures that the following properties and methods are implemented for each object:

 - `GameSettingControl` : `self`
	 - It is important that each dynamic control can access its meta-data which is stored into the GSC object - Look into `ISettingControl` to see what default values are _also_ required.
 - `Control` : `GetCmponent()`
	 - A function which returns a `Control` type - just like `TextBox`, `CheckBox`, `StackPanel` etc - to show to the UI - used from GSM (GameSettingManager) to construct each object to display
 - `void` : `Discard()`
	 - Method which just deference's the `self` property for `GCC` to collect the recycled object
  - `string` : `GetParam()`
	 - Returns back a string of the param it handles
 - `bool` : `IsEmpty`
	 - Returns true if the component was never assigned or changed
	 - Always returns `false` on controls where there are only 2 states or value cannot be manually changed
 - `string` : `SaveValue`
	 - Returns the stored value of the control to save to a configuration of the users choice
	 - Returns `string.Empty` if the control is still on default value (not changed)
	 - Returns `Base64` protected string if control is `GSPass`
 - `void` : `LoadValue`
	 - Loads the config value to the actual control
	 - Decrypts `Base64` string to protected password control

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
As of `Alpha 0.1`, the program contains 5 (4) views:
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

# Configurations
## Creating Configuration File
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
	"Server_Name": {...},
	"Password_SVR": {...},
	"Auth_Token": {...},
	"Server_VAC": {...},
}
```
This would create a tab called "General" - remember, this will be translated due to # prefix to the users own language - with 4 available controls with named aliases. These aliases don't require any prefix as these help the configuration file know what to call the control when saving or loading them.

We then have another Tab we can create: "Misc":
```json
"#Misc": {
	"Server_Map": {...},
	"Server_GameMode": {...},
	"Max-Players": {...},
	"Server_Tick": {...},
	"Server_Lan": {...},
}
```
Based on the given information, it creates a new tab for the user to customise what the server should go in terms of what map to load, how many players can join the server, what tickrate the server should run at etc.

Thats all for terms of creating `Dynamic Tab`'s, but we haven't went over the controls!

## Creating Configuration File Language
For now, only `English` (en) suffix detection is available, this will soon be supported!
# Notes 
For now they are no extra notes to consider, take time to analyses what each section does to take full advantage of what this program has to offer.

If you have experience with `.Net Core` for `Linux` or `Mac OS`, much help with `contributions` will be apricated and rightfully credited. 