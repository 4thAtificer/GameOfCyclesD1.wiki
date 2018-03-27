Game of Cycles
Software Requirements Specification
For Game of Cycles Playable Demo 
 
 
Version <1.0>
 
 



Revision History
Date
Version
Description
Author
3/8/2018
<1.0>
Add Level 0
Christian Sitzman
3/9/2018
<1.1>
Imported open source textures by Buch and began editing TileSets by Buch.
Christian Sitzman
3/9/2018
<1.1.1>
Added Custom_Textures Folder and added Textures2 Folder.
Evan Runkle
3/25/2018
<1.2>
Initial commit 
Christian Sitzman
3/26/2018
<1.3>
Created MainMenu Blueprint and added 2DMainMenuGameMode
Christian Sitzman
3/26/2018
<1.3.1>
Created Default level, player character, and animations added.
Christian Sitzman
3/26/2018
<1.3.2>
Fixed Camera, created Tile set with collision input. Lighting also works.
Christian Sitzman
3/26/2018
<1.3.3>
Deliverable playable, Title Screen HUD Created, Tiles and Sprites created, ready for creating custom levels.
Christian Sitzman



Table of Contents
1.          Introduction         
1.1      Purpose     
1.2      Scope     
1.3      Definitions, Acronyms and Abbreviations     
1.4      References     
1.5      Overview     
2.          Overall Description    
2.1      Use-Case Model Survey     
2.2      Assumptions and Dependencies     
3.          Specific Requirements
3.1      Use-Case Reports     
3.2      Supplementary Requirements     
4.          Supporting Information    

Software Requirements Specification
1.                  Introduction
The purpose of the software is to be able to traverse a wide array of puzzles created by project members. The scope of the software includes many features that can applied to the game in order to make the puzzles more interactive and fun. There are no references to other documents.
1.1               Purpose
	The purpose of the software is to create levels with the use different tiles with different functions in order to create different kinds of puzzles for the playable character to traverse and complete. Design constraints are limited to the Unreal Engine 4.
1.2               Scope
The scope of the software is to create and apply a list of different tiles with unique capabilities in order to allow for the player to complete various puzzles. The software also includes a main menu to allow for the player to start a game.
1.3               Definitions, Acronyms and Abbreviations
N/A
1.4               References
N/A
1.5               Overview
	An overview of the Software Requirements Specification is a list of Versions listed in order of when each version was pushed into the repository with a description to go with each commit to the repository. The document then follows with the Software Requirements Specification details.
2.                  Overall Description
The general factors that affect the product includes the individual capabilities each member can achieve with Unreal Engine 4. Another general factor that affects the product is the amount of time taken to achieve each requirement and function for the piece of software. 
2.1               Use-Case Model Survey
N/A
2.2               Assumptions and Dependencies
Assumptions and Dependencies for the software are that the player will be able to interact with the tile map created by the group using the tile sets that have collision with the player character and have unique capabilities depending on what the tile or function requires. The player should also be able to start a game via the main menu, furthermore it is assumed there is a main menu for the user to interact with.
3.                  Specific Requirements
Specific Requirements for the software include a character that is able to move around a tile map and interact with ladders, possibly vines for swinging from platform to platform using the Unreal Engine’s built-in capabilities to implement. There must be objectives to each puzzle for the player to achieve whether it be obtaining a specific object (perhaps a key) to open a door to the next level. The player must be punished for failing to complete a puzzle and will restart the level. 
3.1               Use-Case Reports
N/A
3.2               Supplementary Requirements
N/A
4.                  Supporting Information
https://trello.com/b/NB1wZ49B/game-of-cycles Trello Board for the Project
Original User Stories
40 Access/Download and play the game on gameofcycles.com
20 Access a main menu
10 Start a new game
30 Save game and load saved game
30 Change game settings
10 Access a game world with graphics, sprites, and interactive environment.
10 Move player character and interact with level environment.
20 Access player character’s inventory.
20 Talk to non-player characters using dialogue options and have npc respond to selected dialogue option.
10 Progress in game by completing intuitive challenges.
30 Implement win condition
20 Allow for player death
30 Implement punishment system for failing challenges/ player death
