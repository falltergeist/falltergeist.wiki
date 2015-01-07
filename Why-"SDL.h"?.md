## Do I ```#include <SDL.h>``` or ```#include <SDL/SDL.h>```?

[https://wiki.libsdl.org/FAQDevelopment#Do_I_.23include_.3CSDL.h.3E_or_.3CSDL.2FSDL.h.3E.3F](https://wiki.libsdl.org/FAQDevelopment#Do_I_.23include_.3CSDL.h.3E_or_.3CSDL.2FSDL.h.3E.3F)

The most portable way to include SDL headers is to use quotes around the header name:

```#include "SDL.h"```

## What is the difference between ```#include <filename>``` and ```#include "filename"```?

[http://stackoverflow.com/questions/21593/what-is-the-difference-between-include-filename-and-include-filename#comment1119126_50266](http://stackoverflow.com/questions/21593/what-is-the-difference-between-include-filename-and-include-filename#comment1119126_50266)

The sequence of characters between < and > uniquely refer to a header, which isn't necessarily a file. Implementations are pretty much free to use the character sequence as they wish. (Mostly, however, just treat it as a file name and do a search in the include path, as the other posts state.)

If the #include "file" form is used, the implementation first looks for a file of the given name, if supported. If not (supported), or if the search fails, the implementation behaves as though the other (#include <file>) form was used.

Also, a third form exists and is used when the #include directive doesn't match either of the forms above. In this form, some basic preprocessing (such as macro expansion) is done on the "operands" of the #include directive, and the result is expected to match one of the two other forms.

Notice that real wold example when `#include <SDL.h>` won't be worked still not found.