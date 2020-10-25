# Item Level Based Scaling

1. [Healing Spell (-8 scaling)](#healing-spell--8-scaling)
2. [Secondary Stat Proc Spell (-7 scaling)](#secondary-stat-proc-spell--7-scaling)
3. [Primary Stat Proc Spell (-1 scaling)](#primary-stat-proc-spell--1-scaling)

## Healing Spell (-8 scaling)

Formula for the -8 scaling on healing/damage spell effects for items:

`scaled_value = damage_replace_stat * coefficient`

- `coefficient` comes from the relevant healing spells spelldata.
- `damage_replace_stat` comes from `rand_prop_points.inc`. The file has an entry in the array (line) for each item level. `damage_replace_stat` is the second value.

### Example 
Using Ember Focus (336866) spell effect from Brimming Ember Shard item (ilvl 226), at time of writing:

> Channel on a friendly target to restore up to 18216 health over 6 sec split between all allies bathed in the 40 yd beam. Channel on an enemy target dealing up to 11799 Holy damage over 6 sec split amongst enemies caught in the 40 yd beam.

`coefficient` in this example comes from Effect #1 for Damage, Effect #2 for Heal:
```
Name             : Ember Blast (id=343538) [Scaling Spell (-8), Hidden] 
... snipped ...
#1 (id=845412)   : Apply Aura (6) | Dummy (4)
                   Base Value: 0 | Scaled Value: 7129.717 (coefficient=294.975) | PvP Coefficient: 1.00000 | Target: Self (1)
#2 (id=845413)   : Apply Aura (6) | Dummy (4)
                   Base Value: 0 | Scaled Value: 11007.28 (coefficient=455.4) | PvP Coefficient: 1.00000 | Target: Self (1)
```
- Healing coefficient: 455.4
- Damage coefficient: 294.975

`damage_replace_stat` comes from the 226 line in `rand_prop_points.inc`:

```
{ 226, 40, 58, { 155, 116, 87, 77, 77 }, { 155, 116, 87, 77, 77 }, { 155, 116, 87, 77, 77 } },
       ^
```

`damage_replace_stat` = 40

1. `scaled_value = damage_replace_stat * coefficient`
2. `scaled_value = 40 * 455.4`
3. `scaled_value = 18216`

## Secondary Stat Proc Spell (-7 scaling)

Formula for the -7 scaling on stat proc spell effects for items:

`scaled_value = stat_budget * combat_rating_multi * coefficient`

- `coefficient` comes from the relevant spells spelldata.
- `stat_budget ` comes from `rand_prop_points.inc`. The file has an entry in the array (line) for each item level. `stat_budget` is the second value of the appropriate subarray inside the line.
`combat_rating_multi` comes from the appropriate item level entry in the `__combat_ratings_mult_by_ilvl` array found in `sc_scale_datainc`. For trinkets it's the section designated "Trinket Multiplier", or the 3rd array entry. 

### Example 
Using Flame of Battle (336841) spell effect from Flame of Battle item (ilvl 226), at time of writing:

> Grants you 1200 Versatility for 6 sec.

`coefficient` in this example comes from Effect #1:
```
Name             : Flame of Battle (id=346746) [Scaling Spell (-7), Passive] 
... snipped ...
#1 (id=873535)   : Apply Aura (6) | Dummy (4)
                   Base Value: 0 | Scaled Value: 561.4838 (coefficient=5.910356) | PvP Coefficient: 1.00000 | Target: Self (1)
```
`coefficient` = 5.910356

`stat_budget ` comes from the 226 line in `rand_prop_points.inc`:

```
{ 226, 40, 58, { 155, 116, 87, 77, 77 }, { 155, 116, 87, 77, 77 }, { 155, 116, 87, 77, 77 } },
                 ^
```
`stat_budget ` = 155

`combat_rating_multi` comes from the "Trinket Multiplier" entry as part of the `__combat_ratings_mult_by_ilvl` array found in `sc_scale_datainc`.:
```
 1.337507008, 1.332008983, 1.326497897, 1.320974466, 1.315439393,	//  225
 1.309893369, 1.304337073, 1.298771172, 1.293196323, 1.287613171,	//  230
 ^
```
`combat_rating_multi` = 1.309893369

1. `scaled_value = stat_budget * combat_rating_multi * coefficient`
2. `scaled_value = 155 * 1.309893369 * 5.910356`
3. `scaled_value = 1200`

## Primary Stat Proc Spell (-1 scaling)

This is essentially the same as the -7 scaling for secondary stats, except we don't apply the combat rating multiplier.

`scaled_value = stat_budget * coefficient`

### Example 
Using Synaptic Feedback (344118) spell effect from Misfiring Centurion Controller item (ilvl 226), at time of writing:

> Your spells and abilities have a chance to grant you 218 <Primary Stat> for 15 sec.

`coefficient` in this example comes from Effect #1:
```
Name             : Synaptic Feedback (id=344118) [Scaling Spell (-1)] 
... snipped ...
#1 (id=868189)   : Apply Aura (6) | Attribute (29)
                   Base Value: 0 | Scaled Value: 133.6129 (coefficient=1.406452) | PvP Coefficient: 1.00000 | Misc Value: -2 | Target: Self (1)
```
`coefficient` = 1.406452

`stat_budget ` comes from the 226 line in `rand_prop_points.inc`:

```
{ 226, 40, 58, { 155, 116, 87, 77, 77 }, { 155, 116, 87, 77, 77 }, { 155, 116, 87, 77, 77 } },
                 ^
```
`stat_budget ` = 155

1. `scaled_value = stat_budget * combat_rating_multi * coefficient`
2. `scaled_value = 155 * 1.406452`
3. `scaled_value = 218`