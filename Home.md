# Game Engine
The main objective of this project is to deliver a set of simplified tools to the developer in order to be more productive when programming games. It should be easy to change the libraries behind the engine (SDL2 at the moment, planned to work with SFML,OGL+SDL2) and easy to port to other OS.
## Modules:
### 1. Entity Component System
This makes the engine data oriented and is a great way for separating data from behaivour.

[Read more on wikipedia](https://en.wikipedia.org/wiki/Entity_component_system)
### 2. Event Bus
The Event Bus pattern is extremely helpful in game development because it ties nicely all the events that occur in a game: everything from a keypress to a boss dying and dropping loot.

[Read more here](https://medium.com/elixirlabs/event-bus-implementation-s-d2854a9fafd5)

### 3. Logs
A custom logging library that can work both live and offline. The live version is logging right away with no delay, but it will slow the rest of the program down. The offline version is multithreaded and uses a timer to log with a set delay, the logs not real-time but it has almost 0 impact on the overall complexity.