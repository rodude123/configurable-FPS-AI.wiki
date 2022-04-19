# Getting Started

To begin using the system you need to get your game/project ready. 

## Example setup

- Have a basic FPS game with basic shooting capabilities already set up.

- Install the package using the guide shown on the Main page.

- Create an empty game object and add the `Enemy Manager` script to it which is located under `FPS AI System/Enemy Manager`.![Enemey Manager Script on the empty game object](https://user-images.githubusercontent.com/10896262/161183433-d4e244ee-4e12-4bab-9499-db56d2e4c267.png)

- For the script in the inspector check spawn mode. (This should make all the options available)
  
  ![check spawn mode](https://user-images.githubusercontent.com/10896262/161183535-6e2ea0a8-0bb9-4a3c-b5f7-9d574a74a293.png)

- Then drag and drop the prefabs of enemies that will be instantiated and drag and drop the spawn points where the enemies will be spawned under.
  
  ![fully configured enemy manager script](https://user-images.githubusercontent.com/10896262/161183775-502026f8-c0e3-4168-bf55-b1caa57cea40.png)

- Configure the rest of the options such as whether the game is round-based, and attach the player controller. For more information on what each option does, take a look at the Enemy Manager page

- Player controller should implement FPS Player and FPS Player only. Make sure to implement the methods `TakeDamage()` and `Shoot()`.
  
  ```csharp
  use System;
  use Player;
  use UnityEngine;
  
  namespace Character
  {
      public class CharacterController : FPSPlayer
      {
          void Start()
          {
              // runs at the beginning of the game
          }
  
          void Update()
          {
              // runs every frame
          }        
  
          public override void TakeDamage(float damage)
          {
              // allow the enemy to hit the player so
              // the player can "take damage"
          }
  
          public override void Shoot()
          {
              /* sudo code
  
              if (object hit is enemy)
              {
                  hit.transform.GetComponent<Enemy.Enemy>().TakeDamage(num);                
              }
  
              */
          }
      }
  }
  ```
  
  When implementing Shoot remember to call the Take Damage method in the Enemy script

- Create an Enemy prefab with a model and its animator controller. Here is an example animator controller:

![Animator controller example](https://user-images.githubusercontent.com/10896262/162582719-f178a6d7-46c9-4fe8-a7dd-120ae76d2c80.png)

- For each enemy add the Enemy AI script which is located under `FPS AI System/Enemy AI` and chose their health. 
  
  ![Enemey script added to a sample prefab](https://user-images.githubusercontent.com/10896262/161185021-350d2794-8b79-4ba3-9f73-4522ebc02959.png)

- In the project view create a `Zombie AI Configuration` asset which is located under `Create/FPS AI System/Zombie AI Configuration` Configure this to how the enemy should work. For more information on what each option does, take a look at the Zombie AI Configuration page
  
  ![Zombie AI configuration created and fully configured](https://user-images.githubusercontent.com/10896262/161186565-6e0e9e8a-2ca9-4e5d-8f4a-c89a33c1b32d.png)

- Attach the configuration to the Enemy AI script.
  
![configuration attached](https://user-images.githubusercontent.com/10896262/162582787-cd21b028-ac18-4f4e-abba-a2e8edf74926.png)

- Remember to bake the navmesh which is located under Window > AI > Navigation. For more information [click here](https://docs.unity3d.com/Manual/nav-BuildingNavMesh.html). Click the play button and if everything is configured and there are no errors, it should play.


