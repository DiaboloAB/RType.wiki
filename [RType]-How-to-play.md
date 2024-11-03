<div style="text-align:center">
  <img src="https://shmups.wiki/images/thumb/6/64/R-Type_Logo.png/500px-R-Type_Logo.png" width="400" alt="logo"/>
</div>

# How to play
# Summary
  - [Game description](#game-description)
  - [Controls](#controls)
  - [Bestiary](#bestiary)
  - [Combat Mechanics](#combat-mechanics)
  - [Settings](#settings)

# Game description

R-Type is a classic horizontal shoot-’em-up where you control a combat spaceship navigating through levels that scroll from right to left at a steady pace. As you progress, you'll encounter various types of enemies and can collect power-ups to enhance your firepower and abilities.

For a better idea of the gameplay, check out this video of the first level: [R-Type Level 1 Gameplay](https://youtu.be/pVWtI0426mU).


Here’s a polished version:

---

# Launch a Game

Upon launching the game, you'll arrive at the main menu, where you can choose from several options:

**Launch client**
```bash
# Linux
./r-type_client

# Windows
.\r-type_client.exe
```
**Main menu options**
![Main Menu](https://github.com/user-attachments/assets/08b7524e-4605-4396-bffc-7f5052edc845)

Here’s how to start a game.

## Singleplayer

To start a singleplayer game, first launch a local server:

```bash
# Linux
./r-type_server

# Windows
.\r-type_server.exe
```

> **Note:** The server is set to run locally, listening on port 8581 by default.

Once the server is running, click on the `connect` button in the main menu:<br>
![Connect Button](https://github.com/user-attachments/assets/a51e3332-4464-4b8a-8dbb-c69362b78217)

You should then see the status `connected` appear on the screen:<br>
![Connected Status](https://github.com/user-attachments/assets/fb9b6c4b-c2f6-4f91-a4f2-c054322315be)

Once connected you have to create a lobby using the `Find Game` button:<br>
![image](https://github.com/user-attachments/assets/1ab7da2f-4406-457a-8223-dcf6c8f56065)
> **Note:** `Find Game` create automatically a lobby for the player since no one already exist.

Now you juste have to press `[S]` key on your keyboard to launch the game.

## Multiplayer

As for the single player, you have to run a server specifying your host & port:

```bash
# Linux
./r-type_server -H [HOST] -p [PORT]

# Windows
.\r-type_server.exe -H [HOST] -p [PORT]

# Example

./r-type_server -H 10.10.11.12 -p 8585
```

On the client you have to specify host and port of the server before clicking on `connect` button:

![image](https://github.com/user-attachments/assets/f8279b93-1f55-491b-a71d-cd0b9f0cd932)

Once connected you have to create a lobby using the `Find Game` button:<br>
![image](https://github.com/user-attachments/assets/1ab7da2f-4406-457a-8223-dcf6c8f56065)
> **Note:** Since the first client create a room, other client doing this process on the same server will join the first client room as long as there is an empty slot to join. Else they will create a new room.

Now you juste have to press `[S]` key on your keyboard to launch the game.

> **Note:** Join based on room code will be added in the next release.

# Controls

> **Note** : These are the default keys, each key is modifiable into the [game settings](#settings).

### Movements

- Up:    arrow-up
- Down:  arrow-down
- Right: arrow-right
- Left:  arrow-down

### Fire shots

- Classic shot: space-bar  
- Charged shot: old space-bar

# Bestiary

In game you will encounter multiple types of enemies, you can shoot them down with your laser.
In this 1.0 version of the project, there is 3 main types of enemies.

### Spawner

![image](https://github.com/user-attachments/assets/18b9ba37-459e-493a-9f5f-67424086becb)

> #### Specs
> - **HP**: 3
> - **Action**: Spawn other ennemies.


### Flying ship

![image](https://github.com/user-attachments/assets/0bb9de1b-9c94-498c-bf24-444fd0cc41dc)

> #### Specs
> - **HP**: 1
> - **Action**: Move in a predetermined pattern when shooting at the player.

### Turret

![image](https://github.com/user-attachments/assets/5a50fc66-9426-4f67-9ba6-39202905c8c3)

> #### Specs
> - **HP**: 1
> - **Action**: Shoot at the player without moving.


# Combat Mechanics

### Collides

The collide system is pretty straightforward, each entity has a health value, when two entities collide the entity with the most health will lose health equal to the total health of the weaker entity and the entity with the least health will have it's health set to 0 and will thus cease to exist.
Here is a graphical example with a player having the same amount of hp as a [flying ship](#flying-ship):

Before hitting an ennemy:<br>
![image](https://github.com/user-attachments/assets/4a2f1789-b843-4def-bfd1-532f63abb8c9)


After hitting it:<br>
![image](https://github.com/user-attachments/assets/b71e423d-5dc7-4bac-91e4-f3ac521bafa2)

### Charged laser
As a simple laser shot only deals 1 damage to enemies, it can be very tough to kill an enemy with a large amount of health.
To handle this, the player has the ability to shoot charged shots.<br>
By holding the shoot key, the player will initiate an animation to load their shot.<br>
 
![image](https://github.com/user-attachments/assets/7ac21778-dd4b-4b50-ad18-5f6614f9494c)
<br>*Player animation of charging a shot*

<br>Once fully charged, the shot remains charged until the shoot key is released.

![image](https://github.com/user-attachments/assets/76cda78e-c553-40a5-9731-e6c8a8bf61d5)
<br>*Fully charged shot*

<br>The charge can be interrupted by releasing the key before the shot is fully charged, but this will result in a less powerful attack.

![image](https://github.com/user-attachments/assets/5449b4af-b070-45aa-8fe4-1f528526d08b)
<br>*Interrupted charge*

![image](https://github.com/user-attachments/assets/5952993d-42ea-4ad5-b989-b6a7cb24ddc4)
<br>*Fully charged shot*

### Power-Up

> **Note:** This feature will be available in the next release.

# Settings

Jumping into the settings guide, you can adjust multiples settings like:
- Volume:<br>
![image](https://github.com/user-attachments/assets/21cd97a7-9bfd-47d9-8cc2-f8184459b268)

- Full screen:<br>
![image](https://github.com/user-attachments/assets/b8763cdb-3e21-45d8-b8c4-86e98402c995)

> **Note:** More settings will be available in the next release.

---

Previous page: [Build & Run the Project](https://github.com/DiaboloAB/RType/wiki/%5BRType%5D-Build-&-Run)<br>
Next page: [Accessibility in RType](https://github.com/DiaboloAB/RType/wiki/%5BRType%5D-Accessibility)
