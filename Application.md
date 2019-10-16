# Application
This module has two components: Application and Application_state.

### 1. Application
The Application handles the window and the Application_state queue.
```cpp
#include "ENGINE/Engine.h"
#include "SANDBOX/include/Test_state.h"

int main( int argc, char *args[] )
{
 //Application(std::string _title,int w,int h,int _flags=0,
 //            std::string _icon="",
 //            int x=WINDOWPOS_CENTERED,int y=WINDOWPOS_CENTERED):
 Engine::Application app("test",800,600,0,"res/icon.png");
 app.Init();

 Sandbox::Test_state *sq=new Sandbox::Test_state(&app);

 app.Change_state(sq);

 app.Run();

 app.Close();

 return 0;
}
```

