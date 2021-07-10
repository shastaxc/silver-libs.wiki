## Installing Selindrile

Setting up Selindrile's library take a little more effort than Mote's so you should reference his documentation directly at https://github.com/Selindrile/GearSwap

## Implementing SilverLibs

With Selindrile library now set up, a few more steps must be completed to integrate SilverLibs into your job files:

1. Move the `SilverLibs.lua` file into the `gearswap/libs` folder.
2. In your character's global file, add the following to the top. If you don't have a global file, you can add it to the top of your Charname_Job_Gear.lua file.
```lua
silibs = include('SilverLibs')
```
3. Add a few lines of code into **all your job luas** so that when you enable features, they have the ability to pull info from your lua where needed. If the specified functions already exist, just put the silibs part inside of it in the appropriate spot. Please add the following:
* Add hook inside the function `user_job_precast`, at the top of the function:
```lua
function user_job_precast(spell, spellMap, eventArgs)
  silibs.precast_hook(spell, nil, spellMap, eventArgs)
  ----------- All other content goes below this line -----------
end
```
* Add hook inside the function `extra_user_post_precast`, at the bottom of the function:
```lua
function extra_user_post_precast(spell, spellMap, eventArgs)
  ----------- All other content goes above this line -----------
  silibs.post_precast_hook(spell, nil, spellMap, eventArgs)
end
```
* Add a hook inside the function `user_job_midcast`, at the top of the function:
```lua
function user_job_midcast(spell, spellMap, eventArgs)
  silibs.midcast_hook(spell, nil, spellMap, eventArgs)
  ----------- All other content goes below this line -----------
end
```
* Add a hook inside the function `extra_user_post_midcast`, at the bottom of the function:
```lua
function extra_user_post_midcast(spell, spellMap, eventArgs)
  ----------- All other content goes above this line -----------
  silibs.post_midcast_hook(spell, nil, spellMap, eventArgs)
end
```
