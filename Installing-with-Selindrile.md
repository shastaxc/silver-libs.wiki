## Implementing SilverLibs

With Selindrile library now set up, a few more steps must be completed to integrate SilverLibs into your job files:

1. Move the `SilverLibs.lua` file into the `gearswap/libs` folder.
2. In your character's global file, add the following to the top. If you don't have a global file, you can add it to the top of your Charname_Job_Gear.lua file.
```lua
silibs = include('SilverLibs')
```
3. Add a few lines of code into **all of your job luas** so that when you enable features, they have the ability to affect your lua as needed. If the specified functions already exist move that code to another function as specified. Please add the following:
```lua
function extra_user_setup()
  silibs.user_setup_hook()
  ----------- Non-silibs content goes below this line -----------
end

function user_job_precast(spell, spellMap, eventArgs)
  -- Any non-silibs modifications should go in user_job_precast function
  silibs.precast_hook(spell, nil, spellMap, eventArgs)
end

function extra_user_post_precast(spell, spellMap, eventArgs)
  -- Any non-silibs modifications should go in user_job_post_precast function
  silibs.post_precast_hook(spell, nil, spellMap, eventArgs)
end

function user_job_midcast(spell, spellMap, eventArgs)
  -- Any non-silibs modifications should go in user_job_midcast function
  silibs.midcast_hook(spell, nil, spellMap, eventArgs)
end

function extra_user_post_midcast(spell, spellMap, eventArgs)
  -- Any non-silibs modifications should go in user_job_post_midcast function
  silibs.post_midcast_hook(spell, nil, spellMap, eventArgs)
end

function extra_user_job_aftercast(spell, action, spellMap, eventArgs)
  -- Any non-silibs modifications should go in user_job_aftercast function
  silibs.aftercast_hook(spell, action, spellMap, eventArgs)
end

function extra_user_job_post_aftercast(spell, action, spellMap, eventArgs)
  -- Any non-silibs modifications should go in user_job_post_aftercast function
  silibs.post_aftercast_hook(spell, action, spellMap, eventArgs)
end

function user_job_customize_idle_set(idleSet)
  -- Any non-silibs modifications should go in user_customize_idle_set function
  return silibs.customize_idle_set(idleSet)
end

function user_job_customize_melee_set(meleeSet)
  -- Any non-silibs modifications should go in user_customize_melee_set function
  return silibs.customize_melee_set(meleeSet)
end

function user_job_customize_defense_set(defenseSet)
  -- Any non-silibs modifications should go in user_customize_defense_set function
  return silibs.customize_defense_set(defenseSet)
end

function user_self_command(cmdParams, eventArgs)
  -- Any non-silibs modifications should go in user_job_self_command function
  silibs.self_command(cmdParams, eventArgs)
end
```
