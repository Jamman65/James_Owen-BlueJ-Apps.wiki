## App06: Zuul Game Console Application


## Description (10 Marks)
This game is a text based game where the player can navigate through different areas and collect items which allow the player to access more areas since some areas are blocked off unless the player has the required items, the player can move in the direction of a compass to get to their desired area. The player can collect items such as treasure, keys which open doors and food. There are several different areas that the player can access and this will be a set structure where the player starts off except the exits will be changed. The player has a set amount of energy and when they run can gain more energy by finding water or food, energy will be used when the player moves. The player will die if they don't find any food or water in a certain amount of moves. The player can gain score from collecting treasure that they find throughout areas.

This game is based on the classic console based game Colossal Cave Adventure by Will Crowther (1975) see


## User Requirements
You have been tasked with creating a new small version of Zuul to use as proof of concept.
For this purpose you game should contain a minimum of 8 rooms for individual programmers, 12 rooms for a team of two and 16 rooms for a team of 3.
The game prototype must include the following new features:-

1. Add a Player object with energy and a score.
2. A set of Items that the player can pick up and use (minimum of 3 individually, 5 teams of 2, 7 teams of 3)
3. A Map object that contains a set of interconnected rooms
4. An increased set of recognised command words (minimum of 4 individually, 6 teams of 2, 8 teams of 3)
5. A clear single objective.



## Game Requirements
The game will consist of 8 rooms that the player can visit by navigating through the game and they will be able to collect items from these areas which reward the player with score and energy to allow the player to keep on moving around. Energy will be used when the player moves in a direction. The player will die if they haven't found food or water to replenish their energy after a certain amount of moves. The player can find keys which can open various doors in some areas to access new areas. The player will be able to take certain items from areas and place them in their inventory to use later on
## Item List
* Bottle
* water
* food
* treasure
* key

## Software Design
## UML Use Case Diagram (20 Marks for 10 use cases)
The student should add a use case diagram summarising the functionality of the game Use Case Diagram

## UML Class Diagram (20 marks for 10 classes)
![](https://cdn.discordapp.com/attachments/670992156063825930/800804724047085629/unknown.png)

## Black Box Testing (40 marks for 20 Black Box Tests)
Each member of the team must product at least 10 Black Box tests and a minimum of 20 in total

|         	|                     	|                                                             	|                                   	|                                    	|          	|
|---------	|---------------------	|-------------------------------------------------------------	|-----------------------------------	|------------------------------------	|----------	|
| Test No 	|    Proposed Test    	|                         Data Entered                        	|          Expected Result          	|            Actual Result           	| Comments 	|
| 01      	| South from Valley   	| "Go South" from valley                                      	| Enter Slit                        	| Enter Slit                         	|          	|
| 02      	| West from Valley    	| "Go West" from valley                                       	| No exit message                   	| No exit                            	|          	|
| 03      	| Wrong Direction     	| "Go Home" from valley                                       	| Go where? message                 	| Go where?                          	|          	|
| 04      	| East from Valley    	| "Go East" from valley                                       	|  Enter Thick forest               	|  Enter Thick forest                	|          	|
| 05      	| North from Valley   	| "Go North from valley                                       	| arrive at Brick building          	| arrive at brick building           	|          	|
| 06      	| Take item           	| "take bottle"                                               	| bottle is placed in inventory     	| bottle is placed in inventory      	|          	|
| 07      	| Take treasure       	| "take treasure"                                             	| player is awarded with score      	| player is awarded with score       	|          	|
| 08      	| Collect food        	| "take food"                                                 	| Food is placed in inventory       	| food is placed in inventory        	|          	|
| 09      	| Collect water       	| "take water"                                                	| Water is placed in inventory      	| water is placed in inventory       	|          	|
| 10      	| Use key             	| "unlock"                                                    	| Door is opened with key           	| Door is opened with key            	|          	|
| 11      	| player death        	| player has not found food or water and used too much energy 	| Player dies                       	| Player dies                        	|          	|
| 12      	| quit game           	| "quit"                                                      	| The game is stopped               	| The game is stopped                	|          	|
| 13      	| check inventory     	| "inventory"                                                 	| inventory is opened               	| inventory is opened                	|          	|
| 14      	| look in a direction 	| "look"                                                      	| shows what is around the player   	| shows what around is the player    	|          	|
| 15      	| fill bottle         	| "fill bottle"                                               	| bottle is filled with water       	| bottle is filled with water        	|          	|
| 16      	| drink water         	| "drink water"                                               	| water is used and restores energy 	| water is used and restores energy  	|          	|
| 17      	| help command        	| "help"                                                      	| Shows the commands for the player 	| shows the commands for the player  	|          	|
| 18      	| eat food            	| "eat food"                                                  	| Restores energy                   	| restores energy                    	|          	|

## Game Walkthroughs (Testing 40% of total)
To test the game each member of the team must produce one example walkthrough of playing the game such as the one shown below. These walkthroughs should include

1.Going into each of the rooms
2. Winning the game
3. Losing the game
4. Picking up each item
5. Using each item
6. Using each command word
7. Updating the player status and score
## Example Game

## Programming Issues (20 marks for 10 issues)
Each member of the team must have posted at least 3 issues and a total of 10 issues

## Application Evaluation (10 Marks for 5 improvements)
An evaluation with list of at least 5 ways the game can be improved or extended.

