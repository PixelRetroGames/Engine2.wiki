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
 Test()
 {
  mask.Add_component<Position>();
  mask.Add_component<Movable>();
  mask.Add_component<AI>();
 }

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
};
```

## Extra
The following objects are implemented in the Engine module and they will most likely never be called by a user.

### 4. Entity manager
It is a collection of Entities. We declare one as following.
#### Example:
```cpp 
auto entity_manager=make_unique<ECS::Entity_manager>();
```

### 5. Engine
It is the class that connects all the components.
