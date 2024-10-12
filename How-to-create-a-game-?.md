<div style="text-align:center">
  <img src="https://shmups.wiki/images/thumb/6/64/R-Type_Logo.png/500px-R-Type_Logo.png" width="400" alt="logo"/>
</div>

**Why Use JSON for This Setup ?**<br>
The JSON is structured around a list of entities (entities). Each entity is composed of components that define its properties and behavior. The component-based architecture allows you to dynamically add or remove features from entities.

# **Challenges and Solutions**

**Flexibility in Game Design**<br>

Using JSON to define game entities and components provides significant flexibility. Game elements can be easily adjusted, added, or removed without modifying the core game engine or recompiling code. Designers and developers can tweak game data (like animations, health, and hitboxes) in a structured, human-readable format.

**Separation of Data and Logic**<br>

By defining game entities in JSON and using C++ scripts for behavior, we separate data from logic. This is a common practice in game development because it allows for modularity and easier debugging:

- **Data** (such as the positions, textures, animations) is defined in the JSON.

- **Logic** (like player movement, enemy behavior) is implemented in the C++ scripts that interact with the components in the JSON.

**Dynamically Creating Entities**<br>

The JSON format enables the game engine to dynamically create and manage entities at runtime. When the game starts, the engine reads the JSON file and uses the information to instantiate entities, set up their components, and link them to their respective C++ scripts. This makes it easier to scale the game by adding new entities or modifying existing ones without writing additional C++ code.

**Easy Collaboration**<br>

In a team, multiple people can work on different aspects of the game: <br>

- **Developers** write and optimize C++ scripts.

- **Designers** can modify the JSON file to adjust visual elements, animations, or game parameters (such as health or hitbox sizes) without needing to touch the codebase.

In summary, using JSON for defining game entities along with C++ scripts for behavior gives us a clean and modular approach to game development. It simplifies the process of adding and modifying game elements and keeps the codebase organized.

# **Challenges and Solutions**

```
{
  "entities": [
    {
      "tag": "bullet",
      "staticObject": false,
      "components": {
        "Transform": { "position": [150, 100, 0] },
        "Hitbox": {
          "size": [16, 8],
          "offSet": [0, 0],
          "isEnemy": false
        },
        "Health": { "health": 1 },
        "Animator": [
          {
            "name": "default",
            "speed": 1,
            "texture": "assets/graphics/player/bullet.png",
            "frameCount": 1,
            "frameSize": [16, 8],
            "scale": [1, 1],
            "rotation": 0,
            "loop": true
          }
        ],
        "CppScripts": [
          "MoveBullet",
          "CollisionCheck"
        ]
      }
    },
    {
      "tag": "enemy",
      "staticObject": false,
      "components": {
        "Transform": { "position": [1200, 400, 0] },
        "Hitbox": {
          "size": [64, 64],
          "offSet": [0, 0],
          "isEnemy": true
        },
        "Health": { "health": 2 },
        "Animator": [
          {
            "name": "default",
            "speed": 1,
            "texture": "assets/graphics/enemy/enemy_idle.png",
            "frameCount": 2,
            "frameSize": [64, 64],
            "scale": [1, 1],
            "rotation": 0,
            "loop": true
          },
          {
            "name": "damaged",
            "speed": 1,
            "texture": "assets/graphics/enemy/enemy_damaged.png",
            "frameCount": 1,
            "frameSize": [64, 64],
            "scale": [1, 1],
            "rotation": 0,
            "loop": false
          }
        ],
        "CppScripts": [
          "MoveEnemy",
          "EnemyAttack"
        ]
      }
    },
    {
      "tag": "power_up",
      "staticObject": false,
      "components": {
        "Transform": { "position": [800, 200, 0] },
        "Hitbox": {
          "size": [32, 32],
          "offSet": [0, 0],
          "isEnemy": false
        },
        "Animator": [
          {
            "name": "default",
            "speed": 1,
            "texture": "assets/graphics/power_up/power_up_idle.png",
            "frameCount": 1,
            "frameSize": [32, 32],
            "scale": [1, 1],
            "rotation": 0,
            "loop": true
          }
        ],
        "CppScripts": [
          "PowerUpEffect"
        ]
      }
    }
  ]
}
```

## **Explanation of exemple Entities**<br>

**1. Entity "bullet"**<br>

Represents a bullet shot by the player.

**Main components"**:<br>

- **Transform**: Defines the initial position of the bullet.* 
- **Hitbox**: Defines the size and shape of the hitbox for collision detection.
- **Animator**: Describes the bullet animation, with a single frame.
- **CppScripts**: Contains two scripts:
    - MoveBullet: Handles the bullet movement.
    - CollisionCheck: Handles collision detection.

**2. Entity "enemy"**<br>

Represents an enemy in the game.

**Main components:"**:<br>

- **Transform**: Defines the enemy's position.* 
- **Hitbox**: Defines a hitbox for collisions with projectiles.
- **Animator**: Defines the enemy's health points.
- **Animator**: Defines two animations:
    - default: The normal state of the enemy.
    - damaged: The state when the enemy is hit.
- **CppScripts**: Handles two aspects of enemy behavior:
    - MoveEnemy: Controls the enemy's movement.
    - EnemyAttack: Manages the enemy's attack behavior.

**3. Entity "power_up"**<br>

Represents a power-up that the player can shoot.

**Main components"**:<br>

- **Transform**: Defines the initial position of the power-up. 
- **Hitbox**: Defines a small hitbox to detect when the player shoot.
- **Animator**: A static animation with a single frame to display the power-up.
- **CppScripts**: Contains the PowerUpEffect script, which applies the effect of the power-up when shoot by the player.

## **Summary**<br>

This example demonstrates how you can extend the game by adding additional entities like bullets, enemies, and power-ups while keeping the JSON structure simple and modular. The associated C++ scripts control movement, attacks, collisions, and power-up effects, providing a clean separation between game data (defined in JSON) and game logic (implemented in C++).