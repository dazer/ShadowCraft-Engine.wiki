https://simulationcraft.googlecode.com/svn/branches/mop/engine/dbc/sc_spell_data.inc  
All attacks normalized unless otherwise stated.  
  
##### Ambush (spellID 8676)  
dagger: 2.45\*1.447\*(mh_weapon_damage+408)  
other: 2.45\*(mh_weapon_damage+408)

##### Backstab (spellID 53)  
2.75*(mh_weapon_damage+383)

##### Deadly Poison (spellID)  
748+.213\*AP

##### Dispatch (spellID 111240)  
3.5*(mh_weapon_damage+383)

##### Envenom (spellID)  
400\*#CP+(.112\*#CP)\*AP

##### Eviscerate (spellID 2098)  
(862\*#CP)+(.16\*#CP)\*AP

##### Garrote (spellID)
147+0.078\*ap

##### Hemorrhage (spellID 16511)  
dagger: (1.447\*1.4\*mh_weapon_damage)+(1.447\*.7\*mh_weapon_damage)  
other:  (1.4\*mh_weapon_damage)+(.7\*mh_weapon_damage)  
DoT component is 50% of damage dealt, can't crit. The formula includes the bleed damage.  

##### Instant Poison (spellID)  
390+0.09\*ap

##### Killing Spree (spellID 51690, mh:57841, oh:57842)  
(1*mh_weapon_damage+0.5*oh_weapon_damage)\*7  
The formula doesn't factor in Ambidexterity. The oh coefficient should be 0.875 with Ambidexterity.  
2 strikes per second over 3.5s.

##### Main Gauche (spellID)  
1.2\*(mh_weapon_damage)

##### Mutilate (spellID 1329, mh:5374, oh:27576)  
2*(mh_weapon_damage+223)+(oh_weapon_damage+223)

##### Revealing Strike (spellID 84617)  
1.5*(mh_weapon_damage)  
  
##### Sinister Strike (spellID 1752)  
1.75*(weapon_damage+221)  

##### Venomous Wounds (spellID 79134)  
748+.168\*AP

##### Wound Poison (spellID)  
390+0.09\*ap  