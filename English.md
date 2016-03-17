#Welcome To Using Guide of LMBS for MV!
## Table of Contents
- [Installation](#installation)
- [Resource Placement](#resource-placement)
- [Actor Settings](#actor-settings)
- Skill Motion
- Skill Settings

## Installation
  Download [LinearMotionBattleSystem_Core.js](../blob/master/LinearMotionBattleSystem_Core.js) and put it into `/js/plugins/` folder under your project. Then enable it in Plugin Manager.
  There have several plugin parameters your can change in Plugin Manager to customize the behavior of your game.

## Resource Placement
  Image files for Battler is placed in new folders under `img/sv_actors` for Actors and `img/sv_enemies` for Enemies.
  Folder should named as the battler name chosen in Data Base. Actual Images shown in game are placed inside this folder separated for each motions, named 'pose'. The filename should in format of `Name[parameters]`, where name is the name of the 'pose' image is representing, and 'parameters' describes some traits of the 'pose'.
  Parameters can have following types. Note that the order is not defined, and not all parameters is required. When No parameter is presented, the brackets (`[]`) should still presence.
- L, when this letter presence in parameter, system will loop the 'pose' when Creator is not handling it through skill motion.
- H[n], where [n] should replace by a value. This represent the actual height of the 'pose'. This height will be used as the 'hit box' of the character if provided. Note that when plugin parameter `Fix Character Size` is set to true, this parameter will have no effect except the 'pose' is named as 'Stand'.
- W[n], where [n] should replace by a value. This represent the actual width of the 'pose'. This width will be used as the 'hit box' of the character if provided. Note that when plugin parameter `Fix Character Size` is set to true, this parameter will have no effect except the 'pose' is named as 'Stand'.

When the project is deployed with option 'exclude unused files', these image folders will not included in the deployed project. Please copy the folders to deployed projects manually after the deployment is finished.

## Actor Settings
  You can Add following liens in Actor's Note to set some properties of Actor in battle.
- `<Move Speed=[n]>`, replace [n] with any value. Set the speed of movement for the battler. This note tag can be applied on both Actor and Enemy.
- `<<Battler Name=[s]>`, replace [s] with any string. Set the folder name for battler that contains the Image files for it. This note tag can be applied on both Actor and Enemy.
- `<Attack Skill Set [n1]=[n2]>`, replace [n1] with one of number from `0`,`2`,`4`,`6`,`8`. representing the direction, and [n2] with a value of skill ID. Set the Normal Attack performed with each direction key holding. This note tag can only be applied to Actor.
- `<Target Type=[type]>`, replace [type] with one of following strings: `Nearest`,`Farest`,`HighestHP`,`LowestHP`. Set the targeting type for the battler. This note tag can apply to both Actor and enemy. This feature is near-broken currently.
- `