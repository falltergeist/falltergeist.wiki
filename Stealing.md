# How pickpocket works in Fallout 2

```
    function is_steal_success(thief, mark, item) 
    {
        chance_mod = 1 - steal_counter
        if (!has_pickpocket_perk(thief)) 
        {
            chance_mod -= 4 * item_size(item)
            if (is_standing_in_front(thief, mark)
                chance_mod -= 25
        }
        if (unknown_8bit_property_of(mark) & 3) // couldn't deduce this condition yet
            chance_mod += 20 
        success_chance = steal_skill(thief) + chance_mod
        if (success_chance > 95) 
            success_chance = 95
        if (thief == player && is_party_member(mark)) 
            roll_result = CRITICAL_SUCCESS
        else 
            roll_result = roll_vs_skill(success_chance, stat_critical_chance(thief))
            
        if (roll_result == CRITICAL_SUCCESS) 
            return true
        if (roll_result != FAIL) 
        {
            if (is_critter(mark))
                catch_chance = steal_skill(mark)
            else
                catch_chance = 30 - chance_mod
            mark_roll_result = roll_vs_skill(catch_chance, 0)
        }
        else
        {
            mark_roll_result = SUCCESS
        }
        if (is_success(mark_roll_result))
            return false
        else
            return true
    }
```

* *steal_counter* is apparently how many items you have stolen in one steal attempt.

* This function is not run when stealing from containers, knocked out critters or corpses.
