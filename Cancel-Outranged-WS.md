Cancels the WS command from being sent to the game if you are out of range. Normally, executing a WS when out of range results in losing your TP without actually performing the WS. This is a blocker that will prevent the action from going through and prevent gear swapping.

## Implementation

### If Using Mote Libs

Ensure you have the silibs precast hook in your job lua. See the [Installation page](https://github.com/shastaxc/silver-libs/wiki/Installation) for more details.

If the specified functions already exist, just put the silibs part inside of it in the appropriate spot. Please add the following:
```lua
function job_setup()
  silibs.enable_cancel_outranged_ws()
end
```

### If Using Selindrile Libs

Ensure you have the silibs precast hook in your job lua. See the "Installing SilverLibs" section above for more details.

If the specified functions already exist, just put the silibs part inside of it in the appropriate spot. Please add the following in your char_job_gear.lua file:
```lua
function user_job_setup()
  silibs.enable_cancel_outranged_ws()
end
```
