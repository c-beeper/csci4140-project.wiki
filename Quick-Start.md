This is the tutorial for users with basic knowledge of creating games using RPG Maker MV, including the basic usage of plugins.

For detailed description of parameters and commands, see Documentation (not finished).

For learning to use the plugin with examples, see Demo Template (not finished).

## Step 1: Prepare for Game Files

* Create a new game.
* Copy `js/plugins/SimulationGame.js` into `path/to/your/game/js/plugins` folder
* Copy the images in `img/characters` folder `into path/to/your/game/img/characters` folder (optional; you can prepare your own images of buidings and image of cursor)

## Step 2: Enable and Set the Plugin

* Enable the plugin "SimulationGame" in the plugin manager
* Set the parameters as you like.
* Remember the variable that associate with the tier (important!). You can rename it as "tier" so that you would not forget it.

## Step 3: Add the Buildings

* The list of buildings is in the parameters. It is initially empty, but you need to set it for the game to work.
* "File Name of the Building Image" is the file name of the image in `/img/characters` folder that contains this building, not including the extension `.png`. If you directly copy the files in this repository, it should be `!SimGame1`, same as the default value.
* For "Offset of the Building Image", you can refer to this picture below.

![img_4_offset](https://github.com/c-beeper/csci4140-project/assets/124332503/b93eccab-0379-4d63-a423-ed562861b944)

* "Can Be Infinitely Constructed" buildings can be constructed as long as they are unlocked and players have enough money. Otherwise, the player can own a limited amount of "copies" of this building, and this amount can be increased by putting it in the shop or manually adding it.
* "Can Be Walked On" buildings allow game characters to walk on them. This is usually set for the roads.
* If you do not want the building to appear in the shop, set "Minimal Tier to Appear in Shop" larger than the "Maximal Tier"

## Step 4: Draw the Map

* Mark out a construction area, and make sure that it is enterable by the character
* Set the position for special positions, such as the building shop

## Step 5: Set the Construction Area

* Create an event and set it as follows:

![img_2_settingevent](https://github.com/c-beeper/csci4140-project/assets/124332503/6ecf871b-ba33-45b3-bf1a-da0c2bc19942)

* Copy and paste it on all areas that you want to serve as tier-1 areas
* Do the same for higher-tier areas, just change the number after `setAsConstructArea`

## Step 6: Initialize the Game

* Add an initialization event in whatever format you prefer. In this event:
* Give the player some initial money
* Unlock initial buildings, if any, by using `SimulationGame unlockBuilding [buildingId]`. This `[buildingId]` is the number before the building in the parameter's building list, like shown below

![img_1_buildingId](https://github.com/c-beeper/csci4140-project/assets/124332503/f91779bc-4a30-4ce9-bca6-e1700eea33b6)

* Give the player initial finite buildings, if any, by using `SimulationGame addFiniteBuilding [buildingId] [amount]`
* Set other things that you deem as necessary for initialization
* It is recommended that you disable the "Show Player Followers" in the Database-System-Options

![img_3_followers](https://github.com/c-beeper/csci4140-project/assets/124332503/688afedf-c252-4ef5-bd4b-12a09e2a21e8)

## Step 7: Place Necessary Events

* You need to place the following events in any place that you like, but remember to make them accessible by the character:
* An entry point for the construction mode. Use the command `SimulationGame enterBuildingMode` to achieve this
* An event that allows players to check their profits and acquire them. Use the command `SimulationGame checkAndAcquireProfit`
* An event that opens the building shop. Use the command `SimulationGame triggerBuildingShop`
* An event that deals with upgrading tiers, if there are more than one tiers. You can do this by updating the variable associated with the tier directly


***


After the above steps, your game should be working. Playtest it to see the results!