# Main Menu
## Main Options
### Auto Crack
* Automatically crack a game.
### Delete TEMP File
* Delete temporary files including configured steam_settings folder,cached Steam App List (Used by App ID Finder) and Goldberg emulator download files.
### Restore Crack
* Restore cracked game cracked by Steam auto crack.
### Generate Crack Only Files
* Generate crack only files which can be applied on clean Steam game files.
### About
* Infos about Steam auto crack.
### Exit
* Exit Steam auto crack.
## Exe Crack Options
* These options is used to unpack Steamstub DRM packed files.
### Auto Unpack SteamStub
* Unpack SteamStub and backup the original file.
### Auto Find EXE and Unpack SteamStub
* Automatically find all SteamStub packed file and unpack them.
## Steam Emulator Options
* These options is about Goldberg Steam emulator.
### Auto Apply Goldberg Steam Emulator
* Copy and replace Goldberg Steam emulator with `steam_settings` folder.
### Auto Find and apply Goldberg Steam Emulator
* Automatically Find Steam API dll and replace them with Goldberg Steam emulator and copy `steam_settings` folder.
### Goldberg Steam Emulator Configuration
* Configure settings about Goldberg steam Emulator.
### Update/Download Goldberg Steam Emulator
* Update or download latest version of Goldberg Steam emulator.
## Log
* Some useful infos will be logged. 
* You can check the cracking process on the log.

***

# Auto Crack
## Game Path
* Set the Steam clean game file path (Make sure to choose the root game path, for example in UE4 games you should the folder include `Engine` folder).
## Change Default Save Path
* Same from as the option in `Auto Find and apply Goldberg Steam Emulator`.
## Steam App ID
* Same from the option in `Goldberg Steam Emulator Configuration`.
## Generate Game Info
* Same from as options in `Goldberg Steam Emulator Configuration`.
## Settings 
* Same from as options in `Goldberg Steam Emulator Configuration`.
## Generate Steam Interfaces
* Same from as options in `Goldberg Steam Emulator Configuration`.
## Start Crack
* Start the crack process.
* The `Delete Previous steam_settings Folder` is same as  `Goldberg Steam Emulator Configuration`'s.
***

# Restore Crack
## Game Path
* Set the cracked game file (cracked with Steam auto crack) path.

***

# Generate Crack Only Files
* Crack only files will be generated in the `Crack` folder.
* Enable `Generate Auto Unpacker` will generate `Apply_Crack.exe` in the crack only file to unpack SteamStub.
## Game Path
* Set the cracked game file (cracked with Steam auto crack) path.
## Output Path
* Set the place to put crack only file.
## Create Readme.txt
* Create Crack_Readme.txt which include infos to apply the crack only file.
## Pack Crack Files with .zip archive
* Pack Crack Files with Crack.zip archive.

***

# Auto Unpack SteamStub
* Files will be unpacked using steamless, original `.exe` will be renamed to `.exe.bak`,the unpacked `.unpacked.exe` will be renamed to `.exe`.
## .exe File Path 
* The SteamStub packed .exe path.

***

# Auto Find EXE and Unpack SteamStub
* Function same as `Auto Unpack SteamStub`, automatic `.exe` file finder included.
## Game Path
* Set the path including SteamStub packed file.
## Unpack
* Start the unpack process.

# Auto Apply Goldberg Steam Emulator
* Replace Steam API dll to Goldberg one with steam_settings folder included.
## steam_api(64).dll Path
* Choose the Steam API dll to replace.
## Change Default Save Path
* Default save path: `C:\Users\<Your windows user name>\AppData\Roaming\Goldberg SteamEmu Saves\<appid>\settings`
* Create a `local_save.txt` beside steam_api(64).dll to change default Goldberg emulator game save path.

***

# Auto Find and apply Goldberg Steam Emulator
* Function same as `Auto Apply Goldberg Steam Emulator`, automatic `steam_api(64).dll` file finder included.
## Game Path
* Set the path including `steam_api(64).dll` file.
## Change Default Save Path
* Same From `Auto Apply Goldberg Steam Emulator`

***

# Goldberg Steam Emulator Configuration
## Steam App ID
* Set the Steam App ID.
* App ID can be found using built-in `App ID Finder` or [SteamDB](https://steamdb.info/).
## Generate Game Info
* Generate game info including DLCs,achievemets info for Goldberg Steam emulator.
* `Delete Previous steam_settings Folder` is for delete old Goldberg Steam emulator config.
### Generate Online
* If unchecked will only generate `steam_appid.txt` including game App ID Infos.
### Use Steam API Key
* Unchecked: Use xan105 API to generate game infos.
* Checked: Use official Steam API to generate game infos (Steam API key is required).
### Generate Achievement Images
* Generate game achievement images (icons) for Goldberg Steam emulator (Generate images can take longer time and is almost unnecessary)
## Settings 
* Goldberg Steam emulator settings (See Readme_release.txt in Example folder for more info).
* `Force` is used to make the emulator ignore certain global settings.
### Language
* Set the language the emulator will report to the game.
* Default language settings will generated from your system language.
### Listen Port
* Set the UDP/TCP port the emulator listens on (You should probably not change this because everyone needs to use the same port or you won't find yourselves on the network).
### Account Name
* Set your name in game.
### Steam ID
* Set your emulator steam id
* If your saves for a game are locked to a specific steam id you need to change this value.
### Offline mode
* Enable Steam emulator Offline mode.
* Some games that connect to online servers might only work if the Steam emulator behaves like steam is in offline mode.
### Disable Networking
* Disable all the networking functionality of the Steam emulator.
### Disable Overlay
* Disable the Steam emulator overlay. 
* This is for games that depend on the steam overlay to let people join multiplayer games.
* Use SHIFT-TAB to open the overlay.
### Custom Broadcast IP
* Set custom ips (or domains) which the emulator will send broadcast packets to.
### Open Example
* Open Goldberg Emulator Example Folder.
### Open Setting Folder
* Open Goldberg Emulator `steam_settings` folder.
## Generate Steam Interfaces
* If your game has an original steam_api(64).dll older than may 2016 (Properties->Digital Signatures->Timestamp) you might have to do this.
### steam_api(64).dll.bak Path
* Set the backuped steam_api(64).dll.bak path.
## Save
* Save the info in the `Setting` area.
### 

***

# Update/Download Goldberg Steam Emulator
## Check Latest Version
* Check Latest Goldberg Steam emulator Version.
## Use Experimental Build
* Use Goldberg Steam emulator experimental build.


***

# AppID Finder
* The first start after delete TEMP file can take a longer time.
## Fuzzy Search
* The lower `Delta` will give more results, but search accuration will be lower. (Default is 0.5 for best results)
* If fuzzy search is disabled, will use exact search.
