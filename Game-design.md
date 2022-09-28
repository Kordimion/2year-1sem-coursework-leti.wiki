This section describes how a game should be designed. 

Specific numbers define the meta, which is volatile. 

This document should be permanent and used as a guideline in development.

## Unit - playable character created in base
Unit classes:
1. **Warrior:** 
- close range fighter
- can wear heavy armor & shields
- high damage
- has these types:
    1. swordsman - splash damage
    2. spearman - armor piercing
2. **Ranger:**
- long range fighter
- low damage
- has these types:
    1. slinger - low cost & recharge 2 turns.
    2. archer - high cost & increased damage&range while in tower.
3. **Worker:**
- ineffective for combat
- can do extra stuff
- has these types
    1. miner - can occupy gold mines. By default you have one working in mine close to your base.
    2. farmer - Gives food to the city by growing crops on soil.

## Game Field - rectangular field where units are placed.


## Land - type of empty tile of a field
1. grass - can be modified by farmer to create soil. Modification takes ~2 turns
2. soil - processed land by farmer for growing crops. friendly unit speed cut in half. Enemy/neutral units turn soil into grass
3. forest - can be modified by farmer to create grass. Modification takes ~4 turns. Ranged units range cut in half.

## Map objects - items on tiles for units to interact with
1. Tower - can be placed/found on grass/forest landscapes. Friendly units can go inside. Rangers can protect it while inside with increased range of attack. Enemies can break in if they deal enough damage to the door of the tower
2. Gold Mines - can be found on grass/forest landscapes. Miners can produce gold while they work here. 
3. Pit - can be found on grass/soil/forest landscapes. Rangers in pit have 1 range, melee units can attack only units in pit. moving out of pit takes 3 turns.
4. Relic - a huge diamond, if brought to base - guarantees win. Should be carried by unit. Interacting with relic takes it
5. Stone Barricade - a non-passable, attackable object. If miner interacts with it, it is destroyed

6. Base - the most important neutral object. It is also a tower.
    - Base can create units for gold if you have enough food. 1 unit created in 2 turns.
    - If you have not enough food for your units, you will lose them over time until you have enough food.
    - has stats:
        - health
        - resources (food/gold)

## Unit movement rules:
- Units can move only horizontally/vertically. Diagonal movement is not allowed.
- 1 turn unit can move only X speed tiles. if speed is less than 1, unit can move out of this tile in 1/x speed turns.

## User interaction rules:

- Only 1 thing can be selected at a time
- Selected thing is indicated by blinking of the selected item (character)
- you can select base by a separate hotkey
- You should see when base is inactive
- you can iterate over inactive and active units using 2 different hotkeys
- Every available action should be displayed on screen. No hotkey memorization!!!

## EXTRA
- Multiple players should be able to play the game
- Turn order should be configurable in rules
- Win condition should be configurable in rules (Relic acquisition / base destruction / money amount)
- Starting conditions should be configurable in rules
- User should be able to start a new game
- User should be able to save/load the program
- Logging (file/console) should be implemented