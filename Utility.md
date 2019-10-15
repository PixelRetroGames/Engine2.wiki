# Utility
This library implements the most used simple functions.
```cpp
#include "UTIL/UTIL.h"
```

### Get_type
This function gets the type of the argument in a const char* format.
```cpp
printf("%s\n", UTIL::Get_type(object));
printf("%s\n", UTIL::Get_type<type>());
```

### Set_console_size
```cpp
UTIL::Set_console_size(int width, int height);
```