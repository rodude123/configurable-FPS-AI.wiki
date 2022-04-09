# Zombie AI Configuration

## Creating a Configuration

A configuration can be created by right clicking in the project view or under the Assets menu. The configuration option is located under: 

```
Create ----->|
|            |
|            |
|            FPS AI System ----->|
|            |                   |
|            |                   |
|            |                   Zombie AI configuration
|            |
|            |
|            |
|            Folder
|            |
|            |
|            |
|            C# Script
|            |
|            |
|            |
|           ...
Open Containing Folder
|
|
|
Open
|
|
|
Delete
...
```

## Walk Paramater Name

![walk paramater name](https://user-images.githubusercontent.com/10896262/162581919-3dbbf39e-15ec-4680-b17d-7788e41dae48.png)

The name of the paramater which is used to transfer between idle and walk states in the animator controller.

## Attack Paramater Name

![attack paramater name](https://user-images.githubusercontent.com/10896262/162582003-855ac5c2-cf5d-4746-8bb5-99174799c9b4.png)

The name of the paramater which is used to transfer between walk and attack states in the animator controller.

## Attack Range

![attack range](https://user-images.githubusercontent.com/10896262/162583280-ad93b91f-f012-46e9-9e11-c2d08ecc4e2f.png)

The attack range of the enemy which can either by typed or changed by the slider. The minimum is 0.1 and the max is 20.

## Damage

![damage dealt to the player](https://user-images.githubusercontent.com/10896262/162582110-3188a737-8c89-4f2f-af44-b69edef5e4da.png)

The damage dealt to the player i.e. the number of health points to deduct from the player health. This can be changed by the slider or typed. The minimum is 0.1 and the max is 20.

## Attack Delay

![attack delay in seconds](https://user-images.githubusercontent.com/10896262/162582241-b9211cfb-4e10-4064-8a64-9cc4db914789.png)

The delay in seconds between attacks i.e. how fast they can attack again after the previous attack. This can be changed by the slider or typed. The minimum is 1 and the max is 20.

## Die Paramater Name

![die paramater name](https://user-images.githubusercontent.com/10896262/162582337-7d576520-ee64-4e6b-8c7f-c101102908ee.png)

The name of the paramater which is used to transfer between walk and die states and walk and attack and die states in the animator controller.
