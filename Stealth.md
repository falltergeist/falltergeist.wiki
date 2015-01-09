# How stealth works in F2

Detection is based on range to target. Range is based on watcher's perception. If target is in front of the watcher (abs(tile_direction_between_objects - critter_facing) is 0, 1 or 5 compared to watcher facing direction), range increased considerably (about 3 times).

It seems sneak skill doesn't affect detection range much. If dude is using sneak, detection range is reduced by about 4 times at one instances and by 1/3 at other instances (tested multiple times on empty desert map against one person, can't see a pattern - detection range with sneak turned on and approaching from the front is either 24 tiles or 7 tiles; critter perception - 7). 
Then, if Sneak skill is more than 120, range is reduced by 1 hex. There is no gradual reduction of detection range when you increase skill.
