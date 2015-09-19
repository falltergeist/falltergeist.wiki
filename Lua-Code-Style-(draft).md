## Sources

As a starting point, you can read following guides (they contain not only style guide, but some common idioms):

http://lua-users.org/wiki/LuaStyleGuide   
https://code.google.com/p/corsix-th/wiki/CodingConventions#Lua_code    
https://github.com/Olivine-Labs/lua-style-guide 


## Code formatting

- Use (number to be determined..) spaces for indentation, no tabs.
- All binary operators (including assignment) should have spaces around them (though, spaces around * and / are optional): `(a + b)*(c % d)/2`, `offset = obj.size()`, `damage = damage + weapon.minDmg()`.
- Space should be placed after comma in argument lists (not before):
```
  item:doSomeStuff(x, y + z, 1231, "stuff")
```
(to be continued...)


## Code structure

- Each class should be declared and defined in it's own module (several classes are permitted if they are private and only one class is exported).
(to be continued...)


Recommended read:

http://www.lua.org/manual/5.1/manual.html    
http://www.lua.org/pil/contents.html     
http://lua-users.org/wiki/LuaModuleFunctionCritiqued  
http://hisham.hm/2014/01/02/how-to-write-lua-modules-in-a-post-module-world/  