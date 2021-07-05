This feature fixes the way Mote and Selindrile's libraries handle Treasure Hunter. Specifically, this adds the functionality for the "TreasureHunter" set to be used when attacking an enemy without engaging.

### How is this different from Mote-TreasureHunter or Sel-TreasureHunter?

The base functionality of the Mote/Selindrile library has a problem in that it will only equip your TH set if you have engaged the enemy first (by drawing your weapon), but it will still erroneously mark it as tagged with TH if you hit the enemy without engaging. This means that if you tag it with something (like Flash) without engaging, and then engage it, it won't use your TH set either on the Flash nor any time afterward because it thinks you applied TH already (which you didn't). SilverLibs's TH Fix feature corrects this behavior.

## Implementation

Ensure you have the silibs post_precast and post_midcast hooks in your job lua. See the [Installation page](https://github.com/shastaxc/silver-libs/wiki/Installation) for more details.

Must have a set named `sets.TreasureHunter`. This does not need to be a complete set, as it will be overlaid on top of your normal sets for whatever action you use against an enemy (only if you have TH mode turned on).

Set up a keybind for turning TH mode on and off. This can be done with a command such as:
```lua
  send_command('bind ^` gs c cycle treasuremode')
```
Keybind commands are usually defined in the `job_setup` function in Mote Lib, or in the `user_job_setup` function in Selindrile's Lib.

### If Using Mote Libs

If the specified functions already exist, just put the silibs part inside of it in the appropriate spot. Please add the following:
```lua
function job_setup()
  silibs.enable_th_fix()
end
```

Make sure the `Mote-TreasureHunter` library is imported somewhere in your job lua. This can be done with the following line of code, usually in your `job_setup` function: `include('Mote-TreasureHunter')`.

Must remove the function `th_action_check` from your job file if it is there. Optionally, you can remove any references of `info.default_ja_ids` and `info.default_u_ja_ids` from your job file since they will do nothing now.

### If Using Selindrile Libs

If the specified functions already exist, just put the silibs part inside of it in the appropriate spot. Please add the following in your char_job_gear.lua file:
```lua
function user_job_setup()
  silibs.enable_th_fix()
end
```

Must remove the function `th_action_check` from your char_job_gear.lua file if it is there. Optionally, you can remove any references of `info.th_ma_ids`, `info.th_ws_ids`, `info.th_ja_ids`, and `info.th_u_ja_ids` from your job file since they will do nothing now.
