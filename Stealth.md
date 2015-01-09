# How stealth works in F2

There are 2 aspects when using Sneak skill - the detection range and whether your sneak attempt is successful or not.

When you enable sneak, a roll against your sneak skill is made. If you succeeded - a "successful" sneak mode is enabled. When you are in this mode, detection range is reduced 4 times!

If successful, next roll will automatically be done after 1 game minute, otherwise next roll delay is based on your skill:

*   <= 80 - 60 seconds
*  81-100 - 40 seconds
* 101-135 - 30 seconds
* 136-170 - 20 seconds
* 171-200 - 15 seconds
* 201-250 - 12 seconds
*   > 250 - 10 seconds

Actual detection is performed manually in scripts (and sometimes also checked in combat AI) based on range to target. Detection range (maximum range at which "obj_can_see_obj" returns 1) is based on watcher's perception, facing relative to target, weather sneak mode is ON and weather it's a successful sneak or not. 

Rough algorithm:

* Initial range equals to watcher perception
* If target is in front of the watcher (abs(tile_direction_between_objects - critter_facing) is 0, 1 or 5 compared to watcher facing direction), range increased about 3 times
* If target is using sneak:
    * If it's a successful sneak (see above), range is reduced 4 times
    * On unsuccessful sneak, range is only reduced by 33% (*2/3)
* If Sneak skill is more than 120, range is additionally reduced by 1 hex. There is no gradual reduction of detection range when you increase skill.

How tested:
* empty desert map 
* one person (PE 7)
* sneak 24, tried 100, 130, 200
* tried day and night
* when script function obj_can_see_obj returns 1 for the first time, record the distance

Result ranges:
* 35 tiles from the front w/o using sneak
* either 23 or 8 tiles from the front when using sneak
* 7 tiles from back w/o sneak
* 4 tiles from back using sneak
