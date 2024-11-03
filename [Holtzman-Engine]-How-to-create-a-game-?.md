<div style="text-align:center">
  <img src="https://shmups.wiki/images/thumb/6/64/R-Type_Logo.png/500px-R-Type_Logo.png" width="400" alt="logo"/>
</div>

## Summary
- [Introduction](#introduction)
- [Challenges and Solutions](#challenges-and-solutions)
- [Example](#example)
- [Detailed Explanation of the JSON Script](#detailed-explanation-of-the-json-script)
- [Summary](#summary)

# **introduction**

**Why Use JSON for This Setup ?**<br>
The JSON is structured around a list of entities (entities). Each entity is composed of components that define its properties and behavior. The component-based architecture allows you to dynamically add or remove features from entities.

# **Challenges and Solutions**

**Flexibility in Game Design**<br>

Using JSON to define game entities and components provides significant flexibility. Game elements can be easily adjusted, added, or removed without modifying the core game engine or recompiling code. Designers and developers can tweak game data (like animations, health, and hitboxes) in a structured, human-readable format.

**Separation of Data and Logic**<br>

By defining game entities in JSON and using Lua scripts for behavior, we separate data from logic. This is a common practice in game development because it allows for modularity and easier debugging:

- **Data** (such as the positions, textures, animations) is defined in the JSON.

- **Logic** (like player movement, enemy behavior) is implemented in the Lua scripts that interact with the components in the JSON.

**Dynamically Creating Entities**<br>

The JSON format enables the game engine to dynamically create and manage entities at runtime. When the game starts, the engine reads the JSON file and uses the information to instantiate entities, set up their components, and link them to their respective C++ scripts. This makes it easier to scale the game by adding new entities or modifying existing ones without writing additional C++ code.

**Easy Collaboration**<br>

In a team, multiple people can work on different aspects of the game: <br>

- **Developers** write and optimize Lua scripts.

- **Designers** can modify the JSON file to adjust visual elements, animations, or game parameters (such as health or hitbox sizes) without needing to touch the codebase.

In summary, using JSON for defining game entities along with Lua scripts for behavior gives us a clean and modular approach to game development. It simplifies the process of adding and modifying game elements and keeps the codebase organized.

# **Example**

```
{
  "tag": "player",
  "staticObject": true,
  "CppScripts": [
    "MovePlayer",
    "AnimPlayer",
    "PlayerShoot"
  ],
  "components": {
    "Transform": {
      "position": [100, 100, 0],
      "scale": [2, 2, 0],
      "rotation": [0, 0, 0]
    },
    "NetworkData": {
      "id" : 0,
      "authority" : "client"
    },
    "Collider": {
      "size": [32, 16, 0],
      "offset": [0, 0, 0],
      "isTrigger": false,
      "layerMask": "enemy"
    },
    "Animator": {
      "animations": [
        {
          "name": "default",
          "speed": 1,
          "texture": "graphics/player/ship/idle.png",
          "frameCount": 1,
          "frameSize": [32, 16, 0],
          "loop": true
        },
        {
          "name": "down",
          "speed": 1,
          "texture": "graphics/player/ship/down.png",
          "frameCount": 1,
          "frameSize": [32, 16, 0],
          "loop": false
        },
        {
          "name": "up",
          "speed": 1,
          "texture": "graphics/player/ship/up.png",
          "frameCount": 1,
          "frameSize": [32, 16, 0],
          "loop": false
        }
      ]
    }
  }
}

```
# Detailed Explanation of the JSON Script

## General Structure
This JSON script defines an entity called **player**. It specifies various components and scripts that dictate its behavior and properties in the game. The entity is marked as a `staticObject`, which may indicate specific characteristics in the game engine.

## Script Details

### 1. Tag
```json
"tag": "player"
```
- Used to identify the entity in the game, for example, for filtering or specific interactions.

### 2. staticObject
```json
"staticObject": true
```
- This property indicates that the object is static under certain conditions, which could be variable depending on the game engine's context.

### 3. CPPScripts
```json
"CPPScripts": [
  "MovePlayer",
  "AnimPlayer",
  "PlayerShoot"
]
```
- List of scripts that will be executed to control the player's behavior.
  - **MovePlayer**: Handles the player's movement, including response to input commands.
  - **AnimPlayer**: Manages the player's animation, changing sprites or animations based on actions.
  - **PlayerShoot**: Controls the shooting action, including projectile logic and checking for ammunition or cooldowns.

### 4. Components

#### Transform
```json
"Transform": {
  "position": [100, 100, 0],
  "scale": [2, 2, 0],
  "rotation": [0, 0, 0]
}
```
- **position**: Initial coordinates of the entity in the 2D/3D game space.
- **scale**: Size of the entity. A factor of `[2, 2, 0]` doubles its original size on the X and Y axes.
- **rotation**: Initial orientation of the entity. Here, it is set to zero (no rotation).

#### NetworkData
```json
"NetworkData": {
  "id": 0,
  "authority": "client"
}
```
- **id**: Unique identifier for the entity, likely used for synchronization in a multiplayer context.
- **authority**: Specifies who controls the entity. Here, it is the **client**, suggesting local player control.

#### Collider
```json
"Collider": {
  "size": [32, 16, 0],
  "offset": [0, 0, 0],
  "isTrigger": false,
  "layerMask": "enemy"
}
```
- **size**: Dimensions of the collider for collision detection.
- **offset**: Offset from the entity's position to adjust the collider's placement.
- **isTrigger**: Indicates if the collider is a **trigger** (a detection zone without physical collision). Here, `false` means it is physical.
- **layerMask**: Defines which layer the collider interacts with, set to **enemy** here.

#### Animator
```json
"Animator": {
  "animations": [
    {
      "name": "default",
      "speed": 1,
      "texture": "graphics/player/ship/idle.png",
      "frameCount": 1,
      "frameSize": [32, 16, 0],
      "loop": true
    },
    {
      "name": "down",
      "speed": 1,
      "texture": "graphics/player/ship/down.png",
      "frameCount": 1,
      "frameSize": [32, 16, 0],
      "loop": false
    },
    {
      "name": "up",
      "speed": 1,
      "texture": "graphics/player/ship/up.png",
      "frameCount": 1,
      "frameSize": [32, 16, 0],
      "loop": false
    }
  ]
}
```
- **animations**: List of animations available for the player.
  - **name**: Name of the animation (e.g., `default`, `down`, `up`).
  - **speed**: Speed at which the animation plays.
  - **texture**: Path to the texture file used for the animation.
  - **frameCount**: Number of frames in the animation. Each animation here has a single frame.
  - **frameSize**: Size of each frame in the animation.
  - **loop**: Indicates whether the animation should loop or not.

## Summary
This JSON script configures a player entity in the game with scripts and components that handle movement, animation, shooting, and collision detection. This structure allows for a modular approach, making it easier to adjust and extend the entity's functionality without altering the game engine's source code.
```

