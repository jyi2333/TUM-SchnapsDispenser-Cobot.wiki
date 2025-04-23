Welcome to the TUM-SchnapsDispenser-Cobot wiki!
This is the documentation of Schnaps Dispenser project from WiSe2024 Praktikum Subtainable Process Automation.

## 1. detect_select_glass_to_turn_to_hover_1.urp
* parameters: `glass_x` and `glass_y` for the location of glasses
* registers: `in1` for `glass_x`, `in2` for `glass_y`
* start position: `home`
* end position: `Turn_to_hover_1`
<br />This program is an extension of program `mixer_select_glass.urp`. It will go through the array[glass_x][glass_y] from [0,0] till a glass is detected, the detected glass will be selected and picked up, then it will be moved to a existing position `Turn_to_hover_1` which is defined in repository `cocktail_mixer`, which is for reuse of `mixer_put_glass_and_grab.urp`.

<video width="640" height="360" controls>
  <source src="https://github.com/jyi2333/TUM-SchnapsDispenser-Cobot/blob/main/videos/detect_select_glass.mp4">
  Your browser does not support the video tag.
</video>

## 2. mixer_put_glass_and_grab.urp
* parameters: NULL
* registers: NULL
* start position: home
* end position: `Turn_to_hover_1`
As mentioned above, this is a reuse of existing program to move the glass from `Turn_to_hover_1` to `hover_1`, and then grab it again from another direction in order to move it to the next glass position `pour_pos` in Step 3.

## 3. place_glass_hover_1_to_pour_pos_rotate_gripper.urp
This program will move the glass to `pour_pos` and then move and rotate the gripper to `pour_start`. This program is used to connect the two existing programs.

## 4. grab_pour_put_back_bottle.urp
This program will start from `pour_pos` then grab the bottle x and pour it y times as required, then put the bottle back to its position and move the gripper back to `pour_pos`.

## 5. pour_end_home.urp
This program will move gripper back home from `pour_pos` in a safe routine.
![position of glasses](https://github.com/jyi2333/TUM-SchnapsDispenser-Cobot/blob/main/images/glasses.jpg)
![position of bottles, pour_pos, hover_1](https://github.com/jyi2333/TUM-SchnapsDispenser-Cobot/blob/main/images/positions.jpg)