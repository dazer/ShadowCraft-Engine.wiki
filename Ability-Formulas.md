https://simulationcraft.googlecode.com/svn/branches/mop/engine/dbc/sc_spell_data.inc  
All attacks normalized unless otherwise stated.  

Bonus_Damage: Some abilities grant bonus damage, ie "Sinister Strike does X% Weapon damage PLUS Y." This is the Y.

Weapon_Strike_%: Abilities usually have some sort of modifier, ie "Mutilate hits for 200% weapon damage".

## Normalized Weapon Damage
Type_Normalizer:
1.7 Dagger
2.4 1h Sword/Axe/Mace/Fist
2.8 Xbox/Bow/Gun
3.3 2H Sword/Axe/Mace/Polearm/Stave

**Weapon_Strike_% * (AP/14 * Type_Normalizer + Bonus_Damage)**

## Normal Weapon Strikes
Weapon Speed: The speed of the weapon used to make the attack. Always assume it's the MH unless explicitly stated that it's the OH (or basic logic indicates as such).

**Weapon_Strike_% * (AP/14 * Weapon_Speed + Bonus_Damage)**
