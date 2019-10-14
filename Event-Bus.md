# Event Bus

An event bus has two components: events that get published and subscribers that listen for events.

### How to declare and use an EV_BUS::Event_bus
```cpp
#include "EV_BUS/EV_BUS.h"

EV_BUS::Event_bus event_bus;
```
**That's all!**

### 1. Events
Let's make an event for even numbers.
```cpp
class Even_number_event : public EV_BUS::Event
{
 public:
 int number;
 char *msg = {"This is an even number!"};

 Even_number_event(int _number) : number(_number) {};
};
```

### 2. Subscribers
Let's make a subscriber that handles all the Even_number_event-s.
```cpp
class Even_numbers_system
{
 public:
 Even_numbers_system()
 {
  event_bus.Subscribe(this,&Even_numbers_system::Do_something);
 }
 void Do_something(Even_number_event *ev)
 {
  printf("%d\n%s\n",ev->number,ev->msg); 
 }
}
```

### 3. Tying it all together
Let's write the main function that will publish the Even_number_event.
```cpp
int main()
{
 Even_number_system even_system;
 
 for(int i=0;i<100;i++)
     {
      if(i%2==0)
         {
          //The Publish function will delete the event after all the subscribers have been notified
          event_bus.Publish(new Even_number_event(i));
         }     
     }
 return 0;
}
```
