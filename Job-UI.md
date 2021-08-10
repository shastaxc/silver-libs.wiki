Some jobs have extra UI elements available that you can enable and customize. For GEO, there is a UI that can show everyone affected by your GEO/Indi spells, and their distance from it.

## Implementation

Ensure you have the silibs aftercast hook in your job lua. See the [Installation page](https://github.com/shastaxc/silver-libs/wiki/Installation) for more details.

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

### Configuration Options

**Toggle visibility.** You can hide/show the UI by setting up a keybind. Example keybind:
```lua
send_command('bind ^l gs c toggle ShowLuopanUi')
```

**Positioning.** You have the option to set the UI left/right alignment, x position, and y position. This can be done by including a config definition when enabling your function in the job lua. See example config for reference.

Example configuration:
```lua
silibs.enable_ui({
  geo_luopan={
    align_right=true,
    x=-250,
    y=75,
  }
})
```