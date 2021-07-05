Every GearSwap file has the ability to create custom commands in its job.lua file using the `job_self_command` function. SilverLibs has a few premade commands you can utilize so you don't have to write everything yourself.

## Implementation

### If Using Mote Libs

If the specified functions already exist, just put the silibs part inside of it in the appropriate spot. Please add the following:
```lua
function job_self_command(cmdParams, eventArgs)
  silibs.self_command(cmdParams, eventArgs)
  ----------- All other content goes below this line -----------
end
```
If you have other content in this function, put it below the silibs.self_command function call. **Be aware** that this function changes all cmdParams to lowercase, so if you have other content in `job_self_command` that attempts to match params with capitalization, you should change those to match lowercase params.

### If Using Selindrile Libs

If the specified functions already exist, just put the silibs part inside of it in the appropriate spot. Please add the following in your char_job_gear.lua file:
```lua
function user_job_self_command(cmdParams, eventArgs)
  silibs.self_command(cmdParams, eventArgs)
  ----------- All other content goes below this line -----------
end
```
If you have other content in this function, put it below the silibs.self_command function call. **Be aware** that this function changes all cmdParams to lowercase, so if you have other content in `user_job_self_command` that attempts to match params with capitalization, you should change those to match lowercase params.

## Usage

There are a few pre-built commands available to you in SilverLibs. Keep in mind that all gearswap commands can be added to in-game macros with the following pattern: `/con c gs c NameOfCommand`.

These commands can be added to keybinds as well using the following pattern: `send_command('bind !s gs c faceaway')`. The bind command is usually put into the `job_setup` function for Mote's Lib or the `user_job_setup` function for Selindrile's Lib.

The table below lists all the commands available through SilverLibs and describes what they do.

| Command  | Description |
| ------------- | ------------- |
| sneak  | Use Sneak. Goes through a list of possible Sneak options that you might have available, prioritizing free/cheap options. First will check if you have a JA that can Sneak you, then spells, then consumable items. |
| invisible  | Use Invisible. Goes through a list of possible Invisible options that you might have available, prioritizing free/cheap options. First will check if you have a JA that can Invisible you, then spells, then consumable items. |
| noinvis | Cancels Invisible effects on you. This includes buffs with similar effect as Invisible such as Camouflage and Hide. |
| usekey | Attempts to use a key on a chest you have targeted. If you are in Abyssea targeting a Sturdy Pyxis, it will attempt to use Forbidden Key. If you are targeting any other chest and you are a THF, it will attempt to use (in this order) Skeleton Key, Living Key, and Thief's Tools. Also cancels Invisible effects on you because you cannot interact with chests while invisible. |
| faceaway | Turns your character 180 degrees in-place. |
