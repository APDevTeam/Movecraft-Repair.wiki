# About Movecraft-Repair

Movecraft-Repair allows you to save your craft as a schematic, to later repair a ship using resources stored in craft chests (With an optional /bal cost per block). This is done through creating a `Repair:` sign on each ship, and picking a filename for each ship.

# How to use
## Save your craft
Put a sign on your craft with `Repair:` on the first line and pick a filename for the second line:

```
Repair:
GodsDeadsShip1


```

Then, in order follow these steps:

1. Pilot your craft
2. Select your "repair tool" by default this is a `firework_rocket`, you can change this in the [config.yml](https://github.com/APDevTeam/Movecraft-Repair/blob/main/src/main/resources/config.yml#L70).
3. **Double left click** the repair tool on your Repair sign.
4. This should give you a message in chat that your craft has been saved.

This will create a schematic of the craft in `/plugins/Movecraft-Repair/RepairStates/{playerUUID}/{filename}.schem`

Your craft is backed up!

## Stock your craft!

Make sure you have replacement parts for your craft file stored in chests on the craft, these blocks will be used to repair the craft.

## Repair craft

With your damaged craft piloted, right click the repair sign, this will tell you the cost of repairs and if you have enough materials to perform the repair, if you do, you can **double right click** the repair sign to begin the repair.

