**How to get the RA2 mod in OpenRA (bleed), under Windows**
 
1. Download OpenRA Bleed from the ZIP here : https://github.com/OpenRA/OpenRA
Extract it into a folder of your choice (for example, in a folder named "Bleed" on the Desktop)
 
2. Download the RA2 mod from the ZIP here : https://github.com/OpenRA/ra2
Extract it into a folder of your choice (for example, in a folder named "ra2" on the Desktop)
 
3. Cut this "ra2" folder and paste it into "C:\Users\your_username\Documents\OpenRA\mods\"
 
4. In the Explorer, go to your "C:\Users\your_username\Documents\OpenRA\mods\ra2\" folder and double-click on the make.cmd file.
This will open a black command line prompt.
 
5. Type "dependencies"
Then, when asked for the OpenRA installation folder, type "C:\Users\your_username\Desktop\Bleed\"
 
6. In Explorer, go to "C:\Users\your_username\Documents\OpenRA\mods\ra2\OpenRA.Mods.RA2\dependencies\" and copy all the files.
Go to the root of the OpenRA Bleed folder and paste the files, overwrite if asked.
 
7. Go back to the "C:\Users\your_username\Documents\OpenRA\mods\ra2\ folder and relaunch make.cmd.
Type "all"
 
8. Now you can go to the OpenRA Bleed folder and launch the game with OpenRA.exe.