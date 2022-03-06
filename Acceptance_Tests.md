# Acceptance Tests

## Use Case 1: Discard Tile

### Test 1
- Given: Player selects the option to discard tile(s)

| Field | Value |
|:------|:------|
| Tile  | A1    |
| Tile  | A2    |

- WHEN: The player chooses the tile(s) to be discarded
- AND: The tile(s) are allowed to be discarded
- THEN: The system removes the tiles from the players hand (and current game)
- AND: The player picks tiles from the tile pile to replace the discarded tiles.

### Test 2
- Given: Player selects the option to discard tile(s)

| Field | Value |
|:------|:------|
| Tile  | E9    |

- WHEN: The player chooses the tile(s) to be discarded
- BUT: The tile(s) are not valid to be discarded
- THEN: The system will inform the player the tiles cannot be discarded

## Use Case 2: Set Stock Visibility

### Test 1
- Given: The system asks the players (with a popup) if they would like to set stock visibility

| Field    | Value |
|----------|-------|
| Player 1 | Yes   |
| Player 2 | Yes   |
| Player 3 | Yes   |
| Player 4 | Yes   |

- AND: The players enter their choice.
- THEN: The system determines that majority/all chose yes
- AND: Sets the stock's visibility to visible

### Case 2
- Given: The system asks the players (with a popup) if they would like to set stock visibility

| Field    | Value |
|----------|-------|
| Player 1 | Yes   |
| Player 2 | Yes   |
| Player 3 | Yes   |
| Player 4 | No    |

- AND: The players enters their choice
- THEN: The system determines that majority chose yes
- AND: Sets the stock's visibility to visible

### Case 3
- Given: The system asks the players (with a popup) if they would like to set stock visibility

| Field    | Value |
|----------|-------|
| Player 1 | Yes   |
| Player 2 | No    |
| Player 3 | No    |
| Player 4 | No    |

- AND: The players enters their choice
- THEN: The system determines that majority chose no
- AND: Sets the stock's visibility to not visible

## Use Case 3: Hold Stock

### Test 1
- GIVEN: It is a players turn, on the buy stock step

| Field             | Value |
|:------------------|:------|
| Corporation       | Stock |

- WHEN: The player presses the hold stock button
- AND: The system asks the player what stock and the amount they would like to buy
- WHEN: The player chooses the stock and amount they would like to buy
- AND: The system checks that the stock is for a valid corporation
- THEN: The system removes the appropriate amount of money for the chosen stock
- AND: The system gives the player their chosen stock

### Test 2
- GIVEN: It is a players turn, on the buy stock step

| Field             | Value |
|:------------------|:------|
| Corporation       | Stock |

- WHEN: The player presses the hold stock button
- AND: The system asks the player what stock and the amount they would like to buy
- WHEN: The player chooses the stock and amount they would like to buy
- AND: The system checks that the stock is for a valid corporation
- AND: The stock is not for a valid corporation
- THEN: The system informs the player they cannot buy that stock

## Use Case 8: Sell Stock

### Test 1

| Field             | Value      |
|-------------------|------------|
| Player Shares     | At least 1 |
| Shares to be sold | At most 1  |

GIVEN: Some amount of shares in any corporation  
WHEN: The player attempts to sell a number of shares of a specific corporation  
AND: The player has that amount of shares in the company  
THEN: The shares are given back to the system (market)  
AND: The player's balance is increased to the correct amount  

### Test 2

| Field             | Value       |
|-------------------|-------------|
| Player Shares     | At least 1  |
| Shares to be sold | More than 1 |

GIVEN: Some amount of shares in any corporation  
WHEN: The player attempts to sell a number of shares of a specific corporation  
AND: The player does not have that amount of shares  
THEN: The system displays an error  
AND: The player keeps their same amount of shares  
AND: The player's balance remains the same  

## Use Case 9: Buy Stock

### Test 1

| Field            | Value |
|------------------|-------|
| Player Balance   | $6000 |
| Shares Purchased | 1-3   |
| Shares Available | Yes   |
| Enough Money     | Yes   |

GIVEN: A starting balance of 6000 dollars  
WHEN: A player attempts to purchase 1-3 shares of stock  
AND: Those shares are available to be purchased  
AND: The user has enough money to purchase those shares  
THEN: The player is given their shares  
AND: The player's balance is updated to the correct amount  

### Test 2

| Field            | Value |
|------------------|-------|
| Player Balance   | $6000 |
| Shares Purchased | 1-3   |
| Shares Available | No    |
| Enough Money     | Yes   |

GIVEN: A starting balance of 6000 dollars  
WHEN: A player attempts to purchase 1-3 shares of stock  
AND: Those shares are not available to be purchased  
THEN: The system displays an error  
AND: No stocks are issued  
AND: The player's balance remains the same  

### Test 3

| Field            | Value |
|------------------|-------|
| Player Balance   | $6000 |
| Shares Purchased | 1-3   |
| Shares Available | Yes   |
| Enough Money     | No    |

GIVEN: A starting balance of 6000 dollars  
WHEN: A player attempts to purchase 1-3 shares of stock  
AND: The player does not have enough money to purchase those shares  
THEN: The system displays an error  
AND: No stocks are issued  
AND: The player's balance remains the same  

### Test 4

| Field            | Value |
|------------------|-------|
| Player Balance   | $6000 |
| Shares Purchased | 4..*  |

GIVEN: A starting balance of 6000 dollars  
WHEN: A player attempts to purchase 4 or more shares of stock  
THEN: The system displays an error  
AND: No stocks are issued  
AND: The player's balance remains the same  

## Use Case 10: Trade Stock

| Field             | Value       |
|-------------------|-------------|
| Player Shares     | At least 1  |
| Shares to be sold | More than 1 |

GIVEN: 2 or more shares of a defunct corporation  
WHEN: The player attempts to trade in those shares  
THEN: The player receives one share in the surviving corporation for every two shares of the defunct corporation  
AND: The player has the 2 defunct shares removed from their hand  


## Use Case 11: Place Tile

### Test 1
- GIVEN: Player tries to place a tile

| Field | Value |
|:------|:------|
| Tile  | 3F    |

- AND: The tile can be placed
- AND: The tile merges two corporations, "Green Triangle", and "Cheese Inc."
- WHEN: The tile is placed
- THEN: The corporations "Green Triangle", and "Cheese Inc." will be merged
- AND: Players will be prompted to hold, sell, or trade stocks

### Test 2
- GIVEN: Player tries to place a tile

| Field | Value |
|:------|:------|
| Tile  | 12C   |

- AND: The tile can be placed
- AND: The tile creates a new corporation, "Green Triangle"
- WHEN: The tile is placed
- THEN: The user will create the corporation "Green Triangle"

### Test 3
- GIVEN: Player tries to place a tile

| Field | Value |
|:------|:------|
| Tile  | 4B    |

- AND: The tile can be placed
- AND: The tile does not create or merge a corporation
- WHEN: The tile is placed
- THEN: The player is allowed to continue their turn

## Use Case 12: Draw Tile
- GIVEN: The player has less than 5 tiles
- AND: There are tiles left in the tile pile
- WHEN: The player's draws a tile
- THEN: The player receives the tile "9A" from the tile pile

## Use Case 13: Start Game
- GIVEN: A player clicks a button to start the game
- WHEN: All players are given starting money and 6 tiles
- THEN: The first player begins their turn

## Use Case 14: Found Corporation
- GIVEN: The player chooses which corporation to create

| Field       | Value       |
|:------------|:------------|
| Corporation | Cheese Inc. |

- WHEN: The game receives the corporation choice "Cheese Inc."
- THEN: The corporation "Cheese Inc." is created and the player receives a founder's bonus