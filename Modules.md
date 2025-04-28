Welcome to the TUM-SchnapsDispenser-Cobot wiki!
This is the documentation of Schnaps Dispenser project from WiSe2024 Praktikum Subtainable Process Automation.

## 1. detect_select_glass_to_turn_to_hover_1.urp
![detect_select_glass_part_1](https://github.com/jyi2333/TUM-SchnapsDispenser-Cobot/blob/main/images/detect_select_glass%20part%201.jpg)
![detect_select_glass_part_2](https://github.com/jyi2333/TUM-SchnapsDispenser-Cobot/blob/main/images/detect_select_glass%20part%202.jpg)

* parameters: `glass_x` for rows and`glass_y` for columns of glasses
* registers: `in1` for `glass_x`, `in2` for `glass_y`
* start position: `home`
* end position: `Turn_to_hover_1`
<br />This program is an extension of program `mixer_select_glass.urp`. It will go through the array[glass_x][glass_y] from `[0,0]` till a glass is detected, the detected glass will be selected and picked up, then it will be moved to a existing position `Turn_to_hover_1` which is defined in repository `cocktail_mixer`, which is for reuse of `mixer_put_glass_and_grab.urp`.


https://github.com/user-attachments/assets/eb54bb12-6e62-4f4d-895d-f8220ec73f1c



## 2. mixer_put_glass_and_grab.urp
* parameters: NULL
* registers: NULL
* start position: home
* end position: `Turn_to_hover_1`
As mentioned above, this is a reuse (w/o modification) of existing program in directory `cocktail_mixer` which moves the glass from `Turn_to_hover_1` to `hover_1`, and then grab it again from another direction in order to move it to the next glass position `pour_pos` in Step 3.


https://github.com/user-attachments/assets/a99ca547-4fdb-457e-a935-9cc8585d57ee



## 3. place_glass_hover_1_to_pour_pos_rotate_gripper.urp
![place_glass_hover_1_to_pour_pos_rotate_gripper](https://github.com/jyi2333/TUM-SchnapsDispenser-Cobot/blob/main/images/place_glass_hover_1_to_pour_pos_rotate_gripper.jpg)
This program will move the glass to `pour_pos` and then move and rotate the gripper to `pour_start`. This program is used to connect the two existing programs. The rotation is required because `grab_pour_put_back_bottle.urp` was designed before the `mixer_put_glass_and_grab.urp` was found, and also to avoid crashing the camera. 


https://github.com/user-attachments/assets/6c8d3cd4-db75-4e30-8a58-25779b1b587c



## 4. grab_pour_put_back_bottle.urp
![grab_pour_put_back_bottle_part_1](https://github.com/jyi2333/TUM-SchnapsDispenser-Cobot/blob/main/images/grab_pour_put_back_bottle_part_1.jpg)
![grab_pour_put_back_bottle_part_2](https://github.com/jyi2333/TUM-SchnapsDispenser-Cobot/blob/main/images/grab_pour_put_back_bottle_part_2.jpg)
![grab_pour_put_back_bottle_part_3](https://github.com/jyi2333/TUM-SchnapsDispenser-Cobot/blob/main/images/grab_pour_put_back_bottle_part_3.jpg)
This program will start from `pour_pos` then grab the bottle x and pour it y times as required, then put the bottle back to its position and move the gripper back to `pour_pos`.



https://github.com/user-attachments/assets/ccb005d5-f105-43d4-bb20-5fb31f62e2ba


## 5. pour_end_home.urp
This program will move gripper back home from `pour_pos` in a safe routine.
![pour_end_home]（https://github.com/jyi2333/TUM-SchnapsDispenser-Cobot/blob/main/images/pour_end_home.jpg）



https://github.com/user-attachments/assets/56b82d07-7bfd-4a38-90f5-2ce48d6185cf

