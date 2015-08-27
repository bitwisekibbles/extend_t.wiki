## Welcome to the extend_t wiki! 

Here you can find all sorts of documentation on the types as part of extend_t! Each type is meant to be lightweight and can be included individually in any project you wish.

### Project Philosophy

"The idea behind `extend_t` is that you have a set of lightweight modular types that can work together using a central set of functions as well as work alone without the feeling the weight of the other types."

To include a single type in your project add the line of code:
```C
#include "{type}.h"
``` 
where {type} is the type you wish to use.

You can include as many types as you wish in one project. Each type by default only has facilities to handle itself and conversion with the lowest common denominator: the `C Array`. To allow types to interact, you must include `extend.h` into your project. The choice to leave these functions out of each individual type allows users who don't want to use {type} to have code for {type} in their software.

```C
#include "extend.h"
```

### Building with `extend_t`

To build with `extend_t`, just issue the command:
```php
$gcc [your project files] [{type}.c]
```
along with whatever flags you use to build your project. For each type, you need to add the type name (without the `_h`) with the `.c` extension, and with the extend.h header you need to add `extend.c`.