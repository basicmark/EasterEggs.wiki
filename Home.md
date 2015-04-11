# EasterEggs
A plugin which turns enderdragon eggs into EasterEggs!

## Installation
Copy the .jar file into your plugins directory and start your server

## Commands
/eastereggs reload :- Reload the configuration file

/eastereggs give :- Give a stack of enderdragon eggs (aka easter eggs)

## Configuration
All the settings are controlled via the config.yml file. A default version will be created on first run which you can then edit as you require. There are two main sections to the configuration file:

### dropchance
This sets the chance of the egg dropping the loot when hit, the default is 5 which means there is a 1 in 5 chance of it dropping loot. If it doesn't drop the loot it teleports away as a normal enderdragon egg does.

### drops
This defines which items can be dropped and what their drop chance is. The tree structure is % chance followed by a list of items which have that drop chance. When there is a loot drop event the plugin creates a random number between 0 and 99, it then walks the list of drop rates until it find the one the number resides in, if it doesn't find one then it will drop nothing. Assuming a drop rate group was selected it then selects at random one of the items from within that group to drop.

Using the provided [default config](https://github.com/basicmark/EasterEggs/blob/master/src/main/resources/config.yml), if a random number of 55 was generated it would select an item from the 30 group as 55 is more then 50 but less then 80 (50 + 30).

You must ensure that all the drop rates added together do not exceed 100 as items beyond this will never be selected.


