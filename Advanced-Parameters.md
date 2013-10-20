# Implemented:

### Stat Modifications:
_bonus is added to base stats. _mod applies to all stats, both base and proc'ed (therefore includes _bonus).
* agi_bonus
* agi_mod
* ap_bonus
* ap_mod
* crit_bonus
* crit_mod
* haste_bonus
* haste_mod
* mastery_bonus
* mastery_mod

### General Parameters:
* **print_version** - Prints the current general version ID. Used for internal tracking.
* **haste_buff** - Acts as haste, and not attack speed. Multiplicative with all other haste effects, applied to self.true_haste_mod which includes things like Bloodlust.
* **damage_mod** - General damage multiplier. Multiplicative with everything else.
* **major_cd_delay** - Used to alter CD usage like the AR+SB delay for combat, or ShD for Sub. Works for all specs, but spec application varies.
* **feint_interval** - Consumes energy to "expend" on Feint. Factored in with energy gained/lost with TotT and BElf racial.
* **stormlash_count** - Used to set an integer for the number of Stormlash totems. Can overwrite input from the settings parameters.

### Sub Parameters:
* **hat_triggers_per_second** - Override default value. Default to 5 (HAT ends up with 2.2s interval).
* **max_pool_reduct** - Only applies to Sub currently. Can change the amount of energy to pool to before ShD.

# Unimplemented:

* hit_bonus
* hit_mod
* exp_bonus
* exp_mod
* hit_chance_bonus