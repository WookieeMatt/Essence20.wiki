Install Visual Studio Code [Visual Studio Code - Code Editing. Redefined](https://code.visualstudio.com/)

In Github Desktop, go to File-Clone Repository and enter the URL https://github.com/foundryvtt/foundryvtt-cli.git and sync it whereever you would like on your system. 

Still in GitHub Desktop, once again go to File-Clone Repository and enter the URL https://github.com/WookieeMatt/Essence20.git, For ease you should sync that to C:\users\<username>\AppData\Local\FoundryVTT\Data\systems\essence20 

In Visual Studio Code, navigate to where you are syncing the Foundry VTT CLI and then run in the terminal window. 
npm install -g @foundryvtt/foundryvtt-cli
fvtt configure set installPath: 'C:/Program Files/Foundry Virtual Tabletop'
fvtt configure set dataPath: 'c:/users/<username>/AppData/Local/FoundryVTT'
fvtt package workon "essence20" --type "System"
fvtt package pack "compendiumName" 
(this is the name of the folder)
This will put all existing items into the Compendium that you are working on. 

Open Foundry and enter the items you are working on. When you are done close Foundry and run the following:
fvtt package unpack "compendiumName" 
Then in C:\Users\<username>\AppData\Local\FoundryVTT\Data\systems\essence20\packs\<compendiumName>
Delete all of the files other than _source folder.