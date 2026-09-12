# GlobalCombatTemplatePatch
* Triggered upon the first load of each CombatTemplate that matches it's TemplateId
* It's patch method gives a ```CombatTemplate```
* Used for everything directly modifying the fighter and melee attacks

# CombatSystemPatch
* Triggered when the CombatSystem first loads in
* It's patch method gives ```CombatSystem```
* Used to modify skill progression, basic combat system functions, and access the Edda and Aven fighters

# ProjectilePatch
* Triggered when a projectile that matches the ```ProjectileKey``` and the ```ProjectileGuid```
* It's patch method gives a ```GameObject```
* Used for modifying the stats/damage of a projectile