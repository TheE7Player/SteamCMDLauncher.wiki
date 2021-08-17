## Setup

First thing to do is the check that the exe `SHA-256` checksum is the same as the release has provided - If no, please contact as soon as possible as this may be a virus or dupe aimed to destroy or gather information.

> SteamCMDLauncher should NEVER ask for your steam creditionals - despite GSLT token - or computer password/creditionals. Report the application if it asks for anything non-related to the server!

Install the `.rar` to a location that is easily accessible and has `read` and `write` access rights to avoid complications with the program.

Ensure you have installed SteamCMD prior to running the program. SteamCMDLauncher doesn't do this for you for security reasons.

You can download it from Valve directly from [here](https://developer.valvesoftware.com/wiki/SteamCMD).

> I do not take responsibility for any damages taken from this link, ensure your downloading steamcmd from a reliable source. The link here has a chance to be hijacked, so ensure its `developer.valvesoftware.com` with `https` enabled prior to downloading.

Keep note of the location of where steamcmd will be installed, we'll need this later on.

## First time setup

When you boot SteamCMDLauncher for the first time, you'll be presented to the `Setup` Window.
![setup window](https://raw.githubusercontent.com/wiki/TheE7Player/SteamCMDLauncher/tutorial/A.png)
From the numbers:

- 1 - SteamCMD location
  
  - This will be where `steamcmd.exe` is installed in your computer

- 2 - Sever Folder Location
  
  - Use this after stating where `steamcmd.exe` is located, it should become enabled. After pressing the button, locate where the folder you have your pre-installed server files located. SteamCMDLauncher will then try its best to find what game your running - If successful, it will iterate threw each game it might have found.
    
    > Follow the rest of these instructions if you want to install a new dedicated game server

- 3 - Game to install
  
  - Select from 59 available games to install the dedicated server for, these are the games that support to download without a need of a steam account assigned to it.
  - > Some games require a GSLT token, which can only be assigned to an active steam account.

- 4 - Install location
  
  - Select where the installation will be, ensure you have enough storage space available before continuing!

- 5 - Install the files
  
  - Now your ready to rock and roll! Remember, depending on the file size of the server files and your broadband speed - this can take from 5 minutes to 2 hours! Please keep the program open during this process to avoid difficulties later on.
    
    ## Main Window
    
    If you have done this process, the next time you boot up the program - you'll see this screen!

![setup window](https://raw.githubusercontent.com/wiki/TheE7Player/SteamCMDLauncher/tutorial/B.png)

- 1 - Add Another Server
  
  - You have unlimited space to add as much servers as you want.

- 2 - Refresh Controls
  
  - If you want to see something reflected press this button - Note that not everything will reflect, sometimes you need to restart the program to see it.

- 3 - Server Cards
  
  - These neat little things are what you see for each available server you can manage. Each card contains 5 elements.

- 4 - Server Alias and Folder Link Status
  
  - This will contain what you named the server and if the folder still exists.
  
  - Alias names (by default) are numbered, but you can change it from the [6] "View" button
  
  - If the link icon displays as an broken link, this means the folder that was initially assign has been changed or doesn't exists anymore. Don't worry, SteamCMDLauncher will prompt you to select the new location if so.

- 5 - View Folder Button
  
  - This button (if link exists) shows the server files in the explorer window (windows)
  - Click this button if the link is broken, the program will then prompt you to locate the new location

- 6 - View Button
  
  - This button will show a new window based on the `Server Card` you selected.
  - Clicking this button when the link is broken will result in a prompt stating the operation is invalid.



## Server View

todo