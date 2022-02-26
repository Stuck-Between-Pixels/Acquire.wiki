# MVP Refinement

## MVP Requirements
<ol>
  <li>The game must be able to allow two people to play. </li>
  <li>The game must allow the player to save the game to a file and then load it from the file at runtime so they can continue playing.  </li>
  <li> It should also be able to:
    <ul>
      <li> Note: The game will be the stock market banker. </li>
      <li> ** Correctly process a player’s turn: **
      <ol>
        <li> At the beginning of the game, give each player six tiles that only the player can see and correctly give the player $6000 in-game money. </li>
        <li> Also, to decide which player goes first they each get a random tile and whoever's tile is closest to 1A goes first and those tiles are left on the board. (9A is closer than 1B) </li>
        <li> During a player's turn they can do three things in order: (1) Play a tile onto the gameboard by putting it on its matching space. In this case they can click on the tile for it to be placed. (2) Buy stocks of any active corporations. However, there is a limit of three per turn. (3) Draw a new tile from the tile sack. </li>
      </ol>
        <li>** Correctly handle the tiles: ** If a player places a tile next to an unincorporated tile already on the gameboard (vertically or horizontally), a corporation is founded. The game should ask the player which corporation they would like to place on the tiles and then give the player a free founder’s bonus stock (of the corporation type). If there aren’t any let then no founders bonus stock is given out. </li>
        <li>** Correctly handle money: ** When a player chooses to buy a corporation stock (up to 3) the money should be automatically taken out of their money. </li>
        <li> Correctly handle merges: If a corporation has 11 or more tiles it is considered “safe” and cannot be absorbed by another corporation for the rest of the game. A tile that would merge two safe corporations is unplayable and can be discarded and replaced later in the turn.
          <ul>
            <li> A safe corporation can absorb a small corporation, but two safe corporations cannot merge.</li>
          </ul>
        <li>** Correctly handle stocks and banking: ** The game will keep track of how many stocks there are and only allow the player to buy three per turn. In addition, it will let the player know if there are no more stocks to buy. As mentioned before, when a purchase or sell of stocks occur the game will automatically add or remove the money from the player's cash. </li>
        </li>
        </ul>
        <li> ** The game must have a GUI: ** It will have a very simple interface that uses static buttons for the money, stocks, and tiles. It will have a simple board that resembles the game board. It will also show the corporations that are on the tiles. All board game items will look similar to the original design.
        <li> The underlying system design must have at least three separate instances of design patterns of different types. </li>
    </ol>
</ul>
