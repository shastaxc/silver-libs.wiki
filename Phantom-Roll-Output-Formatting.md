Changes the output text of your rolls to concise, but useful info. See below for examples.

Rolls from self:

![image](https://user-images.githubusercontent.com/7599524/206883561-ef14ff94-a028-4185-a287-ee43bf2a72f6.png)

Rolls from others:

![image](https://user-images.githubusercontent.com/7599524/206883553-8ab42453-0902-4e5d-a46f-d7084951d5ea.png)

## Symbols Explained
![image](https://user-images.githubusercontent.com/7599524/206883684-f2023ddb-417c-45fc-9c2c-3353d52a4be0.png)
 The roll is coming from someone else

![image](https://user-images.githubusercontent.com/7599524/206884004-02d09313-d5fc-4675-92a5-99b2c5530045.png)
 The circled number is the current value of the roll you received

![image](https://user-images.githubusercontent.com/7599524/206883732-0be200d0-2536-4231-89b5-21aa843e0f23.png)
 The green number is the lucky number, red is unlucky

![image](https://user-images.githubusercontent.com/7599524/206883710-8db92273-3c4a-4361-a3fa-3f749253714e.png)
 Luzaf's Ring mode is enabled, so this roll should have a larger radius

## Implementation

See the [Installation page](https://github.com/shastaxc/silver-libs/wiki/Installation) for details on first steps if you have not yet installed SilverLibs into your job lua. To implement this specific feature:

### If Using Mote Libs

If the specified functions already exist, just put the silibs part inside of it in the appropriate spot. Please add the following:
```lua
function job_setup()
  silibs.enable_custom_roll_text()
  state.LuzafRing = M(true, "Luzaf's Ring")
  send_command('bind @` gs c toggle LuzafRing')
end

function init_gear_sets()
  sets.precast.LuzafRing = {ring1="Luzaf's Ring"}
end

function job_post_precast(spell, action, spellMap, eventArgs)
  if (spell.type == 'CorsairRoll' or spell.english == "Double-Up") then
    if state.LuzafRing.value then
      equip(sets.precast.LuzafRing)
    end
  end
end
```

You can optionally hide other player's rolls performed on you by setting "true" in the enabling function like this:
```lua
  silibs.enable_custom_roll_text(true)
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

## Adding the Luzaf's Detection

The presence of Luzaf's Ring can only be done for yourself, so only do this for your Corsair's lua. You must add a toggle mode, a keybind to change its value, and hook into GearSwap's precast function to override the default set and equip Luzaf's Ring when you do a Phantom Roll. Here's how:

### If Using Mote Libs

```lua
function job_setup()
  state.LuzafRing = M(true, "Luzaf's Ring")
  send_command('bind @` gs c toggle LuzafRing')
end

function init_gear_sets()
  sets.precast.LuzafRing = {ring1="Luzaf's Ring"}
end

function job_post_precast(spell, action, spellMap, eventArgs)
  if (spell.type == 'CorsairRoll' or spell.english == "Double-Up") then
    if state.LuzafRing.value then
      equip(sets.precast.LuzafRing)
    end
  end
end
```

### If Using Selindrile Libs

If the specified functions already exist, just put the silibs part inside of it in the appropriate spot. Please add the following in your char_job_gear.lua file:
```lua
function user_job_setup()
  state.LuzafRing = M(true, "Luzaf's Ring")
  send_command('bind @` gs c toggle LuzafRing')
end

function init_gear_sets()
  sets.precast.LuzafRing = {ring1="Luzaf's Ring"}
end

function user_job_post_precast(spell, action, spellMap, eventArgs)
  if (spell.type == 'CorsairRoll' or spell.english == "Double-Up") then
    if state.LuzafRing.value then
      equip(sets.precast.LuzafRing)
    end
  end
end
```
