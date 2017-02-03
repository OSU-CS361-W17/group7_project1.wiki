**Story:** As a player, I want to be able to shoot at my opponent, so that I can sink their ships and have a winning goal.

**Conversation:**

**Confirmations:**

***

**Story:** As a player, I want to be able to place my ships, so that my opponent has something to shoot at.

**Conversation:**
* Ships should not be placed partially off-grid
* Ships should not overlap

**Confirmations:**
* Test that an unplaced ship remains at 0,0 if it's placed overlapping with another ship
* Test that an unplaced ship remains at 0,0 if it's placed partially off-grid
* Make the post request and test that the ship in question's start and end coordinates are as specified (with start coords and orientation)
* Test that updating a ship's position with valid values places the ship as specified

***

**Story:** As a player, I want the AI to fire at my ships, so that I have the potential to lose.

**Conversation:**

**Confirmations:**

***

**Story:** As a player, I want the AI to place its ships, so that I have something to fire at.

**Conversation:**

**Confirmations:**
GOT THIS BRENNAN GILES

***

**Story:** As a player, I want the game to end when all ships on one side are sunk, so that the game can have a winning condition.

**Conversation:**

**Confirmations:**