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

### 2. Application State
An Application State stores all the entities, components and systems from a scene, the Event Bus and the Resource Manager. Application States work like scenes in other game engines. The user will make a new scene by creating a new class derived from the Application State and by overloading the following functions.
```cpp
virtual void Load()=0;
virtual void Clear()=0;

virtual void Pause()=0;
virtual void Resume()=0;

virtual void Handle_events()=0;
virtual void Update(int dt)=0;
virtual void Draw()=0;
```

From your derived class you can access the following.
```cpp
protected:
std::unique_ptr<ECS::Engine> engine;
RES_MANAGER::Centralized_resource_manager resource_manager;
EV_BUS::Event_bus event_bus;
Application *application;
```
