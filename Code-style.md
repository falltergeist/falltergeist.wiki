## The #define Guard

All header files should have ```#define``` guards to prevent multiple inclusion. The format of the symbol name should be ```FALLTERGEIST_<CLASSNAME>_H```.

```C++
#ifndef FALLTERGEIST_CLASSNAME_H
#define FALLTERGEIST_CLASSNAME_H

// your code here

#endif  // FALLTERGEIST_CLASSNAME_H
```

## Names and Order of Includes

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

## Namespaces

All Falltergeist code must be wrapped with Falltergeist namespace.

```C++
namespace Falltergeist
{
    // your code here
}
```