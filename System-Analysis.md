<p align="center">
<img width="425" height="440" src="Images/UseCases.png" alt="Use case diagram">
</p>

## <p align="center"> Use Case 1: Discard tile </p>

|     | Current Player                             |     | Response by the system                                                                                                                                             |
|-----|--------------------------------------------|-----|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1.  | Attempts to discard tiles                  |     |                                                                                                                                                                    |
|     |                                            | 2.  | Checks that tiles are unplayable, if so, the tiles are placed face up on the side for all players to see                                                           |
| 3.  | Draws an equal number of replacement tiles |     |                                                                                                                                                                    |
|     |                                            | 4.  | Gives the correct amount of tiles from the tile pile, and clears the discarded tiles from view. The option to trade tiles is faded out as they can no longer trade |


## <p align="center"> Use Case 2: Set Stock Visibility </p>

|     | Player 1                          |     | Player 2                          |     | Player 3                          |     | Player 4                          |     | Responses from the system                                                                                                                                      |
|-----|-----------------------------------|-----|-----------------------------------|-----|-----------------------------------|-----|-----------------------------------|-----|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
|     |                                   |     |                                   |     |                                   |     |                                   | 1.  | Popup asking if the players would like to set stock visibility                                                                                                 |
| 2.  | Selects yes or no from the prompt |     |                                   |     |                                   |     |                                   |     |                                                                                                                                                                |
|     |                                   |     |                                   |     |                                   |     |                                   | 3.  | Increases yes or no count depending on the answer                                                                                                              |
|     |                                   | 4.  | Selects yes or no from the prompt |     |                                   |     |                                   |     |                                                                                                                                                                |
|     |                                   |     |                                   |     |                                   |     |                                   | 5.  | Increases yes or no count depending on the answer                                                                                                              |
|     |                                   |     |                                   | 6.  | Selects yes or no from the prompt |     |                                   |     |                                                                                                                                                                |
|     |                                   |     |                                   |     |                                   |     |                                   | 7.  | Increases yes or no count depending on the answer                                                                                                              |
|     |                                   |     |                                   |     |                                   | 8.  | Selects yes or no from the prompt |     |                                                                                                                                                                |
|     |                                   |     |                                   |     |                                   |     |                                   | 9.  | Increases yes or no count depending on the answer. The highest count determines stock visibility. The system then sets the stock visibility of the stock cards |



## <p align="center"> Use Case 3: Hold Stock </p>

|     | Action performed by the actor                   |     | Responses from the system                  |
|-----|-------------------------------------------------|-----|--------------------------------------------|
| 1   | During merger, player presses hold stock button |     |                                            |
|     |                                                 | 2   | System removes merger stock option buttons |





## <p align="center"> Use Case 4: End Game </p>


|     | Action by current player     |     | Responses from the system                                                                       |
|-----|------------------------------|-----|-------------------------------------------------------------------------------------------------|
| 1   | Clicks the "End Game" button |     |                                                                                                 |
|     |                              | 2   | Checks if game meets game end conditions. If true, sends end game message with player rankings. |

## <p align="center"> Use Case 5: Decide merger outcome </p>

|     | Action by player 1                                                        |     | Action by player 2                                   |     | Action by player 3                                   |     | Action by player 4                                   |     | Responses from the system                                                                                |
|-----|---------------------------------------------------------------------------|-----|------------------------------------------------------|-----|------------------------------------------------------|-----|------------------------------------------------------|-----|----------------------------------------------------------------------------------------------------------|
| 1   | Places tile that starts merger between two or more same size corporations |     |                                                      |     |                                                      |     |                                                      |     |                                                                                                          |
|     |                                                                           |     |                                                      |     |                                                      |     |                                                      | 2   | Shows list of corporations to be merged that are the same size and asks which will survive.              |
| 3   | Selects surviving corporation                                             |     |                                                      |     |                                                      |     |                                                      |     |                                                                                                          |
|     |                                                                           |     |                                                      |     |                                                      |     |                                                      | 4   | Merges corporations into the corporation of the users choice. Gives player one the merger stock options. |
| 5   | Chooses between holding, selling, or trading stocks.                      |     |                                                      |     |                                                      |     |                                                      |     |                                                                                                          |
|     |                                                                           |     |                                                      |     |                                                      |     |                                                      | 6   | Sends player 1 to use case of their choosing. Gives player 2 the merger stock options.                   |
|     |                                                                           | 7   | Chooses between holding, selling, or trading stocks. |     |                                                      |     |                                                      |     |                                                                                                          |
|     |                                                                           |     |                                                      |     |                                                      |     |                                                      | 8   | Sends player 2 to use case of their choosing. Gives player 3 the merger stock options.                   |
|     |                                                                           |     |                                                      | 9   | Chooses between holding, selling, or trading stocks. |     |                                                      |     |                                                                                                          |
|     |                                                                           |     |                                                      |     |                                                      |     |                                                      | 10  | Sends player 3 to use case of their choosing. Gives player 4 the merger stock options.                   |
|     |                                                                           |     |                                                      |     |                                                      | 11  | Chooses between holding, selling, or trading stocks. |     |                                                                                                          |
|     |                                                                           |     |                                                      |     |                                                      |     |                                                      | 12  | Sends player 3 to use case of their choosing.                                                            |


## <p align="center"> Use Case 6: Load Game </p>

|     | Action performed by soon to be player |     | Responses from the system                      |
|-----|---------------------------------------|-----|------------------------------------------------|
| 1   | User clicks load game                 |     |                                                |
|     |                                       | 2   | Returns list of saved games                    |
| 3   | Selects saved game                    |     |                                                |
|     |                                       | 4   | Loads users selected game and resumes the game |



## <p align="center"> Use Case 7: Save game </p>

|     | Action by current player |     | Responses from the system                                                             |
|-----|--------------------------|-----|---------------------------------------------------------------------------------------|
| 1   | Selects save game        |     |                                                                                       |
|     |                          | 2   | Asks for save name                                                                    |
| 3   | Enters save name         |     |                                                                                       |
|     |                          | 4   | Saves the game in the save folder under the name the user entered. Exits current game |



## <p align="center"> Use Case 8: Sell Stock </p>
| Current Player                 | Responses from the system                                                     |
|--------------------------------|-------------------------------------------------------------------------------|
| 1. Requests to sell stock      |                                                                               |
|                                | 2. Asks for the shares being sold                                             |
| 3. Gives the system the shares |                                                                               |
|                                | 4. Gives the player the correct amount of money based on the amount of shares |


## <p align="center"> Use Case 9: Buy Stock </p>
| Current Player                    | Responses from the system                                                                                                  |
|-----------------------------------|----------------------------------------------------------------------------------------------------------------------------|
| 1. Requests to buy stock          |                                                                                                                            |
|                                   | 2. Checks if that stock is available. If yes, go to 3. If no, display an error message                                     |
| 3. Inputs amount of shares wanted |                                                                                                                            |
|                                   | 4. Checks if amount is allowed (between 1 and 3 shares). If yes, go to 5. If no, display an error message                  |
| 5. Gives the money to the system  |                                                                                                                            |
|                                   | 6. Checks that the correct amount of money was given. If yes, gives the user their shares. If no, display an error message |



## <p align="center"> Use Case 10: Trade Stock </p>
| Current Player                    | Responses from the system                                                                                                         |
|-----------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| 1. Requests to trade stock        |                                                                                                                                   |
|                                   | 2. Asks for shares to be traded in                                                                                                |
| 3. Gives the shares to the system |                                                                                                                                   |
|                                   | 4. Asks for shares to be traded to                                                                                                |
| 5. Inputs shares to be traded to  |                                                                                                                                   |
|                                   | 6. Checks if shares are available. If yes, gives the user the correct amount of shares (2:1). Otherwise, display an error message |


## <p align="center"> Use Case 11: Place Tile </p>

|     | Actions by player 1                                                                                                                                     |     | Actions by player 2                    |     | Actions by player 3                    |     | Actions by player 4                    |     | Response from the system                                                                                                                                            |
|-----|---------------------------------------------------------------------------------------------------------------------------------------------------------|-----|----------------------------------------|-----|----------------------------------------|-----|----------------------------------------|-----|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1.  | Places tile                                                                                                                                             |     |                                        |     |                                        |     |                                        |     |                                                                                                                                                                     |
|     |                                                                                                                                                         |     |                                        |     |                                        |     |                                        | 2.  | Checks if the tile can be played, if it can it is placed on the gameboard. If the tile makes a new company go to step 3, if the tile merges a company go to step 5. |
| 3.  | Chooses what corporation to create                                                                                                                      |     |                                        |     |                                        |     |                                        |     |                                                                                                                                                                     |
|     |                                                                                                                                                         |     |                                        |     |                                        |     |                                        | 4.  | Player 1 is given a founder's bonus and the use case ends.                                                                                                          |
| 5.  | If the corporations being merged are the same sizes, then the system moves to that use case. Player 1 then chooses to hold, sell, or trade their stocks |     |                                        |     |                                        |     |                                        |     |                                                                                                                                                                     |
|     |                                                                                                                                                         |     |                                        |     |                                        |     |                                        | 6.  | Sends player 1 to their chosen use case.                                                                                                                            |
|     |                                                                                                                                                         | 7.  | Chooses to hold, sell, or trade stocks |     |                                        |     |                                        |     |                                                                                                                                                                     |
|     |                                                                                                                                                         |     |                                        |     |                                        |     |                                        | 8.  | Sends player 2 to their chosen use case.                                                                                                                            |
|     |                                                                                                                                                         |     |                                        | 9.  | Chooses to hold, sell, or trade stocks |     |                                        |     |                                                                                                                                                                     |
|     |                                                                                                                                                         |     |                                        |     |                                        |     |                                        | 10. | Sends player 3 to their chosen use case.                                                                                                                            |
|     |                                                                                                                                                         |     |                                        |     |                                        | 11. | Chooses to hold, sell, or trade stocks |     |                                                                                                                                                                     |
|     |                                                                                                                                                         |     |                                        |     |                                        |     |                                        | 11. | Sends player 4 to their chosen use case.                                                                                                                            |

## <p align="center"> Use Case 12: Draw Tile </p>


|     | Actions by the player                                                           |     | Response from the system                                                   |
|-----|---------------------------------------------------------------------------------|-----|----------------------------------------------------------------------------|
| 1.  | If the player has less than 6 tiles, the player draws a tile from the tile pile |     |                                                                            |
|     |                                                                                 | 2.  | If the pile is not empty, the system gives the player a tile from the pile |
| 3.  | The player takes the tile                                                       |     |                                                                            |

## <p align="center"> Use Case 13: Start Game </p>


|     | Actions by first player            |     | Response from the system                                                   |
|-----|------------------------------------|-----|----------------------------------------------------------------------------|
| 1.  | Chooses to start a game of Acquire |     |                                                                            |
|     |                                    | 2.  | Initializes the game by giving all players starting money and 6 tiles each |
| 3.  | Starts their turn                  |     |                                                                            |

## <p align="center"> Use Case 14: Found Corporation </p>


|     | Actions by current player   |     | Response from the system                                        |
|-----|-----------------------------|-----|-----------------------------------------------------------------|
| 1.  | Creates a corporation       |     |                                                                 |
|     |                             | 2.  | Prompts the current player for what corporation to create       |
| 3.  | Gives corporation to create |     |                                                                 |
|     |                             | 4.  | Creates corporation and gives founder's bonus to current player |
| 5.  | Receives founder's bonus    |     |                                                                 |
