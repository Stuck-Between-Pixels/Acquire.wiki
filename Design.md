# UI Design

## Start Screen 

![](Images/UI_Design/1-Start_Screen_COPY.png "Start Screen")

## Beginning of Game

![](Images/UI_Design/2-Beginning_of_Game.png "Beginning of Game")

## Creating a Corporation

![](Images/UI_Design/3-Create_Corporation.png "Create Corporation")

## Buying Stock 
The player would press the "Buy Stock" button. Then a popup would appear and the player can choose which stock they would like to buy based on which corporations have been formed. 

![](Images/UI_Design/4-Buy_Stock.png "Buy Stock")

## Buying Stock Confirmation
Confirming the purchase of stock after the player has chosen their stock to purchase. 

![](Images/UI_Design/5-Buy_Stock_Popup.png "Buy Stock Popup")

## Selling Stock 
The player would press the "Sell Stock" button. Then a popup would appear and the player can choose which stock they would like to buy based on the stocks they have.

![](Images/UI_Design/6-Sell_Stock.png "Sell Stock")

## Selling Stock Confirmation
Confirming the selling of stock after the player has chosen their stock to sell.

![](Images/UI_Design/7-Sell_Stock_Popup.png)

## Merge Corporations 

![](Images/UI_Design/8-Merge_Corporations.png)

## Merge Corporations Popup 1
First popup to choose which corporation to keep during a merger.
![](Images/UI_Design/9-Merge_Corporations_Popup_1.png)

## Merge Corporations Popup 2
Second popup to choose what they would like to do after the merger. (Pops up for each player)

![](Images/UI_Design/10-Merge_Corporations_Popup_2.png)

## Autosave

![](Images/UI_Design/11-Autosave_Example.png)

## Saving the Game

![](Images/UI_Design/12-Save_Game.png)

## Saving the Game "Save as" Popup

![](Images/UI_Design/13-Save_Game_Popup.png)

<br/>

# UI Design Principles Used

## Match the Real World
Used real items from the game such as the regular tiles, corporation tiles, stock cards, and the board.

## Consistency and Standards
Common icons are used and are consistent throughout the game.

## Help and Documentation
Help is provided, all dialogs have a cancel button.

## Recognition, Not Recall
Buttons to choose options. All information needed is available.

## Error Prevention
Confirmation on most things to verify that is what the user wants.

## Aesthetic and Minimalist Design
Dialogs don’t contain information which is irrelevant or rarely needed. Only needed information is shown.

<br/><br/>

# Sequence Diagrams

## Discard Tile

![](Images/Discardtile.png)

## Hold Stock

![](Images/Holdstock.png)

## Declare Game End

![](Images/Declaregameend.png)

## Decide Merger Outcome

![](Images/Decidemergeroutcome.png)

## Load Game

![](Images/Loadgame.png)

## Save Game

![](Images/Savegame.png)

## Sell Stock

![](Images/Sellstock.png)

## Buy Stock

![](Images/BuyStock.png)

## Trade Stock

![](Images/Tradestock.png)

## Place Tile

![](Images/PlaceTile.png)

## Draw Tile

![](Images/DrawTile.png)

## Start Game

![](Images/Startgame.png)

## Found Corporation

![](Images/Foundcorporation.png)

# Implementation Class Diagram

![](images/ClassDiagram.png)

# Design Patterns

- **Model View Controller** will be implemented with the UI as the view, Acquire as the controller, and Board as the model.
- **Memento** will be used to implement auto saving. Implemented with a memento class, Acquire as the caretaker, and board as the originator.
- **Object Pool** will implement the stocks since they are going to be used and reused. It is implemented through the tile pile.
- **Facade** is the UI. It acts as the main controller for everything in the app, providing an easy to use interface for the user and for the controller.
- **Iterator** will be used for TilePile and will return a random still available tile to the calling method. Implemented through TilePileIterator.
- **Observer:** The subject will be the board and the observers will be the players. Every time the board gets new values, the players will have their values updated as well.
- **Abstract Factory** will be used to define the factories for the player list, the tile pile, and the stock of each corporation.

