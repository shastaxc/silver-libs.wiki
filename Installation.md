One of either Mote library or Selindrile library is required for SilverLibs to work. See below for implementation instructions for whichever library you choose.

## Setup Mote's Library

If you choose to use Mote's library, you do not need to download anything because those files are included with GearSwap. To enable Mote features, your job lua must have a `get_sets` function at the top of your file, and you must import Mote's Include file there and set the version number. Here is an example::
```lua
function get_sets()
  -- Load and initialize Mote library
  mote_include_version = 2
  include('Mote-Include.lua') -- Executes job_setup, user_setup, init_gear_sets
end
```

### Integrate SilverLibs

With Mote library now set up, a few more steps must be completed to integrate SilverLibs into your job files:

1. The SilverLibs.lua file should be placed in the gearswap/libs folder.
2. Add the following line at the top of your gearswap lua file in which you wish to use the function. If you have a global file, you can put it at the top of that one instead.
```lua
silibs = include('SilverLibs')
```
3. Add a few lines of code into all your job luas so that when you enable features, they have the ability to pull info from your lua where needed. If the specified functions already exist, just put the silibs part inside of it in the appropriate spot. Please add the following:
* Add hook inside the function `job_precast`, at the top of the function:
```lua
function job_precast(spell, action, spellMap, eventArgs)
  silibs.precast_hook(spell, action, spellMap, eventArgs)
  ----------- All other content goes below this line -----------
end
```
* Add hook inside the function `job_post_precast`, at the bottom of the function:
```lua
function job_post_precast(spell, action, spellMap, eventArgs)
  ----------- All other content goes above this line -----------
  silibs.post_precast_hook(spell, action, spellMap, eventArgs)
end
```
* Add a hook inside the function `job_midcast`, at the top of the function:
```lua
function job_midcast(spell, action, spellMap, eventArgs)
  silibs.midcast_hook(spell, action, spellMap, eventArgs)
  ----------- All other content goes below this line -----------
end
```
* Add a hook inside the function `job_post_midcast`, at the bottom of the function:
```lua
function job_post_midcast(spell, action, spellMap, eventArgs)
  ----------- All other content goes above this line -----------
  silibs.post_midcast_hook(spell, action, spellMap, eventArgs)
end
```

## Setup Selindrile's Libraries
Setting up Selindrile's library take a little more effort than Mote's so you should reference his documentation directly at https://github.com/Selindrile/GearSwap

### Integrate SilverLibs

With Selindrile library now set up, a few more steps must be completed to integrate SilverLibs into your job files:

1. The SilverLibs.lua file should be placed in the gearswap/libs folder.
2. Add the following line at the top of your gearswap Charname_Job_Gear.lua file in which you wish to use the function. If you have a global file, you can put it at the top of that one instead.
```lua
silibs = include('SilverLibs')
```
3. Add a few lines of code into all your job luas so that when you enable features, they have the ability to pull info from your lua where needed. If the specified functions already exist, just put the silibs part inside of it in the appropriate spot. Please add the following:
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
