# GAME_PROGRAM – EXERCISE 05
## Player Ammo Collection and Bullet Count Increase

###  Aim
To implement an ammo collection mechanism in Unreal Engine where the player collects ammunition and the available bullet count increases.

###  Software Requirements
- Unreal Engine 5
- Blueprint Visual Scripting
- Player Character Blueprint
- Ammo Pickup Blueprint
- Bullet Blueprint

### Concepts Used
- **Collision Detection:** Detects when the player touches the ammo.
- **Overlap Event:** Triggers ammo collection.
- **Variables:** Stores the available bullet count.
- **Blueprint:** Implements the ammo collection logic.
- **Destroy Actor:** Removes the collected ammo from the game world.

### Procedure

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

### Output

**Ammo Collection**

![Ammo Collection](https://github.com/user-attachments/assets/261bd304-e009-44c8-a659-62fc5faaa622)

### Result

Thus, the player ammo collection mechanism was successfully implemented in Unreal Engine using Blueprint Visual Scripting, allowing the player to collect ammunition and increase the available bullet count.
