# Falltergeist Vision


### Primary Goals

* Free and truly open-source engine reimplementation.
* NO copyrighted content.
* Support for as much platforms as possible.
* Full support of Fallout 2 content and features at **1.0** milestone.
* Basic modding support (scripting and UI customization) at 1.0.


### Priorities

* Working prototypes as soon as possible (make it work, then make it good, then make it fast).
* Extensive use of C++ standards, instead of libraries like Boost.
* Small number of dependencies.


### Scripting Support

* Lua was chosen as a scripting engine for the project. It's very small, easy to read and learn, battle-proven (STALKER, WoW, tons of other games use it), fast (with *luajit*).
* Lua scripts should be used to "orchestrate" engine components and shape the game itself on highest level:
  * All UI: composition of UI components for each state, their properties, mouse/keyboard interaction, integration with game logic.
  * High-level game logic: critter actions and queues (using objects, skills, containers, attacking, explosions, etc.), barter system, combat system, damage/toHit/visibility/etc. calculations, critical tables, World Map, random encounters...


### Future Goals (after 1.0)

* Fallout 1 support as top priority after 1.0.
* Partial Sfall support for easier porting of popular mods like RP, Megamod, FoN (required features and VM opcodes).
* Improve code and extend modding capabilities after modders feedback.
* New text-based maps format (Lua, JSON, YAML, etc).
* Support for much larger maps (to "merge" city parts into one large map or create new large locations).
* New Mapper with main focus on productivity (copy-paste, multi-select, templates).
* New UI for mobile devices.
