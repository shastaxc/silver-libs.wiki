## Installing Mote

If you choose to use Mote's library, you do not need to download anything because those files are included with GearSwap. To enable Mote features, your job lua must have a `get_sets` function at the top of your file, and you must import Mote's Include file there and set the version number. Here is an example::
```lua
function get_sets()
  -- Load and initialize Mote library
  mote_include_version = 2
  include('Mote-Include.lua') -- Executes job_setup, user_setup, init_gear_sets
end
```

## Implementing SilverLibs

With Mote library now set up, a few more steps must be completed to integrate SilverLibs into your job files:

1. Move the `SilverLibs.lua` file into the `gearswap/libs` folder.
2. In your character's global file, add the following to the top. If you don't have a global file, you can add it to the top of your job lua file.
```lua
silibs = include('SilverLibs')
```
3. Add a few lines of code into **all your job luas** so that when you enable features, they have the ability to pull info from your lua where needed. If the specified functions already exist, just put the silibs part inside of it in the appropriate spot. Please add the following:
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
