see the process in [liquorDispenser](https://cpee.org/hub/?stage=development&dir=Teaching.dir/Prak.dir/TUM-Prak-24-WS.dir/Jingwen%20Yi.dir/liquorDispenser.dir/)
If it did't work, see [schnapsDispenser_v1.xml](https://cpee.org/hub/server/Teaching.dir/Prak.dir/TUM-Prak-24-WS.dir/Jingwen%20Yi.dir/liquorDispenser.dir/schnapsDispenser_v1.xml/open?stage=development)

The Test performance: see videos in [Modules](https://github.com/jyi2333/TUM-SchnapsDispenser-Cobot/wiki/Modules)
### variables 
* `glass_x` and `glass_y` represent the indices of glasses.
* `index` counts loops, which represents for the numbers of bottles involved in a recipe.
* `loop` tells the robot how many portions are required from `bottle_x`.


### Test Data Element
* `glass_x => 2` and `glass_y => 5` means we have 2 rows of glasses, each row 5 glasses. These 2 parameters are PUT into corresponding registers of the robot before loop. 
* `ingredients [[1,2],[3,1]]` means this recipe requires 2 portions from bottle 1 and 1 portion from bottle 3. 


![position of glasses](https://github.com/jyi2333/TUM-SchnapsDispenser-Cobot/blob/main/images/glasses.jpg)
![position of bottles, pour_pos, hover_1](https://github.com/jyi2333/TUM-SchnapsDispenser-Cobot/blob/main/images/positions.jpg)
