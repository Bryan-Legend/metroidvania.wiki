The Item Base is found in the Items.json file and it defines item types. Each pickup, upgrade, ability, or inventory item will have an item type. Editing the .json file should update in real time. The item types can reference prefabs, images, and audio clips from the Database. Item types can run console commands, such as the OnFound property.

There is a JSON schema file that now provides mouse over Intellisense support for all available properties if you edit the .json files using Visual Studio or Visual Studio Code. This makes the editing so much easier since the documentation for the format is extracted directly from the code.

You can use give, remove, equip and giveall console commands to control the players inventory.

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