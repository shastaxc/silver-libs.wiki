Handles all the logic you need to determine which set your need for precast for Ranged Attacks. It calculates how much snapshot you need from gear after factoring in:
* Currently-equipped weapons
* Traits
* Job points/gifts
* Buffs such as Flurry, Flurry II, Embrava

Also has optional handling for separate sets for when Velocity Shot is on (RNG only).

## Implementation

See the [Installation page](https://github.com/shastaxc/silver-libs/wiki/Installation) for details on first steps if you have not yet installed SilverLibs into your job lua. To implement this specific feature:

### If Using Mote Libs

If the specified functions already exist, just put the silibs part inside of it in the appropriate spot. Please add the following:
```lua
function job_setup()
  silibs.enable_snapshot_auto_equip()
end
```

### If Using Selindrile Libs

If the specified functions already exist, just put the silibs part inside of it in the appropriate spot. Please add the following in your char_job_gear.lua file:
```lua
function user_job_setup()
  silibs.enable_snapshot_auto_equip()
end
```

## Set Names

In addition to enabling the feature, you need to create sets with different amounts of snapshot in them. SilverLibs will find the best available set to use when you activate a RA. This matching is based on set name. Your snapshot sets must follow the following pattern "Snapshot" plus a number representing how much Snapshot gear is in the set (excluding snapshot from weapons). Example:
```lua
sets.Snapshot50 = {
  head="Example",
  body="Example",
  ...
}
sets.Snapshot32 = {
  head="Example",
  body="Example",
  ...
}
```

On Ranger, you can also add extra sets for when Velocity Shot buff is on. This is optional. This should follow the same pattern but added to a "Velocity" table. Example:
```lua
sets.Velocity = {}
sets.Velocity.Snapshot50 = {
  head="Example",
  body="Example",
  ...
}
sets.Velocity.Snapshot32 = {
  head="Example",
  body="Example",
  ...
}
```
Note: The empty set `sets.Velocity = {}` is necessary to avoid errors.

### Set Name Limitations

Your set names should not exceed Snapshot70 or go under Snapshot0 (duh). If your set has more than 70 snapshot, just call it `sets.Snapshot70` anyway. 70 Snapshot is the cap for the stat so having more than that in a set doesn't make any difference.