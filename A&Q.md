### Explosives
* How much damage each explosives produces?
Anser:  
`Dynamite: 30-50 `  
`Plastic Explosive: 40-80`  

* What event occurs when it explodes near the door in the ARTEMPLE? Is it some built in handler or script function?

Answer:  
```
procedure damage_p_proc begin
   variable Door;

 if (weapon_dmg_type(target_obj) == DMG_explosion) then begin

   Door:=create_object(PID_BLOWN_ARROYO_CAVE_DOOR,tile_num(self_obj),elevation(self_obj));
   destroy_object(self_obj);
 end
end
```

* Is damage the same in all parts of explosion?   
`Yes.`

### Pipboy
* Where automaps are taken from? Are they dynamicaly generated from locations or stored in some files?