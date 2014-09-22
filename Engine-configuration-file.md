# Discussion

See [#97](https://github.com/alexeevdv/falltergeist/issues/97).

# Sections

## [video]

**OPTION**  | **VALUE TYPE** | **DESCRIPTION** | **DEFAULT**
------------- | :-------------: | --------------- | ---
width  | int | screen width in pixels | 640
height | int | screen height in pixels | 480
renderer | string | sdl or opengl | sdl

## [audio]

**OPTION**  | **VALUE TYPE** | **DESCRIPTION** | **DEFAULT**
------------- | :-------------: | --------------- | -----
enabled | bool | use audio or not | no


## [game]

**OPTION**  | **VALUE TYPE** | **DESCRIPTION** | **DEFAULT**
------------- | :-------------: | --------------- | -----
init_location | string | location where game starts | klamall


## [logger]

Logger configuration.

Available levels are:

1. **debug**
2. **info**
3. **warning**
4. **error**
5. **critical**

**OPTION**  | **VALUE TYPE** | **DESCRIPTION** | **DEFAULT**
------------- | :-------------: | --------------- | -----
level | string | level to determine the visibility of logger messages | info
colors | bool | colorize logger output (not available on some platfroms) | yes



