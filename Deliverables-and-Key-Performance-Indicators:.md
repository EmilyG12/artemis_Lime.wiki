
1 -  The Bluetooth connection from player A to player B must be established so that it can advertise different states. This includes
-          A waiting ad
-          A battle engage ad
-          An initialise fight ad
-          A fighting ad
-          A fleeing ad
Each must be able to be retrieved and reciprocated by both individual m5 boards 
 
2 – The viewer must have an established UI which is clear of clutter and displays all required data appropriately, this includes:
-          Enemy and player health (both in text and in a visual ‘bar’ style)
-          Character names of enemy and player Pokémon
-          Action selection (attack 1/2, block, flee)
-          The images of enemy and player Pokémons
-          A pointer to indicate what action the system is currently prepared to select (only if not using touch screen)  

3 – The base board must be able to retrieve positional data on the two players using RSSI and ultrasonic ranging data. This implies use of data fusion to retrieve a relative ‘base board distance’ for both players. Upon retrieving this data, if the relative positions of either player is above a threshold distance of >2m, the player is assumed to have fled and automatically loses the battle. This information must be relayed to all other systems (both player M5s as well as the web dashboard) 
 
4 – The web dashboard must be able to retrieve data from the base board, and using this must be able to update a full log history as well as a leaderboard regarding current and previous matches for the ‘day’ (beginning of starting web dashboard).  

5 – A complete match must be able to occur between two players. This implies that both M5s must be equipped with firmware that can select an opponent, battle the opponent, and perform battling sequences with the opponent. This requires the implementation of character selection in firmware, the use of turn-based logic (blocking of inputs from one player when it is not their turn), the creation of a rudimentary damage system, and an ‘end game’ sequence.  
