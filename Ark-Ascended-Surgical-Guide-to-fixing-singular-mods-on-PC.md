This most often is going to apply to those pesky custom cosmetic mods that download in the background and for whatever reason break to the point you can't uninstall the thing without needing to wipe your entire mod directory, the install button is there but fails to install or misbehaves to all points of frustration wanting to toss your pc out a third story window.......well, you could turn off dynamic downloading and avoid seeing anyone else's cosmetics.....though...it can happen to any mod.....since anything that interrupts the download like an old dialup modem phone call.....causes issues ( the folks who remember this know what I'm talking about. Dang I feel old....) 

## _**It's not the modder's or mod's fault....it's the download system and lack of resumption mechanism built into the client**_......take a page from the old pros

![](https://www.getright.com/image/getwin.gif)

***

If you are like many people and value your mod library because you have hundreds you swap between saves or you really....REALLLLLLLY don't want to have to download maps again.....well this guide will save your sanity to not have to delete every single mod by wiping out the mod folder. ( cue fanfare noises ) 

DISCLAIMER: I AM IN NO WAY SHOWING THIS IMAGE TO SAY THERE IS AN ISSUE WITH THE PICTURED MOD. THIS JUST HAPPENS TO BE THE LATEST VICTIM OF THE MOD DOWNLOADING SYSTEM. THERE IS NOTHING INHERENTLY WRONG WITH THE SHOWN MOD. THAT SAID....moving along

<img width="800" height="500" alt="Screenshot 2025-08-05 110229" src="https://github.com/user-attachments/assets/548721b8-0fa5-4771-9f2a-4967bd7ae416" />

***

**1. First off, you are going to need a program called Notepad++ for direct editing of the json library. https://notepad-plus-plus.org/downloads/ ( sure you can do this with a text file but less prone to making....mistakes with proper formatting )**

**2. Once you have that downloaded, you'll need a plugin within the software called json tools ( it's not really needed but makes reading the json soooooo much easier ).**

**3. So at the top, click on plugins and select Plugins admin.**


<img width="934" height="211" alt="Screenshot 2025-08-04 223109" src="https://github.com/user-attachments/assets/039c278b-523d-4999-9a22-8d5920c5a162" />


**4. Scroll through the list and find Json Tools**


<img width="826" height="481" alt="Screenshot 2025-08-04 223129" src="https://github.com/user-attachments/assets/4bf9477e-bb6f-4518-8776-16caa6281053" />


**5. Click on install. It will reload Notepad++ now with the plugin installed.**


<img width="867" height="537" alt="Screenshot 2025-08-04 223141" src="https://github.com/user-attachments/assets/a3b79b73-f9e0-480e-bcf0-fbc6b4060e9e" />


***

**6. Go ahead and close ark if it's running....Now comes the fun part**

> Go up to File, Open, and navigate to your ModUserData folder and select the library.json file. It will be under

> Steam: 
> \SteamLibrary\steamapps\common\ARK Survival Ascended\ShooterGame\Binaries\Win64\ShooterGame\ModsUserData\83374

> Microsoft store:
> \XboxGames\ARK- Survival Ascended\Content\ShooterGame\Binaries\WinGDK\ShooterGame\\ModsUserData\83374

Once opened you'll have the mess that's displayed as the attached. Yuck!

<img width="1080" height="600" alt="Screenshot 2025-08-04 222953" src="https://github.com/user-attachments/assets/66aa0961-32db-4066-9018-19e50fd81de0" />

***

**7. Go up to json tools under plugins and select "Pretty print current Json file"...and it will do just that. Break it out into a nice organized easy to read format.**

<img width="1885" height="675" alt="Screenshot 2025-08-04 223241" src="https://github.com/user-attachments/assets/b46e56a3-245e-4da0-a150-5395f6312cf2" />

***

**8. Next, to locate the mod entry in the the json library code below. Go up to Search, Find tab, then enter either the name of the mod or it's project id from CurseForge's website in the search box click find next.**

<img width="1370" height="746" alt="Screenshot 2025-08-04 231844" src="https://github.com/user-attachments/assets/a0b8b9c6-d273-4267-bc72-ba5d4ab710c0" />

**Take note the mod's identifier information is located at the very top of the section entry. The pathOnDisk is the important bit there as that is what the mod should be stored under on your hard drive. So once the proper section is located, you need to check and see if the actual file folder exists. If it does not then you are going to need to manually purge this mod entry out of your library to get the game to a state to be able to re-install it properly. So go to the following directories and search for the mod folder number identified under the pathOnDisk field after 83374/**

> For steam:
> \SteamLibrary\steamapps\common\ARK Survival Ascended\ShooterGame\Binaries\Win64\ShooterGame\Mods\83374

> For the Microsoft store:
> \XboxGames\ARK- Survival Ascended\Content\ShooterGame\Binaries\WinGDK\ShooterGame\Mods\83374

<img width="605" height="249" alt="Screenshot 2025-08-04 224031" src="https://github.com/user-attachments/assets/58d72f01-6e54-4606-8173-a3124b5b78db" />

Now in the case of broken/invalid files there may not be a path on disk and the status of the mod will say broken or invalid. In that case you will need to refer to the iD line under "details" that contains the projects ID number and search the mods directory for a mod containing that.

<img width="391" height="100" alt="Screenshot 2025-08-10 134913" src="https://github.com/user-attachments/assets/4ddcd432-a865-4c0b-a601-929ba02155e2" />

***

**9. So, if the folder is not in the directory then we will proceed to deleting the entry without the need to kill the folder itself on the drive. If it is there, go ahead and delete it before proceeding to this next step.**

**10. After finishing in the directory, go back to notepad++ and locate the beginning bracket of the mod's section. You are going to highlight everything from that bracket down to the section's ending bracket for the mod you are working with. So click once to the left of the starting bracket and scroll all the way down following the dotted line directly underneath it. The end of the mod section will be marked with a right bracket and a comma after it before the beginning of the next section.**

<img width="842" height="473" alt="Screenshot 2025-08-04 224347" src="https://github.com/user-attachments/assets/17c62962-3133-422d-89f9-769ff094f029" />

<img width="1647" height="739" alt="Screenshot 2025-08-04 224433" src="https://github.com/user-attachments/assets/3f27afad-fd7b-44d3-a116-599218c54f6e" />

**11. While holding shift, click once to the right of the ending bracket with the comma after it. That will select all contents of the mod's library entry. Now, press the backspace key. POOF!...Broken mod entry deleted. Now Save the file, close Notepad++ and re-open Ark Acended. The single mod will now be purged from your proverbial hair to go about pulling it out again should it once again fail.**

<img width="1612" height="664" alt="Screenshot 2025-08-04 224511" src="https://github.com/user-attachments/assets/0a299b33-7caf-452f-964f-684f3a4b53e4" />

Now if for whatever reason your mods don't load in the game.....you probably missed a comma or a parethesis someplace in your copy pasting. Select all the code in the library and punch it into here -> https://jsonlint.com/  click validate. If there is an error it will tell you on what line it is. Most common will one of the two above. If you got a little overzealous may have clipped off a line quote too. 

***
# MANUALLY ADDING MODS TO YOUR LIBRARY

If for whatever reason you are unable to download/install mods the normal way due to a client glitch ( like the install button not doing a darn thing ), so long as you have 2 things you can get by the issue.

1. A copy of the mod's latest JSON library entry which you will need to get from another player who has successfully installed the mod in their library, with the latest version. IE, install notepad++ to grab the section of code you need for this from the steps above in this wiki.....

2. The mods files.....

Most mods can be downloaded from Curseforge's Website from the files tab on the mods respective page. For clients, you want the zip file ending with WINDOWS, not windows server. Unless you are quite literally installing this on a server. The folders will contain the mods name only so you will need to create a folder under the ShooterGame\Mods\83374 parent directory with the same ID number as found on the pathOnDisk line for the mod's json entry to drop the zip contents into.

PREMIUM mods cannot be downloaded off the Curseforge website....for whatever silly reason since they still require client authentication of purchase to use the premium functions or join a server running the mod/map. Anyway, you will also need a copy of the mod folders from another player for those with the latest version for anything premium/freemium at this juncture.  

Once you have both you can install the mod into the game and finally re-join whatever server or save you were playing on. 

You will be working under two directories

**For steam:**
> \SteamLibrary\steamapps\common\ARK Survival Ascended\ShooterGame\Binaries\Win64\ShooterGame\Mods\83374  This is where your mod folders are installed

> \SteamLibrary\steamapps\common\ARK Survival Ascended\ShooterGame\Binaries\Win64\ShooterGame\ModsUserData\83374  This is where your library.json file is

**For the Microsoft store:**
> \XboxGames\ARK- Survival Ascended\Content\ShooterGame\Binaries\WinGDK\ShooterGame\Mods\83374   This is where your mod folders are installed

> \XboxGames\ARK- Survival Ascended\Content\ShooterGame\Binaries\WinGDK\ShooterGame\ModsUserData\83374   This is where your library.json file is

**Part 1**

With your library.json open in notepad++ ( using the pretty print function from the json tools plugin if you haven't already done so ), scroll alllll the way to the bottom and locate the last parenthesis of the last mod section in the library. 

_**( Note, if you don't have ANY mods installed your library will be blank with just the installed mods wording at the top. 
<img width="436" height="151" alt="Screenshot 2025-08-08 022435" src="https://github.com/user-attachments/assets/15778650-ba75-4f9e-ab6c-0e17acfdf7d7" />

In that case, you will need to place your cursor between the [] and press enter....twice...before pasting any mod entries into your library on the empty line you just made.)**_

Otherwise your library will look like the below at the very bottom....
<img width="1423" height="830" alt="Screenshot 2025-08-08 022419" src="https://github.com/user-attachments/assets/7cce86af-0196-41fa-82e1-9185551dc6fd" />

Now, to the immediate right of that parenthesis add a comma, NO SPACES. Then, press enter to create a new line and paste the mod coding you got from ( insert dubious player name here ). If you had no mods installed as mentioned in the note above then you are just pasting in the code the same way without the need to add a comma to anything first.

Each additional mod you are adding will need to have a comma added to the previous mod entry's last parenthesis before making a new line to paste in an additional mod as this differentiates each mod to the game as it reads the library file. And missing commas in json makes for very unhappy applications.....don't ask me how I know this.......

If you have no other mods to put in then you are done editing the json library file. Save the changes and close notepad++   

**Part 2**

Extract or drag and drop the folder containing the mod's assets into the mods directory ( careful not to accidentally drop it into another mod's folder.....that won't work ). The name of the folder for the mod MUST match the folder ID number from the pathOnDisk line for it's respective mod entry you added in the library.json file. Once that is finished, you are all done. Launch the game and you will see the mod's listed in your installed mods. 
<img width="1442" height="683" alt="Screenshot 2025-08-07 215014" src="https://github.com/user-attachments/assets/d91204e6-5675-4f78-9648-59a61b68ce31" />

Now if for whatever reason your mods don't load in the game.....you probably missed a comma or a parethesis someplace in your copy pasting. Select all the code in the library and punch it into here -> https://jsonlint.com/  click validate. If there is an error it will tell you on what line it is. Most common will one of the two above. If you got a little overzealous may have clipped off a line quote too. 

***

# PREVENTING MOD FAILURE IN THE FIRST PLACE

* USE A STABLE CONNECTION: Using wireless is just asking to have dropped packets (this is especially problematic on LARGE mods...like maps), use a cable! Stretch it across the house, move your tv,your computer, drill holes in your walls....whatever you need to. Avoid wireless like the plague to humanity it is....
* TLC YOUR NETWORK ADAPTER: It should go without saying that any good computer owner should keep their system drivers up to date. But if you have been lax in this department....No excuses!! Git to IT! Grab the latest ones off your adapter or motherboard manufacturer's website. Or if feeling lazy, can use one of the many driver update utilities to do it for you. ( chances are, probably will have alot more in this list than just nic drivers if you are acknowledging any of the above....https://www.glenn.delahoy.com/snappy-driver-installer-origin/, indexes (this PC) only to grab only the archives you need. The rest after drivers comes to optimizing your nic adapter settings. Go find it in device manager, right click properties, find the configure button. Crank the transmit/receive buffers to max and turn off all energy saving garbage in there like "green" or "energy efficient ethernet" EEE. Leav the rest alone. TCP/UDP offloading disabling only benefits you if you have a fast, mid to high end cpu capable of handling the checksum calculations efficiently to give the nic more resources to process traffic throughput than checking packet integrity. 
* REGIONAL SERVERS GIVING YOU ISSUES STILL? TRY A VPN: There are several free VPNs out there if you don't want to try the usual $4 a month vpn sub most of the good ones are like. Proton is one such vpn with a free account ( though like all things free you will be bandwidth limited )

* DON'T RELY ON THE SERVER AUTODOWNLOAD ON JOIN: Anytime you look at a modded server you can see the installed mods prior to joining. Mark down that list and go download the mods manually, YOURSELF! Sure it takes longer but having the server kick you out on timeout repeatedly is also asking for trouble. So to save the grief, scrutinize every mod download to ensure it installs properly. 
* CHECK YOUR MODS LIST EVERY TIME FOR UPDATES BEFORE REJOINING A SERVER: That way you always have the proper mod version installed BEFORE joining a server. If you notice a mod needs an update, uninstall it and reinstall it prior to joining...._**UNLESS YOU ARE CURRENTLY DEALING WITH THE MICROSOFT GAMEPASS VERSION THEN DO NOT UNINSTALL, UPDATE ONLY!!!**_