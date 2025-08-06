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
> \SteamLibrary\steamapps\common\ARK Survival Ascended\ShooterGame\Binaries\Win64\ShooterGame\Mods\83374\ModUserData\

> Microsoft store:
> \XboxGames\ARK- Survival Ascended\Content\ShooterGame\Binaries\WinGDK\ShooterGame\Mods\83374\ModUserData\

> Once opened you'll have the mess that's displayed as the attached. Yuck!

<img width="1080" height="600" alt="Screenshot 2025-08-04 222953" src="https://github.com/user-attachments/assets/66aa0961-32db-4066-9018-19e50fd81de0" />

***

**7. Go up to json tools under plugins and select "Pretty print current Json file"...and it will do just that. Break it out into a nice organized easy to read format.**

<img width="1885" height="675" alt="Screenshot 2025-08-04 223241" src="https://github.com/user-attachments/assets/b46e56a3-245e-4da0-a150-5395f6312cf2" />

***

**8. Next, to locate the mod entry in the the json library code below. Go up to Search, Find tab, then enter either the name of the mod or it's project id from CurseForge's website in the search box click find next.**

<img width="1370" height="746" alt="Screenshot 2025-08-04 231844" src="https://github.com/user-attachments/assets/a0b8b9c6-d273-4267-bc72-ba5d4ab710c0" />

**Take note the mod's identifier information is located at the very top of the section entry. The pathOnDisk is the important bit there as that is what the mod should be stored under on your hard drive. So once the proper section is located, you need to check and see if the actual file folder exists. If it does not then you are going to need to manually purge this mod entry out of your library to get the game to a state to be able to re-install it properly. So go to the following directories and search for the mod folder number identified under the pathOnDisk field after 83374/**

> For steam:
> \SteamLibrary\steamapps\common\ARK Survival Ascended\ShooterGame\Binaries\Win64\ShooterGame\Mods\83374\Mods\

> For the Microsoft store:
> \XboxGames\ARK- Survival Ascended\Content\ShooterGame\Binaries\WinGDK\ShooterGame\Mods\83374\Mods

<img width="605" height="249" alt="Screenshot 2025-08-04 224031" src="https://github.com/user-attachments/assets/58d72f01-6e54-4606-8173-a3124b5b78db" />

***

**9. So, if the folder is not in the directory then we will proceed to deleting the entry without the need to kill the folder itself on the drive. If it is there, go ahead and delete it before proceeding to this next step.**

**10. After finishing in the directory, go back to notepad++ and locate the beginning bracket of the mod's section. You are going to highlight everything from that bracket down to the section's ending bracket for the mod you are working with. So click once to the left of the starting bracket and scroll all the way down following the dotted line directly underneath it. The end of the mod section will be marked with a right bracket and a comma after it before the beginning of the next section.**

<img width="842" height="473" alt="Screenshot 2025-08-04 224347" src="https://github.com/user-attachments/assets/17c62962-3133-422d-89f9-769ff094f029" />

<img width="1647" height="939" alt="Screenshot 2025-08-04 224433" src="https://github.com/user-attachments/assets/3f27afad-fd7b-44d3-a116-599218c54f6e" />

**11. While holding shift, click once to the right of the ending bracket with the comma after it. That will select all contents of the mod's library entry. Now, press the backspace key. POOF!...Broken mod entry deleted. Now Save the file, close Notepad++ and re-open Ark Acended. The single mod will now be purged from your proverbial hair to go about pulling it out again should it once again fail.**

<img width="1612" height="864" alt="Screenshot 2025-08-04 224511" src="https://github.com/user-attachments/assets/0a299b33-7caf-452f-964f-684f3a4b53e4" />

***

# PREVENTING MOD FAILURE IN THE FIRST PLACE

* USE A STABLE CONNECTION: Using wireless is just asking to have dropped packets (this is especially problematic on LARGE mods...like maps), use a cable! Stretch it across the house, move your tv,your computer, drill holes in your walls....whatever you need to. Avoid wireless like the plague to humanity it is....
* TLC YOUR NETWORK ADAPTER: It should go without saying that any good computer owner should keep their system drivers up to date. But if you have been lax in this department....No excuses!! Git to IT! Grab the latest ones off your adapter or motherboard manufacturer's website. Or if feeling lazy, can use one of the many driver update utilities to do it for you. ( chances are, probably will have alot more in this list than just nic drivers if you are acknowledging any of the above....https://www.glenn.delahoy.com/snappy-driver-installer-origin/, indexes (this PC) only to grab only the archives you need. The rest after drivers comes to optimizing your nic adapter settings. Go find it in device manager, right click properties, find the configure button. Crank the transmit/receive buffers to max and turn off all energy saving garbage in there like "green" or "energy efficient ethernet" EEE. Leav the rest alone. TCP/UDP offloading disabling only benefits you if you have a fast, mid to high end cpu capable of handling the checksum calculations efficiently to give the nic more resources to process traffic throughput than checking packet integrity. 
* REGIONAL SERVERS GIVING YOU ISSUES STILL? TRY A VPN: There are several free VPNs out there if you don't want to try the usual $4 a month vpn sub most of the good ones are like. Proton is one such vpn with a free account ( though like all things free you will be bandwidth limited )

* DON'T RELY ON THE SERVER AUTODOWNLOAD ON JOIN: Anytime you look at a modded server you can see the installed mods prior to joining. Mark down that list and go download the mods manually, YOURSELF! Sure it takes longer but having the server kick you out on timeout repeatedly is also asking for trouble. So to save the grief, scrutinize every mod download to ensure it installs properly. 
* CHECK YOUR MODS LIST EVERY TIME FOR UPDATES BEFORE REJOINING A SERVER: That way you always have the proper mod version installed BEFORE joining a server. If you notice a mod needs an update, uninstall it and reinstall it prior to joining....