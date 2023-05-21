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
### Beginning With 0 Score, 3 Lives and Explanation Text
![](https://github.com/es9dpw/Ethan-Smith-CO452-PR1-Crab-Game/blob/main/Wiki_Images/Score_%26_Text_Test_Before.png)
### After Eating a Worm and Gaining 100 Score
![](https://github.com/es9dpw/Ethan-Smith-CO452-PR1-Crab-Game/blob/main/Wiki_Images/Score_%26_Text_Test_After.png)
### Before Hitting a Lobster
![](https://github.com/es9dpw/Ethan-Smith-CO452-PR1-Crab-Game/blob/main/Wiki_Images/Lives_Test_Before.png)
### After Hitting a Lobster and Losing a life
![](https://github.com/es9dpw/Ethan-Smith-CO452-PR1-Crab-Game/blob/main/Wiki_Images/Lives_Test_After.png)
### After Losing All Lives and Losing the Game
![](https://github.com/es9dpw/Ethan-Smith-CO452-PR1-Crab-Game/blob/main/Wiki_Images/Lose_Screen.png)
### After Gaining 1000 Score and 2 Worms Spawn at a Time and a 2nd Lobster Spawns
![](https://github.com/es9dpw/Ethan-Smith-CO452-PR1-Crab-Game/blob/main/Wiki_Images/2_Worms_%26_Lobsters.png)
### After Gaining 2000 Score and a 3rd Lobster Spawns
![](https://github.com/es9dpw/Ethan-Smith-CO452-PR1-Crab-Game/blob/main/Wiki_Images/3_Lobsters.png)
### After Gaining 2600 Score and 3 Worms Spawn at a Time
![](https://github.com/es9dpw/Ethan-Smith-CO452-PR1-Crab-Game/blob/main/Wiki_Images/3_Worms.png)
### After Gaining 3000 Score and a 4th Lobster Spawns
![](https://github.com/es9dpw/Ethan-Smith-CO452-PR1-Crab-Game/blob/main/Wiki_Images/4_Lobsters.png)
### After Gaining 4000 Score and a 5th Lobster Spawns
![](https://github.com/es9dpw/Ethan-Smith-CO452-PR1-Crab-Game/blob/main/Wiki_Images/5_Lobsters.png)
### After Gaining 5000 Score and the Player Winning the Game
![](https://github.com/es9dpw/Ethan-Smith-CO452-PR1-Crab-Game/blob/main/Wiki_Images/Win_Screen.png)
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

