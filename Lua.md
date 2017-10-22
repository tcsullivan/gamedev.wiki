# lua
A game engine where all entity code and AI is hidden inside the program would suck, right? Right! So, the Lua interpreter was built into the engine to allow custom scripting of certain aspects of the game. This includes weapons and entities so far.  
No information regarding <i>how</i> to write Lua will be given here, plenty of tutorials exist online for that. Here, necessary functions, global variables, and functionality will be explained for each scriptable thing:
  
### notes
The function names shown in the example must be used. The only sign of scripting errors can be seen through in-game performance. As this is Lua embedded in XML, some characters can't be directly used (< and >); so, alternatives are used and translated by the engine: <'s must be written as ```&lt;``` and >'s must be written as ```&gt;```.  
  
---
## world generation
Worlds' terrains must be scripted. This is done with two functions, one for ground height and another for grass height. An ```x``` variables must be kept track by the script. An example:  
```
x = 0
ground = function()
    if (x == 300) then
        height = -1
    else
        height = 60 + math.random(-1, 1)
    end

    x = x + 1
end
  
grass = function()
    height = math.random(3, 5)
end
```
The ground function gets called on loop until ```height``` is set to -1. ```grass``` is called for grass blade heights. Don't forget to return a height of -1, or to increment x (infinite widths are not supported).  

## weapons
Two components of weapons can be scriptable as of the creation of this page: Weapon effect (damage), and weapon range. Changes and additions will be made in the short-term.  
  
Required functions:
```
effect = function()       -- creates effects for when the weapon hits something
    flash(255, 0, 100)    -- flashes the hit entity this RGB color
    damage(8)             -- does this much damage to the entity
end
  
i = 1
hit = function()      -- defines the range of the attack
    if (i < 30) then
        xrange = i    -- sets the x range of the attack. This function is called repeatedly, so
        i = i + 1     -- (for example) a sword swing can slowly extend outwards.
    else
        xrange = 0    -- if xrange is zero on return, the attack is assumed to be complete (ending the
    end               -- repeat calls).
end
```
All available global functions and variables were used in the example above.
  
  
## wandering
Entities can have custom scripted idle movements, with many internal variables available for use. A simple example:
```
update = function()
    velx = 0.01
end
```
The update function should be called at a game-tick interval. Libraries such as the math library are also available. So, timed and random movements may be scripted.  
Unused variables:
* ```vely```: Gets/sets the entity's y velocity
* ```selfx```: Gets/sets the entity's x position
* ```selfy```: Gets/sets the entity's y position
* ```playerx```: Gets the player's x position
* ```playery```: Gets the player's y position
* ```aggro```: If non-zero on return, and the entity has the Aggro component, the aggro code is switched to  
  
## aggro!
The aggro script is functionally the same as the wander code, except with the addition of a new function:
```
hostile = function()            -- This code belongs in the Wander component, unintuitively
    attack(selfx + 10, selfy)
end
```
The attack function triggers an attack on the player to occur at the given coordinate. There are currently limitations: the attack's flash is red, does 1 damage, has a range of 5, and has no animation. These will eventually be allowed to be scripted.  
  
To end attacking, or switch back to normal wandering, set ```aggro``` back to zero somewhere in your ```hostile``` function.