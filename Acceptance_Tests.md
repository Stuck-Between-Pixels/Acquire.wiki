# Acceptance Tests

## Use Case 11: Place Tile

### Test 1
- GIVEN: Player tries to place a tile

Field | Value
:----- | :-----
Tile | 3F

- AND: The tile can be placed
- AND: The tile merges two corporations, "Green Triangle", and "Cheese Inc."
- WHEN: The tile is placed
- THEN: The corporations "Green Triangle", and "Cheese Inc." will be merged
- AND: Players will be prompted to hold, sell, or trade stocks

### Test 2
- GIVEN: Player tries to place a tile

Field | Value
:----- | :-----
Tile | 12C

- AND: The tile can be placed
- AND: The tile creates a new corporation, "Green Triangle"
- WHEN: The tile is placed
- THEN: The user will create the corporation "Green Triangle"

### Test 3
- GIVEN: Player tries to place a tile

Field | Value
:----- | :-----
Tile | 4B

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

Field | Value
:----- | :------
Corporation | Cheese Inc.

- WHEN: The game receives the corporation choice "Cheese Inc."
- THEN: The corporation "Cheese Inc." is created and the player receives a founder's bonus