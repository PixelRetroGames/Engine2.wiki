# Entity Component System
### 1. Entities
Entities are a set of Components. The have no other purpose than being a collection of Components. We refer to Entities by their handle.
#### Example:
```cpp 
ECS::Entity_handle player = engine->Add_entity();
player.Add_component(Position(0,0)); 
```

### 2. Components
Components are used for storing data. **They don't describe behaviour / they don't have methods or functions!**
#### Example:
```cpp 
class Position : public ECS::Component<Position>
{
 public:
 int x,y;

 public:
 Position(int _x,int _y) : x(_x),y(_y) {};
};
```

### 3. Systems
Systems are the only part of this pattern that involves behavior. They take all the Entities with a certain set of Components and apply some logic to them. To know which Components are in the set, each System has its own mask.
#### Example:
```cpp 
class Move_AI_system: public ECS::System
{
 public:
 Move_AI_system()
 {
  mask.Add_component<Position>();
  mask.Add_component<Movable>();
  mask.Add_component<AI>();
 }

 //This function is called every frame and **dt** is the last frame's duration
 void Update(int dt)
 {
  for(auto &entity : entities)
      {
       ECS::Component_handle<Position> pos;
       engine->Translate(entity,pos);

       ECS::Component_handle<Movable> mov;
       engine->Translate(entity,mov);
       
       pos->x += mov->x_vel;
       pos->y += mov->y_vel;
      }
 }
 
 //This function is also called every frame in the render section of the game loop
 void Render();
 
 //This function is called when the system is initialized, in the load section of the Application_state
 void Init();
};

//Systems should be used as unique_pointers
std::unique_ptr<ECS::System> move_AI_system;
```
### 4. Tying it all together 
The ECS::Engine class is connecting everything. One ECS::Engine object is already declared in each Application_state so we will use that one.
#### Example:
```cpp
// class Test_state : public Engine::Application_state
void Test_state::Load()
{
 move_AI_system = make_unique<Move_AI_system>();
 engine->Add_system(std::move(move_AI_system));

 move_player_system = make_unique<Move_player_system>();
 engine->Add_system(std::move(move_player_system));

 player = engine->Add_entity();
 player.Add_component(Position(0,0)); 
 player.Add_component(Movable(0,0));

 for(int i=0;i<10;i++)
     {
      enemies[i] = engine->Add_entity();
      enemies[i].Add_component(Position(50+i*10,50+i*10));
      enemies[i].Add_component(Movable(1,1));
      enemies[i].Add_component(AI());
     }

 //Make sure to initialize all the newly added systems
 engine->Init();
}
```

## Extra
The following objects are implemented in the Engine module and they will most likely never be called by a user.

### 5. Entity manager
It is a collection of Entities. We declare one as following.
#### Example:
```cpp 
auto entity_manager = make_unique<ECS::Entity_manager>();
```

### 6. Engine
It is the class that connects all the components.
#### Example:
```cpp
std::unique_ptr<ECS::Engine> engine = make_unique<ECS::Engine>(std::move(entity_manager));
```
