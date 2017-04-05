## No warnings

No warnings are allowed in the code (for all supported compilers). Warnings often indicate bugs in your code and we should always take care of those up front to avoid bugs in future.

## The #define Guard

All header files should have ```#define``` guards to prevent multiple inclusion. The format of the symbol name should be ```FALLTERGEIST_<CLASSNAME>_H```.

```C++
#ifndef FALLTERGEIST_CLASSNAME_H
#define FALLTERGEIST_CLASSNAME_H

// your code here

#endif  // FALLTERGEIST_CLASSNAME_H
```

## Order of Includes

There are three separate include sections. First section must contain headers from C++ distribution. Second section must contain Falltergeist headers. Third section is for third party headers

```C++
// C++ standard includes
#include <sstream>

// Falltergeist includes
#include "../Engine/CrossPlatform.h"
#include "../Engine/Font.h"

// Third party includes
#include "SDL.h"
```

Include names in second section must represent full path to file from "src" directory. For example: "../Engine/CrossPlatform.h" instead of "CrossPlatform.h"

## Headers

In all header files, only include the absolute minimum of other headers. Try to use forward-declarations instead of including headers for related classes, when you only work with pointers or references to those classes. This should make your compiling much faster during development.


## Namespaces

All Falltergeist code must be wrapped with Falltergeist namespace.

```C++
namespace Falltergeist
{
    // your code here
}
```

## Code formatting

- Use 4 spaces for indentation, no tabs.
- Opening braces should be on the next line, on the same level with closing braces.
- Indent function bodies and code blocks. Don't indent namespace blocks.
- "case" in switch blocks should be indented once. Case blocks should be indented twice, relative to opening brace of the switch block.
- Bodies of control structures should always be enclosed in braces. Example:
```
if (condition) 
{
    statement;
}
else
{
    statement;
}
```
- All binary operators should have spaces around them: `(a + b) * (c % d) / 2`. Assignment and compound assignment operators should also be surrounded with spaces: `offset = obj.size()`, `damage += weapon.minDmg()`.
- Space should be placed after all control keywords (like *if*, *for*), after comma in argument lists (not before), after semicolon in *for*:
```
for (auto it = items.begin(); it != items.end(); ++it)
{
    it->doSomeStuff(x, y + z, 1231, "stuff");
}
```
- Ampersand in type specifier should be next to the type name, not variable name. Use `const Point& position()` not `const Point &position()`.


## Identifiers

- All class and namespace names should be in CamelCase (starts with capital letter). Example: `Falltergeist::Game::GenericSceneryObject`.
- All class members, functions and variables should be named in camelCase (starts with lowercase letter).
- Names of all protected and private members of classes (methods and properties) should start with underscore: `std::string _name;`, `void _generateUi();`.
- All setter methods should be named *setPropertyName()*, where "PropertyName" corresponds to some private or protected member (for *_firstName* it will be *setFirstName()*). Similarly, all getters should follow the same principle, but without the "get": *firstName()*, *inventorySize()*, etc.


## Code structure

- Each class should be declared and defined in it's own .h/.cpp files.
- Namespace of the class should follow the path to the file. For example, `Falltergeist::Game::Object` class belongs to `_src/Game/Object.h` header.
- Avoid using unscoped enums for sets of constants, use *enum class* instead.
- Avoid using public member variables. Use private/protected variables with getter and setter.


## Preprocessor macros

Don't use preprocessor for constants and function-like macros. Use enum classes and normal functions (inline, if needed) instead.
