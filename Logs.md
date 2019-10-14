# Logs
Logging helps for debugging in production and also in release. It can be done in two ways: live or offline.
## How to use the logger
```cpp
#include "LOG/LOG.h"

int main()
{
 LOG::Init();

 //Do stuff

 LOG::Close();
}
```

## Specialized loggers
A Specialized Logger has a name, an optional file reffered to by its path or a FILE* and a flag for printing only in console, only in file or in both.
```cpp
int main()
{
 LOG::Init();

 //This specialized logger will only print in "debug.log", appending at end of the file
 LOG::Add_logger("Debug","debug.log",false);
 
 //This one will only log in the console
 LOG::Add_logger("Live");

 //This one will log both in the console and in file
 LOG::Add_logger("Important","important.log",true);

 LOG::Close();
}
```

## Types of logs
There are 4 types of logs: info, warning, error and critical. The info type can by disabled.
```cpp
int Some_function(char *s)
{
 if(s == NULL)
    {
     LOG_CRITICAL("Live","Can't process Some_function(NULL)");
     return -1;
    }

 if(s[0] != '-')
    {
     LOG_WARNING("Live","Wrong format in Some_function(%s)",s);
     s[0]='-';
    }

 if(strlen(s) <= 1)
    {
     LOG_ERROR("Live","strlen(%s) <= 1 in Some_function",s);
     return 1;
    }

 int n = strlen(s);
 LOG_INFO("Live","Some_function(%s) = %d",s,n);
 return n;
}

void Init()
{
 //To disable info for all Specialized Loggers
 LOG::Disable_info();
}
```

## Modes
### 1. Live
In the live logging mode, the logging messages are displayed in real time. This means that logging has the highest priority and will have an impact on the overall performance of the program.
**By default the logger will be set on live mode.**

### 2. Offline
In the offline logging mode, the logs are displayed with a delay set by user. This way, the logger uses less CPU and displays logs in chunks.
```cpp
int main()
{
 LOG::Init();
 
 //This will activate the offline mode and the logs will be displayed once every second
 LOG::Set_printing_interval_ms(1000);
}
```
