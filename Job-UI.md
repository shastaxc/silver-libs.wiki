Some jobs have extra UI elements available that you can enable and customize. For GEO, there is a UI that can show everyone affected by your GEO/Indi spells, and their distance from it.

## Implementation

Ensure you have the silibs precast hook in your job lua. See the [Installation page](https://github.com/shastaxc/silver-libs/wiki/Installation) for more details.

### If Using Mote Libs

If the specified functions already exist, just put the silibs part inside of it in the appropriate spot. Please add the following:
```lua
function job_setup()
  silibs.enable_ui()
end
```

### If Using Selindrile Libs

If the specified functions already exist, just put the silibs part inside of it in the appropriate spot. Please add the following in your char_job_gear.lua file:
```lua
function user_job_setup()
  silibs.enable_ui()
end
```
