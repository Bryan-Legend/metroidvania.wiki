Each pickup, upgrade, ability, or inventory item will have an item type. Item types are referenced by a unique string Id.

All player and enemy abilities are defined in the item base. It defines each item type. Players and enemies can then be given items and/or have items equipped. Most enemies in the game are simply defined as a set of equipment.

## File Locations

The Item Base is found in a collection of .json files in the Items folder. There's currently a unity object called Item Base that maintains a list of item file names.

## Defining Item Types

The item types can reference prefabs, images, and audio clips from the Database. The Database is an in game Unity object that maintains a list of such things by ID. It serves a very similar purpose to Unity's Addressables system but is simpler.

Item types can run console commands, such as the OnFound property.

There is a JSON schema file that now provides mouse over Intellisense support for all available properties if you edit the .json files using Visual Studio or Visual Studio Code. This makes the editing so much easier since the documentation for the format is extracted directly from the code.

Items.json Example
```
  {
    "Id": "Ranged4",
    "Name": "Nexus Hole",
    "Description": "a ranged attack that obliterates foes",
    "Category": "Equipment",
    "Rank": 4,
    "Icon": "blue_01",
    "OnFound": "PlayerEnableRanged 3",
    "AnimationTrigger": "Shoot1",
    "Duration": 0.867,
    "CoolDown": 0.08,
    "AmmoUsage": 8,
    "Prefab": "Projectile 18 - White Orbs"
  },

  // movement
  {
    "Id": "DashHorizontal",
    "Name": "Hoth's Dash",
    "Description": "a fast dash left and right. Call upon Hoth's rage once while in the air to reach distances beyond your normal reach",
    "Category": "Equipment",
    "Icon": "red_25",
    "OnFound": "PlayerMovement.DashHorizontal true"
  },
```

## Using Item Types

You can use **Give**, **Remove**, **Equip** and **GiveAll** console commands to control the players inventory.

NPCs and enemies have an EquipmentSet behavior that is given a set of equipped item types.