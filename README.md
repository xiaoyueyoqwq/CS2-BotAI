# CS2-BotAI
Improves the build in bots' default AI.<br>
<br>
Keeps them from running with a knife or nade.<br>
Keeps them from switching to their knives when in flames.<br>
Keeps them from switching to their knives when escaping from bomb.<br>
Keeps them from rushing to enemy spawn as their first goal.<br>
Keeps them from stopping after the bomb is planted.<br>
Allows them to flick with sniper rifles and spray at all ranges.<br>
Improves their movement comprehensively, especially in dodging and peeking.<br>
Enhances bots' awareness of their surroundings.<br>
Improved bomb-related logic.<br>
<br>
Built and testing with<br>
cs# 1.0.380<br>
# Installation
1. Download the latest BotAI.zip from [Releases](https://github.com/ed0ard/CS2-BotAI/releases)

2. Extract the folder and upload it to `game/csgo/addons/counterstrikesharp/plugins` on your server

3. Restart your server

## Fork module toggles

This fork restores module-level patch toggles. Create or edit
`game/csgo/addons/counterstrikesharp/configs/plugins/BotAI/BotAI.json`:

```json
{
  "ConfigVersion": 2,
  "Modules": {
    "Awareness": false,
    "BombInfo": false,
    "CombatForce": false,
    "Movement": true,
    "VisionAttention": true,
    "BombBehavior": true,
    "StateMachine": true
  },
  "DisabledPatches": []
}
```

- `Awareness`: superhuman perception and global hearing.
- `BombInfo`: global C4 pickup/beep/site knowledge.
- `CombatForce`: forced firing, spraying, aggressive reload behavior and fixed dodge outcomes.
- `Movement`, `VisionAttention`, `BombBehavior`, `StateMachine`: movement, attention, bomb logic, and state-machine fixes.

`DisabledPatches` can list individual patch names to skip in addition to the
module switches. Memory patches are applied only when the plugin loads; restart
or reload the plugin after changing the config.
