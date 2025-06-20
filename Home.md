# Template with explanation
```
{
  // door indexer. Put SDT on door to this zone
  "DimensionIndex": "Reality",
  "LayerType": "MainLayer",
  "LocalIndex": "Zone_1",
 
  // ADDED in 1.1.0: 
  // if set to non-empty string, then search for door added by plugin 'EOSExt_ExtraDoor'
  // and put SDT to it
  "FCDoorWorldEventObjectFilter": "", 

  "StateSettings": {
    // if the secdoor terminal is accessible when locked / unlocked 
    "LockedStateSetting": { 
      "AccessibleWhenLocked": false,
      "AccessibleWhenUnlocked": true
    },
     
    // acceptable value: "ALWAYS", "ON_UNLOCK", "ADDED_BY_WARDEN_EVENT"
    // For "ADDED_BY_WARDEN_EVENT": you'll have to add the command by the predefined warden event below. 
    "OverrideCommandAccessibility": "ALWAYS", 

    // acceptable value: // "Nothing", "AddOpenCommand", "OpenDoor" (for now this is prolly bugged)
    "OnPuzzleSolved": "AddOpenCommand" 
  },

  // terminal settings, mostly same to vanilla terminal setting data
  "TerminalSettings": {
    "LocalLogFiles": [],  // same as vanilla 
    "UniqueCommands": [], // same as vanilla
    "PasswordData": { // same as terminal password setup as in vanilla LevelLayoutDB
      "PasswordProtected": false,
      "Password": "",
      "PasswordHintText": "Password Required.",
      "GeneratePassword": true,
      "PasswordPartCount": 1,
      "ShowPasswordLength": false,
      "ShowPasswordPartPositions": true,
      "TerminalZoneSelectionDatas": [
        [
          {
            "DimensionIndex": "Reality", // NOTE: you can put password in other layer / dimension as well
            "LayerType": "MainLayer",
            "LocalIndex": "Zone_0",
            "SeedType": "SessionSeed", 
            "TerminalIndex": 0,
            "StaticSeed": 0
          }
        ]
      ]
    }  
  }
},
```

# Predefined warden event for adding open-door command on SDT
```
{
  "Trigger": 0,
  "Type": 1000, // event type

  // SDT is indexed by the same means as in finding door in SDT config file:
  // Either by zone index, or by ExtraDoor name (FCDoorWorldEventObjectFilter)

  // Door indexer (for regular door)
  "DimensionIndex": 0,
  "Layer": 0,
  "LocalIndex": 1,

  // ADDED in 1.1.1
  // ExtraDoor name ('FCDoorWorldEventObjectFilter' in your config)
  "WorldEventObjectFilter": "EXTRA_DOOR_WEFILTER", 
  "Delay": 0.0
}
```

# Additional things to note:
- `SDT` could be setup as uplink terminal as well (with aid of `ExtraObjectiveSetup`)
- Reactor codes, terminal passwords could also be put on SDT as well (iirc.)
- You can only put `SDT` on regular sec-door. Putting `SDT` on Apex, Bulkhead door won't work.