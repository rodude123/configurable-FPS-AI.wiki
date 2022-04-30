# Enemy Manager

## Player (FPS Player)

![player script](https://user-images.githubusercontent.com/10896262/161284346-40e72cca-e647-42d9-93ee-225ed09720d0.png)

Attach the player character script to this field for the enemies to recognise the player. Make sure the player character script implements FPS Player. For example: 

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

## Spawn Mode

![spawn mode](https://user-images.githubusercontent.com/10896262/162171241-42e2d2cd-d51c-44b2-bf8a-df36ec5b557c.png)

Ticking this checkbox allows the game to go into spawn mode and enables the other options.

## Enemies to Spawn

![enemies to spawn](https://user-images.githubusercontent.com/10896262/162578406-dd48fd88-ee39-445f-95c0-8693e462b314.png)

Enemy prefabs can be dragged on to this and so this list can be populated. This works like any unity public serialized array/list. These prefabs are the game objects that get randomly chosen and get instantiated in the game.

## Spawn Points

![spawn points](https://user-images.githubusercontent.com/10896262/162578566-5ab6eeeb-2412-4301-acc7-01633f68c08d.png)

Spawn points that are placed in the scene are what the `Enemy Manager` script will use to spawn enemies under.

Spawn System 

![spawn system](https://user-images.githubusercontent.com/10896262/162578695-bb3abe60-7316-4251-abe0-de558b626888.png)

There are 2 options in the dropdown box:

- Round based

- Continuous

### Round Based

This option spawns a set number of enemies per round for a set number of rounds that can be configured. A UI can also be enabled at the beginning to show the start of the game and a simple round counter.

### Continuous

This option continuously spawns enemies. 

## Number of Rounds

![number of rounds](https://user-images.githubusercontent.com/10896262/162580307-2ccec0c5-c39a-40da-afd3-b12178f08230.png)

This is the number of rounds for the game. This option becomes available when Round based is selected.

## Enemies Per Round

![enemies per round](https://user-images.githubusercontent.com/10896262/162580340-b87d23ed-faa4-433b-a8b8-99e45f2feabf.png)

This is the number of enemies to be spawned per round. This option becomes available when Round based is selected.

## Enemies Maintained Per Round

![enemies maintained per round](https://user-images.githubusercontent.com/10896262/166121899-47bce0a1-05cf-4f6f-ba44-7c25bb49eb6f.png)

This is the number of enemies maintained per round so how many enemies should be in your scene at one time.

## Increase Enemies Per Round

![image](https://user-images.githubusercontent.com/10896262/166122090-be672c2c-c024-4c46-a644-33f496ba03af.png)

This option becomes available when Round based is selected. Selecting this option allows the ability to increase the number of enemies generated in a round by a certain number. 

### Number to Increase Per Round

![image](https://user-images.githubusercontent.com/10896262/166124113-aca7b0b2-5ed4-4532-bf55-0c34d4d46c98.png)

The number of enemies to increase by per round. For example if 5 was chosen and `Enemies Per Round` is 10 then it would be as follows, Round 1 = 10, Round 2 = 15, Round 3 = 20 ...

## Use Time

![use time](https://user-images.githubusercontent.com/10896262/162582889-41cde127-d353-4292-b0e4-8907245d55d9.png)

This option becomes available when Round based is selected. Selecting these options allows the ability to pause between rounds.

### Time Between Rounds in Seconds

![image](https://user-images.githubusercontent.com/10896262/166124082-db451bdb-237a-4dd5-8e30-62c247057e95.png)

A set number of seconds can be defined to give a gap between rounds

## Enable UI

![enable ui](https://user-images.githubusercontent.com/10896262/162580921-b56b358e-2d90-4bc4-98d6-a0ce079cafaa.png)

Selecting these options gives the game a UI with a round counter on the top left and a game countdown at the beginning

### Canvas UI

![canvas ui](https://user-images.githubusercontent.com/10896262/162580982-1d7b925c-c4c3-4c40-a1a9-60e8810df7c9.png)

A canvas game object can be dragged onto this so that the enemy manager can use this as an option

### Text Colour

![text colour](https://user-images.githubusercontent.com/10896262/162581062-98d229f8-a41f-4e06-afe0-48088a2df5b3.png)

Text colour for the UI can be chosen here. When it is clicked a standard unity colour picker is shown and colour can be chosen
