There are additional sets supported beyond what the other libraries already support. You may already be familiar with the ability to create a fast cast set by using the name `sets.precast.FC`. Likewise, there already exists the ability to specify a fast cast set for a specific spell name or category by using a set name like `sets.precast.FC.Dispelga` or `sets.precast.FC['Healing Magic']`. These capability still exist when using SilverLibs, but there are now additional options as well.

## Quick Magic

You can add a quick magic set by adding a `QuickMagic` breadcrumb. For example: `sets.precast.FC.QuickMagic` or `sets.precast.FC['Healing Magic'].QuickMagic.
There is a default list of spells in SilverLibs that are defined as quick magic compatible. When any of these spells are used, if a qualifying QuickMagic set exists in your lua, it will be used.
The default spell list includes the following spells:
| Spell Type    | Spell Names   |
| ------------- | ------------- |
| WhiteMagic    | Banish, Banish II, Banish III, Banishga, Banishga II, Arise, Raise, Raise II, Raise III, Reraise, Reraise II, Reraise III, Reraise IV, Reraise V, Cure, Full Cure, Recall-Jugner, Recall-Meriph, Recall-Pashh, Teleport-Altep, Teleport-Dem, Teleport-Holla, Teleport-Mea, Teleport-Vahzl, Teleport-Yhoat  |
| BlackMagic    | Tractor, Escape, Retrace, Warp, Warp II |
| BardSong      | None          |
| Ninjutsu      | Myoshu: Ichi, Gekka: Ichi, Yain: Ichi, Kakka: Ichi |
| SummonerPact  | All but Atomos |
| BlueMagic     | Cocoon, Feather Barrier, Memento Mori, Zephyr Mantle, Amplification, Triumphant Roar, Exuviation, Osmosis, Fantod, Winds of Promy., Barrier Tusk, O. Counterstance, Pyric Bulwark, Harden Shell |
| Geomancy      | None          |
| Trust         | All           |