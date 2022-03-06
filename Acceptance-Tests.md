# Acceptance Tests

## Use Case 1: Discard Tile

### Test 1
- GIVEN: Player has tile(s) that cannot be placed

| Field | Value |
|:------|:------|
| Tile  | A1    |
| Tile  | A2    |

- WHEN: The player presses discard unplayable tiles
- THEN: The system removes the tiles from the players hand (and current game)
- AND: The player picks tiles from the tile pile to replace the discarded tiles


## Use Case 2: Set Stock Visibility

### Test 1
- GIVEN: A new game
- WHEN: System gives set stock visibility popup

| Field    | Value |
|----------|-------|
| Player 1 | Yes   |
| Player 2 | Yes   |
| Player 3 | Yes   |
| Player 4 | Yes   |

- AND: The players enter their choices
- AND: The system determines that majority/all chose yes
- THEN: Sets the stock's visibility to visible

### Test 2
- GIVEN: A new game
- WHEN: System gives set stock visibility popup


| Field    | Value |
|----------|-------|
| Player 1 | Yes   |
| Player 2 | Yes   |
| Player 3 | Yes   |
| Player 4 | No    |

- AND: The players enter their choices
- AND: The system determines that majority chose yes
- THEN: Sets the stock's visibility to visible

### Test 3
- GIVEN: A new game
- WHEN: System gives set stock visibility popup

| Field    | Value |
|----------|-------|
| Player 1 | Yes   |
| Player 2 | No    |
| Player 3 | No    |
| Player 4 | No    |

- AND: The players enter their choices
- AND: The system determines that majority chose no
- THEN: Sets the stock's visibility to not visible


### Test 4
- GIVEN: A new game
- WHEN: System gives set stock visibility popup

| Field    | Value |
|----------|-------|
| Player 1 | Yes   |
| Player 2 | Yes   |
| Player 3 | No    |
| Player 4 | No    |

- AND: The players enter their choices
- AND: The system determines that there is a tie
- THEN: Sets the stock's visibility to visible

## Use Case 3: Hold Stock

- GIVEN: It is a players turn in the merger
- WHEN: The player presses the hold stock button
- THEN: The system dismisses the merger popup for that player


## Use Case 4: End Game

- GIVEN: Either all corporations are safe or one corporation has 41 or more tiles
- WHEN: Current player presses game end button
- THEN: System displays end game message with player rankings.

## Use Case 5: Decide merger outcome


- GIVEN: Current player has a tile that can be placed in a spot that will begin a merger
- AND: Three or more non-safe corporations will take part in the merger
- WHEN: Current player places that tile
- THEN: System prompts current player to select which corporation will survive, then prompts all users to either hold, sell, or trade their stocks


## Use Case 6: Load Game


- GIVEN: User clicked load game
- WHEN: User selects game to load
- THEN: System loads game and resumes it


## Use Case 7: Save game 


- GIVEN: User clicked save game while in a game
- WHEN: User enters a save name
- THEN: System saves game in save folder with user entered name and exits current game


## Use Case 8: Sell Stock


GIVEN: Player has some amount of shares in corporation being absorbed in a merger
AND: It is players turn to trade, sell, or hold
WHEN: Player selects to sell stocks  
AND: Player enters number of stocks to sell 
THEN: The shares are given back to the system (market)  
AND: The player's balance is increased by the value of stocks sold  


## Use Case 9: Buy Stock

### Test 1

| Field            | Value |
|------------------|-------|
| Player Balance   | $6000 |
| Shares Purchased | 1-3   |
| Shares Available | Yes   |
| Enough Money     | Yes   |

GIVEN: It is the buy stock part of the current players turn  
WHEN: Player decides to buy 1, 2, or 3 stocks in an existing corporation 
AND: Those shares are available to be purchased  
AND: The user has enough money to purchase those shares  
THEN: The player is given those shares  
AND: The player's balance is reduced by the number of stocks purchased and their price  


## Use Case 10: Trade Stock

| Field             | Value       |
|-------------------|-------------|
| Player Shares     | At least 1  |
| Shares to be sold | More than 1 |

GIVEN: It is the players turn to trade, sell, or hold during a merger
WHEN: The player selects to trade in those shares  
THEN: The player receives one share in the surviving corporation for every two shares of the defunct corporation stock that they trade 
AND: The player has the defunct shares that they traded removed  


## Use Case 11: Place Tile

### Test 1
- GIVEN: Player has a tile
- AND: The tile can be placed
- AND: The tile merges two corporations (ex. "Green Triangle", and "Cheese Inc.")
- WHEN: The tile is placed
- THEN: The corporations (ex. "Green Triangle", and "Cheese Inc.") will be merged
- AND: All players will be prompted to hold, sell, or trade stocks

### Test 2
- GIVEN: Player has a tile
- AND: The tile can be placed
- AND: The tile creates a new corporation (ex. "Green Triangle")
- WHEN: The tile is placed
- THEN: The player will create the corporation (ex. "Green Triangle")
- AND: The player will receive the founder stock bonus


### Test 3
- GIVEN: Player has a tile
- AND: The tile can be placed
- AND: The tile does not create or merge a corporation
- WHEN: The tile is placed
- THEN: The board is updated with that tile

## Use Case 12: Draw Tile
- GIVEN: The current player has less than 6 tiles
- AND: There are tiles left in the tile pile
- WHEN: The player draws a tile
- THEN: The player receives the tile (ex. "9A") from the tile pile

## Use Case 13: Start Game
- GIVEN: Application is open
- WHEN: A player clicks a button to start the game
- THEN: Prompts for number of players
- AND: All players are given starting money and 6 tiles
- AND: The first player begins their turn

## Use Case 14: Found Corporation
- GIVEN: The player chooses which corporation to create
- WHEN: The game receives the corporation choice (ex. "Cheese Inc.")
- THEN: The corporation is created and the player receives a founder's bonus