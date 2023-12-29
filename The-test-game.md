This is what the running application with the test game looks like:
![game](https://github.com/antonymouse/games2d/assets/44349420/3af848d3-19a3-465c-8426-bd926911cf8e)
The test game for 2d platformer is about a frog 
![frog_v2_right_tile00](https://github.com/antonymouse/games2d/assets/44349420/4b5d1934-09ce-4db1-9bde-5c7bc1c7d903)
jumping from one plant leaf 
![leaf_tile_64](https://github.com/antonymouse/games2d/assets/44349420/50d04cde-1c0e-4905-829b-7514fab261b5)
 to another in a pond of water 
![water_tile_64](https://github.com/antonymouse/games2d/assets/44349420/8f3d46a3-a30b-44f1-b7ae-582e7845bb35)
 .The frog is directed by the keyboard's movement keys. The frog has configurable max jump distance. Each jump direction has its own animation with configurable number of frames. Each frame in the sequence has a configurable animation length, expressed as a ration of total jump duration. The total jump duration is determined by the jump distance.  The pond (the game map) is made of 64x64 tiles. Each animation frame is also a 64x64 tile.
There is also an evil frog-eating plant 
![plant00](https://github.com/antonymouse/games2d/assets/44349420/9100162c-c960-44ca-9e13-86f59445cff6)
 sitting in a predefined location(s) of the pond's map, waiting for the frog to jump nearby. The plant has a configurable max grab radius and if it sees frog jumping within that radius and can intercept the frog during the jump, it pounces. A successful pounce ends the level. Currently there is no reload or next level. Plant movements are also represented by configurable animations just like the frog's.
The test game is about a frog but it is a matter of changing the image files for the NPCs, player, and tiles and the configuration to change this into a game of Mario jumping over lava blocks in a castle or a variety of other platformers. The "game" is currently not fully implemented: there is no scoring, no level reloading, no damage counting and so on. However if anyone needs the missing functionality and wants to use the code please don't hesitate to let me know by opening an issue or emailing. At very least I'll be happy to look at your pull request and most likely I'll just add the missing functionality myself.  
