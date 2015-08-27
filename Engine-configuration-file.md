# Discussion

See [#97](https://github.com/falltergeist/falltergeist/issues/97).

**Warning!** Some info below is outdated. Config is now in Lua script format and some new settings were added.


# Description
Config file is a regular [INI](http://en.wikipedia.org/wiki/INI_file file) with case-insensitive property (keys) and section names. Lines starting with `#` and `;` are treated like comments and ignored.

## Types

Parser supports four value types:

    **Type** | **Description**
    :---------: | ---------------
    bool        |  a boolean value; literal values `on`, `true`, `yes` are truthy, `off`, `false`, `no` are falsy
    int           | signed integer
    double    | floating value with optional exponent
     string     | all values which was not parsed as the bool, int, or double.

# Sections

## [video]

**OPTION**  | **VALUE TYPE** | **DESCRIPTION** | **DEFAULT**
------------- | :-------------: | --------------- | ---
width  | int | screen width in pixels | 640
height | int | screen height in pixels | 480

## [audio]

**OPTION**  | **VALUE TYPE** | **DESCRIPTION** | **DEFAULT**
------------- | :-------------: | --------------- | -----
enabled | bool | use audio or not | no


## [game]

**OPTION**  | **VALUE TYPE** | **DESCRIPTION** | **DEFAULT**
------------- | :-------------: | --------------- | -----
init_location | string | location where the game starts | klamall
force_location | bool | skip menu screen and go straight to the `init_location` | no
display_fps | bool | whether to display FPS | yes
display_mouse_position | bool | whether to display current mouse coordinates | yes


## [logger]

Logger configuration.

Available severity levels (in order of increasing severity):

1. **debug** &mdash; low-level information for developers;
2. **info** &mdash; generic (useful) information about program operation;
3. **warning** &mdash; unexpected condition, but not necessary an error;
4. **error** &mdash; an error fatal for the current operation, but not for the functioning of the whole system;
5. **critical** &mdash; a severe error, which results in immediate program termination.

The Logger's severity level determines which messages are logged; only messages at that severity level or higher will be displayed. For example, if the logging level is set to **error**, only **error** or **critical** messages will be displayed.

**OPTION**  | **VALUE TYPE** | **DESCRIPTION** | **DEFAULT**
------------- | :-------------: | --------------- | -----
level | string | severity level to determine the visibility of logger messages | info
colors | bool | colorize logger output (not available on some platfroms) | yes



