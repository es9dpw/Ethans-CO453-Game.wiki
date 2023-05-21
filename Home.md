# Power Grid
This is a game where you control the character to collect the items to powerup and kill the enemies
## Main Features
* Player control over the character
* Randomly spawning items for the player to collect
* Enemies that hurt the player if they collide
* A powerup mode where the play kills the enemies
* Increasing difficulty as the player clears each wave
## Design
* I created 9 classes for this game: MyWorld, Player, InnerEnemy, OuterEnemy, Item, Wall, Square, StarterSquare and ClosedStarterSquare.
* The player controls the character, the items are randomly spawned in the world to be gathered by the character and the Wall, Square, StarterSquare and ClosedStarterSquare act as the boundaries/walls.
* The two enemy classes are used in different ways, the OuterEnemy moves around the edge of the world whereas the innerEnemy moves around the inside of the world
## Testing
### Game Start
![](https://github.com/es9dpw/Ethans-CO453-Game/blob/main/Testing%20Screenshots/Game_Start.png)
### After Leaving Starting Area
![](https://github.com/es9dpw/Ethans-CO453-Game/blob/main/Testing%20Screenshots/Start_Exit.png)
### After Taking Damage
![](https://github.com/es9dpw/Ethans-CO453-Game/blob/main/Testing%20Screenshots/Damage_Taken.png)
### Losing the Game
![](https://github.com/es9dpw/Ethans-CO453-Game/blob/main/Testing%20Screenshots/Lose.png)
### After Collecting an Item
![](https://github.com/es9dpw/Ethans-CO453-Game/blob/main/Testing%20Screenshots/After_Item.png)
### After Collecting 3 Items and Powering Up
![](https://github.com/es9dpw/Ethans-CO453-Game/blob/main/Testing%20Screenshots/After_Item3.png)
### After Killing an Enemy
![](https://github.com/es9dpw/Ethans-CO453-Game/blob/main/Testing%20Screenshots/After_Kill.png)
### After Power Up Time Runs Out
![](https://github.com/es9dpw/Ethans-CO453-Game/blob/main/Testing%20Screenshots/After_Time.png)
### After Killing All Enemies and Moving To Next Wave
![](https://github.com/es9dpw/Ethans-CO453-Game/blob/main/Testing%20Screenshots/Next_Wave.png)
### After Killing All Enemies in the 5th Wave and Winning the Game
![](https://github.com/es9dpw/Ethans-CO453-Game/blob/main/Testing%20Screenshots/Won.png)
### Black Box Tests on Movement Keys
| Test | Data | Expected Result | Actual Result | Comment |
| ----------- | ----------- | ----------- | ----------- | ----------- |
| Key Press | 'UP' | Moves character up | Moves character up | ok |
| Key Press | 'DOWN' | Moves character down | Moves character down | ok |
| Key Press | 'LEFT' | Moves character left | Moves character left | ok |
| Key Press | 'RIGHT' | Moves character right | Moves character right | ok |
| Key Press | 'H' | Nothing | Nothing | ok |
| Key Press | 'N' | Nothing | Nothing | ok |
| Key Press | 'O' | Nothing | Nothing | ok |
## Evaluation
* There are still some improvements that I believe would make the game better:
1. The game could have another type of enemy that takes a more random path.
2. The game could have another type of enemy that follows that player normally, but runs away when the player is powered up.
3. The game could have more items such as shields to help get the main item.

