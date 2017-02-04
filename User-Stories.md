**Story:** As a player, I want to be able to shoot at my opponent, so that I can sink their ships and have a winning goal.

**Conversation:**
* Create a method for checking collisions. We can probably use it in ship placement as well.
* Having an extra variable in the ship() would help for checking whether a shot lands or not (e.g. Vertical or Horizontal)
* Having external methods for serializing and deserializing would shorten the code necessary inside the collision checking method.

**Confirmations:**
* ~~checkCollision() takes shooting coordinates and checks each ship to see if position coincide. It checks whether the shot is directed at the player or the computer and updates the misses or hits array in respect to target. It also returns a boolean to the call (T for hit, F for Miss).~~ Moved to ship() class, no longer updates array. Still returns boolean.
* Method takes player input, shoots with that input then, in the same call, calls an AI method and shoots with the AI's coordinates.

***

**Story:** As a player, I want to be able to place my ships, so that my opponent has something to shoot at.

**Conversation:**
* Ships should not be placed partially off-grid
* Ships should not overlap

**Confirmations:**
* Test that an unplaced ship remains where it was if it's placed overlapping with another ship
* Test that an unplaced ship remains where it was if it's placed partially off-grid
* Make the fireAt post request and test that the ship in question's start and end coordinates are as specified (with start coords and orientation)
* Test that updating a ship's position with valid values places the ship as specified

***

**Story:** As a player, I want the AI to fire at my ships, so that I have the potential to lose.

**Conversation:**
* The AI should fire randomly at the player.
* The AI should not fire in the same place twice.

**Confirmations:**
* Test for AI actually shooting by checking the playerHit/Miss ArrayLists for being empty, then fire a shot and check that one of the ArrayLists contains a Coords value. (These were all eventually re-written into one large "shootingTest" method however.)
* Test for an edge case where the AI returns a _null_ shot value. (This actually also covers player shots.)

***

**Story:** As a player, I want the AI to place its ships, so that I have something to fire at. 
(Brennan Giles)

**Conversation:** 
* Don't place ships off grid
* Don't place ships on top of each other
* Make it randomized!

**Confirmations:**
* Test that ships do not populate grid when given incorrect coordinates.
* Test that all ships are placed.