Bin
* The bin file contains the debug folder. The debug folder contains a large list of .dll (dynamic link library) files, as well as an application exe and a pbd backup file.

* The debug folder also contains a resource folder which contains animations, bundles, fonts, images, panels, sounds, a text file for high scores, an .ICNS file (icon file for MAC), and the swingame icon file.
* Animations contains two text documents for splash and startup of the application.
* Bundles contains the two text files FileDialog and Splash.

* Fonts contains four truetype font style files: arial, cour, ffaccess and maven_pro_regular.
* Images contains various .jpg resources that are the visual resources for the game.
* Panels contains only a FileDialog text file.
* Sounds contains various .mp3 files that are the audio resources for the game.
* Resources
* The Resources folder which contains animations, bundles, fonts, images, panels, sounds, a text file for high scores, an .ICNS file (icon file for MAC), and the swingame icon file.
* Animations contains two text documents for splash and startup of the application.
* Bundles contains the two text files FileDialog and Splash.
* Fonts contains four truetype font style files: arial, cour, ffaccess and maven_pro_regular.
* Images contains various .jpg resources that are the visual resources for the game.
* Panels contains only a FileDialog text file.
* Sounds contains various .mp3 files that are the audio resources for the game.
* It is exactly the same as the resource folder in bin.
* Tmp 
* Empty folder for temporary files.
* Clean.sh
* The clean.sh file has code in it that clears the tmp (temporary files folder) when run.
* Readme
* The readme file contains information about the game that is contained in all of these files. Describing that it is a classic implementation of the game Battleships, the requirements to run the game, and the steps on how to get started.



Lib
* The Lib folder contains the various libraries that the code is utilising, these libraries include, “godly”, “mac”, “sdl13” folders 
* These folders contain one text file each as well as a “win” folder which contains many different dll files.
* The lib folder also contains a cygpath file which is used to convert Windows native filenames to Cygwin POSIX-style pathnames and back. Aswell as a “SwinGame.dll” and “SwinGame.dll.mdb 
* SwinGame.dll.mbd contains the swingame library.

Src 
* The src folder contains the different sources that the code needs, this includes the files for models and controllers used in the game.

Build.sh
* The Build.sh file contains code the compiles all the files needed to run the battleship program, the program compiles the files differently depending on the user’s operating system.

Run.sh
* Run.sh detects the operating system of the user’s computer and determines the game’s name.

Obsolete or duplicated files, not in use:
* There's a duplicate of the 'Resources' folder in bin and the main file.
* Therefore animations, bundles, fonts, images, panels, sounds, highscore.txt, SwinGame.icns and SwinGame icon are all duplicated.




