
## Developement Wiki
_Guide is accurate as of update: Alpha v0.1_

***
### Sections
* [Components](#Components)
* [Configurations](#Configurations)
* [Notes](#Notes)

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

# Configurations

# Notes 
