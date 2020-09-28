
## Shadowlands

## Item stats

1. Entry point

ItemId. The item can then be looked up in [item_data.inc](https://github.com/simulationcraft/simc/blob/shadowlands/engine/dbc/generated/item_data.inc).

2. Items initialised at init_items()

`sc_player.cpp:1700:player_t.init_items()` calls `1777:item.init()` to get item stats.

`item.cpp:1260:item_t::init()` 

### . Scaled Stat calculations

`sc_item_data.cpp:458:item_database::scaled_stat` runs through calculating stat scaling.

**slot_type** is calculated at `479`
```
int slot_type = random_suffix_type( item.parsed.data );
```
`item_database::random_suffix_type` is a giant switch, returning the item type. 
```c++
int item_database::random_suffix_type( const dbc_item_data_t& item )
{
  switch ( item.item_class )
  {
    case ITEM_CLASS_WEAPON:
      switch ( item.item_subclass )
      {
        case ITEM_SUBCLASS_WEAPON_AXE2:
        case ITEM_SUBCLASS_WEAPON_MACE2:
        case ITEM_SUBCLASS_WEAPON_POLEARM:
        case ITEM_SUBCLASS_WEAPON_SWORD2:
        case ITEM_SUBCLASS_WEAPON_STAFF:
        case ITEM_SUBCLASS_WEAPON_GUN:
        case ITEM_SUBCLASS_WEAPON_BOW:
        case ITEM_SUBCLASS_WEAPON_CROSSBOW:
        case ITEM_SUBCLASS_WEAPON_THROWN:
          return 0;
        default:
          return 3;
      }
    case ITEM_CLASS_ARMOR:
      switch ( item.inventory_type )
      {
        case INVTYPE_HEAD:
        case INVTYPE_CHEST:
        case INVTYPE_LEGS:
        case INVTYPE_ROBE:
          return 0;

        case INVTYPE_SHOULDERS:
        case INVTYPE_WAIST:
        case INVTYPE_FEET:
        case INVTYPE_HANDS:
        case INVTYPE_TRINKET:
          return 1;

        case INVTYPE_NECK:
        case INVTYPE_FINGER:
        case INVTYPE_CLOAK:
        case INVTYPE_WRISTS:
          return 2;

        case INVTYPE_WEAPONOFFHAND:
        case INVTYPE_HOLDABLE:
        case INVTYPE_SHIELD:
          return 3;

        default:
          return -1;
      }
    default:
      return -1;
  }

  return -1;
}
```

. Calculate item budget

Item budget is used as part of the stat scaling. The budget is calculated based on slot type and item quality.

The end result is a lookup against the `rand_prop_data_t` based on item level, slot type (which of the 5 values) and which set of propdata to use depends on the item quality.

First the prop data is obtained for the desired item level, then the item_budget is calculated from there. random property data is stored in the [rand_prop_points.inc](https://github.com/simulationcraft/simc/blob/shadowlands/engine/dbc/generated/rand_prop_points.inc) generated file.

```
https://github.com/simulationcraft/simc/blob/shadowlands/engine/dbc/generated/rand_prop_points.inc
```

```c++
    const random_prop_data_t& ilevel_data = dbc.random_property( new_ilevel );
    //const random_prop_data_t& orig_data = dbc.random_property( item.level );

    // Epic/Legendary
    if ( item.parsed.data.quality == 4 || item.parsed.data.quality == 5 )
    {
      item_budget = ilevel_data.p_epic[ slot_type ];
      //orig_budget = orig_data.p_epic[ slot_type ];
    }
    // Rare/Heirloom
    else if ( item.parsed.data.quality == 3 || item.parsed.data.quality == 7 )
    {
      item_budget = ilevel_data.p_rare[ slot_type ];
      //orig_budget = orig_data.p_rare[ slot_type ];
    }
    // Rest
    else
    {
      item_budget = ilevel_data.p_uncommon[ slot_type ];
      //orig_budget = orig_data.p_uncommon[ slot_type ];
    }
```


### Debugging

`FILE.simc html=output.html output=output.txt debug=1` as the project 
command line parameter.

Then place the `FILE.simc` file in the `.\vs\` folder.

`sc_player.cpp:1700:player_t.init_items()` calls `1777:item.init()` to get item stats.

`item.cpp:1260:item_t::init()` 

item mods are translated in util.cpp line 2026 @ translate_item_mod

slot type comes from sc_item_data.cpp line 598 

        case INVTYPE_SHOULDERS:
        case INVTYPE_WAIST:
        case INVTYPE_FEET:
        case INVTYPE_HANDS:
        case INVTYPE_TRINKET:
          return 1;

Get random prop data for the ilvl:

random_prop_data_t based on ilvl_ - this comes from ???

Then depending on the quality type we modify it again from random_prop_data_t

4/5 use p_epic
3/7 use p_rare
rest use p_uncommon

For ilvl 158, slot type 1 (trinket), the item budget is 62.
v_socket_socket_penalty is 0

stat allocation is 6666 from items stat_alloc. 

`stat_alloc * item_budget * 0.001 - socket_penalty + 0.5`

`6666 * 62 * .0001 - 0 + 0.5`

**Item Budget**

First you need the slot type. Trinket is 1
Then you need the quality. This trinket is quality 3 or rare. 
Now you use that to look at ilvldata.p_rare in the random prop data for that ilvl

Get the ilvl row from `rand_prop_points.inc` in the __rand_prop_points_data collection. This item is ilvl 158:

    {  158,20,28, {82,62,46,41,41 }, {82,62,46,41,41 }, {82,62,46,41,41 } },
       ^

Format of this object is from `random_prop_points.hpp`

    struct random_prop_data_t
    {
      unsigned ilevel;
      unsigned damage_replace_stat;
      unsigned damage_secondary;
      float    p_epic[5];
      float    p_rare[5];
      float    p_uncommon[5];
    }

So now to get the 62, we dive into the p_rare which is the 2nd subarray and grab the trinket value (element 1).

    {  158,20,28, {82,62,46,41,41 }, {82,62,46,41,41 }, {82,62,46,41,41 } },
                                         ^

**Stat Allocation**

The 6666 is from this entry on line 39905 in __item_stats_data (item_data.inc)

      { 71,  6666, 0.000000 },

This line number comes from the item entry. Find itemId 184053 ("Sinful Aspirant's Relentless Brooch") in the same file in the __item_data list.
which references `&__item_stats_data[39903]` for item stats data (entry 39903 in __item_stats_data).

### Spell Data

`spelleffect_data_t::average` in `spell_data.cpp`

```c++
  auto budget = item_database::item_budget( item, _spell -> max_scaling_level() );
  if ( _spell -> scaling_class() == PLAYER_SPECIAL_SCALE7 )
  {
    budget = item_database::apply_combat_rating_multiplier( *item, budget );
  }
  else if ( _spell -> scaling_class() == PLAYER_SPECIAL_SCALE8 )
  {
    const auto& props = item -> player -> dbc->random_property( item -> item_level() );
    budget = props.damage_replace_stat;
  }
  else if ( _spell->scaling_class() == PLAYER_NONE &&
            _spell->flags( spell_attribute::SX_SCALE_ILEVEL ) )
  {
    const auto& props = item -> player -> dbc->random_property( item -> item_level() );
    budget = props.damage_secondary;
  }

  return _m_coeff * budget;
```

**base_budget** = 52
combat_rating_multiplier type = TRINKET (2)

ilvl = 110

cr multi = (using type & ilvl): `return __combat_ratings_mult_by_ilvl[type][ item_level - 1 ];`

cr multi = `1.2892817710000000`

cr multi (scaled budget) = `1.2892817710000000 * 52 = 67.042652092`

---

For ilvl 183 trinket Crimson Chorus (id=344806) with `coeff` of `0.424566`

trinket penalty is `1.528306865` from `sc_scale_data.inc`'s trinket array (2) 
in `__combat_ratings_mult_by_ilvl` at 183 ilvl.

base_budget is `104` from `rand_prop_points.inc` @ ilvl 183. The first array is Epic quality, 
and the first value is the base scale value.

`104 * 1.528306865 = 158.94391396`
`158.94391396 * 0.424566 = 67.48218177434136`

Tooltip value @ ilvl 183 = 201. `int(67.48218177434136) * 3 = 201`

## BFA Version

Add item bonuses and stats:

    sc_item_data.cpp:577 
    item_database::apply_item_bonus

Switches based on `entry.type`. `entry` is `item_bonus_entry_t`
the definition is found at `data_definitions.hh`

    struct item_bonus_entry_t
    {
      unsigned id;
      unsigned bonus_id;
      unsigned type;
      int      value_1;
      int      value_2;
      unsigned index;
    };

`type` is the enum `item_bonus_type` from `data_enums.hh`_

    enum item_bonus_type
    {
      ITEM_BONUS_ILEVEL    = 1,
      ITEM_BONUS_MOD       = 2,
      ITEM_BONUS_QUALITY   = 3,
      ITEM_BONUS_DESC      = 4,
      ITEM_BONUS_SUFFIX    = 5,
      ITEM_BONUS_SOCKET    = 6,
      ITEM_BONUS_REQ_LEVEL = 8,
      ITEM_BONUS_SCALING   = 11, // Scaling based on ScalingStatDistribution.db2
      ITEM_BONUS_SCALING_2 = 13, // Scaling based on ScalingStatDistribution.db2
      ITEM_BONUS_SET_ILEVEL= 14,
      ITEM_BONUS_ADD_RANK  = 17, // Add artifact power rank to a specific trait
      ITEM_BONUS_ADD_ITEM_EFFECT = 23,
    };

For adding bonuses:

- ITEM_BONUS_LEVEL the value is in the `entry.value_1` field, gets added to the items ilvl
- ITEM_BONUS_MOD the `value_1` is the item modifier and the `value_2` is the allocation percent

the item modifier is one of these from `data_enums.hh`:

    enum item_mod_type {
      ITEM_MOD_NONE                     = -1,
      ITEM_MOD_MANA                     = 0,
      ITEM_MOD_HEALTH                   = 1,
      ITEM_MOD_AGILITY                  = 3,
      ITEM_MOD_STRENGTH                 = 4,
      ITEM_MOD_INTELLECT                = 5,
      ITEM_MOD_SPIRIT                   = 6,
      ITEM_MOD_STAMINA                  = 7,
      ITEM_MOD_DEFENSE_SKILL_RATING     = 12,
      ITEM_MOD_DODGE_RATING             = 13,
      ITEM_MOD_PARRY_RATING             = 14,
      ITEM_MOD_BLOCK_RATING             = 15,
      ITEM_MOD_HIT_MELEE_RATING         = 16,
      ITEM_MOD_HIT_RANGED_RATING        = 17,
      ITEM_MOD_HIT_SPELL_RATING         = 18,
      ITEM_MOD_CRIT_MELEE_RATING        = 19,
      ITEM_MOD_CRIT_RANGED_RATING       = 20,
      ITEM_MOD_CRIT_SPELL_RATING        = 21,
      ITEM_MOD_CORRUPTION               = 22,
      ITEM_MOD_CORRUPTION_RESISTANCE    = 23, // TODO: Guess
      ITEM_MOD_UNSUSED                  = 24,
      ITEM_MOD_CRIT_TAKEN_MELEE_RATING  = 25,
      ITEM_MOD_CRIT_TAKEN_RANGED_RATING = 26,
      ITEM_MOD_CRIT_TAKEN_SPELL_RATING  = 27,
      ITEM_MOD_HASTE_MELEE_RATING       = 28,
      ITEM_MOD_HASTE_RANGED_RATING      = 29,
      ITEM_MOD_HASTE_SPELL_RATING       = 30,
      ITEM_MOD_HIT_RATING               = 31,
      ITEM_MOD_CRIT_RATING              = 32,
      ITEM_MOD_HIT_TAKEN_RATING         = 33,
      ITEM_MOD_CRIT_TAKEN_RATING        = 34,
      ITEM_MOD_RESILIENCE_RATING        = 35,
      ITEM_MOD_HASTE_RATING             = 36,
      ITEM_MOD_EXPERTISE_RATING         = 37,
      ITEM_MOD_ATTACK_POWER             = 38,
      ITEM_MOD_RANGED_ATTACK_POWER      = 39,
      ITEM_MOD_VERSATILITY_RATING       = 40,
      ITEM_MOD_SPELL_HEALING_DONE       = 41,                 // deprecated
      ITEM_MOD_SPELL_DAMAGE_DONE        = 42,                 // deprecated
      ITEM_MOD_MANA_REGENERATION        = 43,
      ITEM_MOD_ARMOR_PENETRATION_RATING = 44,
      ITEM_MOD_SPELL_POWER              = 45,
      ITEM_MOD_HEALTH_REGEN             = 46,
      ITEM_MOD_SPELL_PENETRATION        = 47,
      ITEM_MOD_BLOCK_VALUE              = 48,
      ITEM_MOD_MASTERY_RATING           = 49,
      ITEM_MOD_EXTRA_ARMOR              = 50,
      ITEM_MOD_FIRE_RESISTANCE          = 51,
      ITEM_MOD_FROST_RESISTANCE         = 52,
      ITEM_MOD_HOLY_RESISTANCE          = 53,
      ITEM_MOD_SHADOW_RESISTANCE        = 54,
      ITEM_MOD_NATURE_RESISTANCE        = 55,
      ITEM_MOD_ARCANE_RESISTANCE        = 56,
      ITEM_MOD_PVP_POWER                = 57,
      ITEM_MOD_MULTISTRIKE_RATING       = 59,
      ITEM_MOD_READINESS_RATING         = 60,
      ITEM_MOD_SPEED_RATING             = 61,
      ITEM_MOD_LEECH_RATING             = 62,
      ITEM_MOD_AVOIDANCE_RATING         = 63,
      ITEM_MOD_INDESTRUCTIBLE           = 64,
      ITEM_MOD_WOD_5                    = 65,
      ITEM_MOD_WOD_6                    = 66,
      ITEM_MOD_STRENGTH_AGILITY_INTELLECT = 71,
      ITEM_MOD_STRENGTH_AGILITY         = 72,
      ITEM_MOD_AGILITY_INTELLECT        = 73,
      ITEM_MOD_STRENGTH_INTELLECT       = 74,
    };

- ITEM_BONUS_SOCKET has number of sockets in `value_1` and the type (colour) of socket in `value_2`

- ITEM_BONUS_ADD_ITEM_EFFECT- ???