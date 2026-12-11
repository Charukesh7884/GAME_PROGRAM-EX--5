# GAME_PROGRAM – EXERCISE 05
## Player Ammo Collection and Bullet Count Increase

### 1. Aim
To implement an ammo collection mechanism in Unreal Engine where the player collects ammunition and the available bullet count increases.

### 2. Software Requirements
- Unreal Engine 5
- Blueprint Visual Scripting
- Player Character Blueprint
- Ammo Pickup Blueprint
- Bullet Blueprint

### 3. Concepts Used
- **Collision Detection:** Detects when the player touches the ammo.
- **Overlap Event:** Triggers ammo collection.
- **Variables:** Stores the available bullet count.
- **Blueprint:** Implements the ammo collection logic.
- **Destroy Actor:** Removes the collected ammo from the game world.

### 4. Procedure

1. Create an Ammo Pickup Blueprint.
2. Add a Static Mesh and Collision Component.
3. Open the Player Character Blueprint.
4. Create an integer variable named `BulletCount`.
5. Set an initial bullet count.
6. Use the `On Component Begin Overlap` event in the Ammo Blueprint.
7. Check whether the overlapping actor is the player.
8. Increase the player's `BulletCount` when ammo is collected.
9. Destroy the ammo pickup actor after collection.
10. Use the updated bullet count when spawning bullets.
11. Run the game and test the ammo collection mechanism.

### 5. Implementation

**Ammo Collection**

![Ammo Collection](https://github.com/user-attachments/assets/261bd304-e009-44c8-a659-62fc5faaa622)

### 6. Expected Output

- Ammo is available in the game environment.
- Player collects ammo by touching the pickup.
- The bullet count increases after collection.
- Collected ammo disappears from the game world.
- The player can use the additional ammunition for shooting.

### 7. Result

Thus, the player ammo collection mechanism was successfully implemented in Unreal Engine using Blueprint Visual Scripting, allowing the player to collect ammunition and increase the available bullet count.
