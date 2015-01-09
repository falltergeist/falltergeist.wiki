# How stealth works in F2

Detection is based on range to target. Range is based on watcher's perception. If target is in front of the watcher (abs(tile_direction_between_objects - critter_facing) is 0, 1 or 5 compared to watcher facing direction), range increased considerably (about 3 times).

It seems sneak skill doesn't affect detection range much. If dude is using sneak, detection range is reduced by about 4 times at one instances and by 1/3 at other instances. 
Then, if Sneak skill is more than 120, range is reduced by 1 hex. There is no gradual reduction of detection range when you increase skill.

How tested:
* empty desert map 
* one person (PE 7)
* sneak 24, tried 100, 130, 200
* tried day and night
* when script function obj_can_see_obj returns 1 for the first time, record the distance

Result ranges:
* 35 tiles from the front w/o using sneak
* either 23 or 8 tiles from the front when using sneak (couldn't see a pattern, it's like either you have been seen by the critter when you turned on sneak or not) 
