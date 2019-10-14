# Resource Manager
The Resource Manager deals with all the resources used in the game.

## How to use the Resource Manager
Let's say we have an Image class in the IMG namespace. We have IMG::Load(char *filename) **(this will return an IMG::Image object)** and IMG::Destroy().
Also we will have a similar Music class.
```cpp
#include "RES_MANAGER/RES_MANAGER.h"

int main()
{
 //Let's make a Centralized Resource Manager
 RES_MANAGER::Centralized_resource_manager res_mng;

 //Now we will add a Resource Manager for IMG::Image
 res_mng.Set<IMG::Image>(IMG::Load,IMG::Destroy);
 
 //Let's load an image
 IMG::Image *img1 = res_mng.Get<IMG::Image>("danny_devito.png");
 //Make it double
 IMG::Image *img2 = res_mng.Get<IMG::Image>("danny_devito.png");
 
 //Make a Resource Manager for music
 res_mng.Set<MUS::Music>(MUS::Load,MUS::Destroy);

 //Load music
 MUS::Music *mus1 = res_mng.Get<MUS::Music>("hit_or_miss.mp3");

 //Destroy loaded resources that are no longer needed

 //This won't call IMG::Destroy(img1) because "danny_devito.png" is still used by img2
 res_mng.Destroy(img1);
 //This will call MUS::Destroy(mus1)
 res_mng.Destroy(mus1);
 //Ultimately, IMG::Destroy(img2) will be called and "danny_devito.png" will be freed
 res_mng.Destroy(img2);

 //This would have destroyed all the images, but we already destroyed them manually
 res_mng.Clear<IMG::Image>();
}
```