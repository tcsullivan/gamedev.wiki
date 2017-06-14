# world xml
In-game 'worlds' are defined in XML files in the XML folder that you give the path for in config/settings.xml. These files contain the world definition, as well as things like dialogs for NPCs and entity declarations.
  
---
### world tags
    <World></World>
Defines the world that the game will load. Tags inside this define the world's charactaristics, and are required for the game to run.

    <IndoorWorld></IndoorWorld>
Defines and indoor world. In an indoor world, a <house> tag should be defined (see below).
  
---
The following tags go inside the above ones:
  
  
  
    <style background="0" bgm="assets/music/..." folder="assets/style/..." />
Defines the theme/music for the world.
**background:** Not sure to be honest, may not really be necessary anymore.
**bgm:** The path to the BGM for the world.
**folder:** The folder containing sprites for the world's environment.

    <generation width="..." />
Generates the world's terrain. Necessary for the world to function.
**width:** The width of the world, in HLINEs.

    <weather>...</weather>
Defines the current weather in the world. Options available are:
 - Sunny
 - Rainy
 - Snowy

    <link left="..." right="..." />
Links other worlds to this world, so the player can (for example) walk off the left edge of this world to enter another.
**left:** The XML file for the world to link to the left of this one.
**right:** The XML file for the world to link to the right of this one.

    <spawnx>...</spawnx>
Contains the X value that the player should be placed at inside the world on load (saves may override this...)

    <time>...</time>
Defines the time that should be set when loading the world. The game's clock goes over a 20000 tick day cycle: 0 is midnight, 10000 is noon.
  
---
### dialog tags
Entities can be given dialog. For each entity that has dialog, a Dialog block should be defined.