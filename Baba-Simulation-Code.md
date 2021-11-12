# JS Simulator

##### The Baba is You simulator code is defined in [simulation.js](https://github.com/MasterMilkX/KekeCompetition/blob/main/Keke_JS/js/simulation.js). This is the same simulation code that runs the game for the Baba is Y'all website.
---
### Function definitions
The following helper functions can be accessed by the agents via this NodeJS module.

#### State-based functions

| Name | Inputs | Outputs | Description |
| ------ | ------ | ------ | ------ |
| setupLevel   | ascii_map *(str)* | - | Sets up the initial global game state based on the ascii map of the level passed |
| getGamestate | - | state (object)| Returns the global game state |
| clearLevel   | state *(object)* | - | Resets the global game state to the passed input state |
| nextMove     | action *(str)*<br>state *(object)* | state *(object)*<br>win (bool) | Returns the resulting game state and win condition after an action has been taken on the input game state |
