Integrates the HasteInfo addon. You must already have HasteInfo installed. See this link for details about what it does and how to install it https://github.com/shastaxc/HasteInfo

## Implementation

See the [Installation page](https://github.com/shastaxc/silver-libs/wiki/Installation) for details on first steps if you have not yet installed SilverLibs into your job lua. To implement this specific feature:

### If Using Mote Libs

If the specified functions already exist, just put the silibs part inside of it in the appropriate spot. Please add the following:
```lua
function job_setup()
  silibs.enable_haste_info()
end
```

### If Using Selindrile Libs

If the specified functions already exist, just put the silibs part inside of it in the appropriate spot. Please add the following in your char_job_gear.lua file:
```lua
function user_job_setup()
  silibs.enable_custom_roll_text()
  state.LuzafRing = M(true, "Luzaf's Ring")
  send_command('bind @` gs c toggle LuzafRing')
end
```

You can optionally hide other player's rolls performed on you by setting "true" in the enabling function like this:
```lua
  silibs.enable_custom_roll_text(true)
```

## Defining Engaged Sets

By default, SilverLibs sets your `state.CombatForm` variable to one of several possible options depending on how much dual wield is needed. The amount of DW you need is pulled from the `silibs.dw_needed` variable. (Note: Never modify the `silibs.dw_needed` variable or this feature may not work at all. Use silibs.get_dual_wield_needed() if you need to use the value for anything.)

The default DW ranges and the corresponding tier names / set names are optimized for /NIN, defined as follows:

| DW Needed | Tier Name | Description |
| --------- | --------- | ----------- |
|    -1     | --------- | You do not have access to any Dual Wield traits. |
|     0     | --------- | You have access to DW but are already attack speed capped. |
|   1 - 11  | LowDW     | You should use a set with near 11 DW in it. |
|  11 - 18  | MidDW     | You should use a set with near 18 DW in it. |
|  19 - 31  | HighDW    | You should use a set with near 31 DW in it. |
|  32 - 42  | SuperDW   | You should use a set with near 42 DW in it. |
|    42+    | MaxDW     | You should use a set with 50-60 DW in it. |

Using this default behavior, your engaged sets would have the following names:
```lua
  sets.engaged = {} -- This set should have 0 DW in it.
  sets.engaged.LowDW = {}
  sets.engaged.MidDW = {}
  sets.engaged.HighDW = {}
  sets.engaged.SuperDW = {}
  sets.engaged.MaxDW = {}
```

## Customizing the Combat Forms

**This is advanced, and you probably don't want to do this.**

You have the option to customize this the Combat Forms updating function if you wish. To do so, you can pass a function into the enabling function in order to overwrite SilverLibs's default combat form updating function. You should only need to do this if you are currently using the `state.CombatForm` field for something other than dual wield, or if you'd like to customize the names of the combat forms, or to change the dual wield breakpoints for each tier. Here's an example of a custom `update_combat_form` function for someone who only wants to deal with a single DW set instead of one for multiple tiers:
```lua
function update_combat_form()
  if silibs.dw_needed >= 0 then
    state.CombatForm:set('DW')
  else
    state.CombatForm:reset()
  end
end
```

And you would pass this into the enabling function like this:
```lua
function job_setup()
  silibs.enable_haste_info(update_combat_form)
end
```
Or this would go in the `user_job_setup` function if using Selindrile's lib.

Then your engaged sets would have the following names:
```lua
  sets.engaged = {} -- This set should have 0 DW in it.
  sets.engaged.DW = {} -- This set should have DW in it.
```

## Get Current Dual Wield Value

At any time, you can get your current dual wield amount from this function `silibs.get_dual_wield_needed()`

You must have the followed the "Implementation" steps above to enable this feature.
