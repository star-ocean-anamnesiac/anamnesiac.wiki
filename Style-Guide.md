There be dragons here. 

**WIP!!!** Working on organization, in particular. Please don't hesitate to make suggestions for improvement.

***

#### _To discuss and resolve:_   

* **Sentence case vs. title case / German-style sentence case**    

> _Sentence case:_ **The cow jumped over the moon**   
(Only the first word capitalized, with exceptions for proper nouns, e.g. character/attack names, acronyms.)

> _Title case:_  **The Cow Jumped Over the Moon**  
(All significant words capitalized.) 

> _German-style sentence case:_  **The Cow jumped over the Moon**   
(All nouns are capitalized.)   

Current consensus is tentatively for sentence case, largely for convenience (it is easier to use and maintain).

* **"silence" vs. "seal"**   
notes: Game uses "silence" but this seems like a misnomer, as the status prevents ATK as well as INT skills.   

***
### THE STYLE GUIDE  

For simplicity and in order to minimize confusion, this style guide generally (but not always) follows in-game descriptions and conventions. Major changes or edits should not be made without discussion and consensus.

* Primary stats are abbreviated as in-game: ATK, INT, DEF, HP, HIT, GRD

* Other buffs and parameters are written out:   
>>> Single target damage   
>>> Stun rate   

* Stat/buff is written first, then number:   
>>> ATK +25%   
>>> Single target damage +30%   
>>> Critical hit chance +15%

* Conditionals (hitcount, HP, positioning, etc.) are written last:   
>>> ATK +50% when at 100% HP   
>>> INT +50% when hitcount is 100 or more   
>>> Damage taken -20% at short range   

* Note that the 'buff' meta field requires exact phrasing and lettercase.   


#### _WE USE:_   

* `[PRIMARY STAT]* +00%`      
`[PRIMARY STAT]* +00% after using [BATTLE SKILL]`   
*`ATK` `INT` `DEF` `HP` `HIT` `GRD`   
      _buff:_ ATK, INT, DEF, HP, HIT, GRD   

* `[PRIMARY STAT]* -00%`    
*`ATK` `INT` `DEF` `HIT` `GRD`   
      _buff:_ ATK Reduction, INT Reduction, DEF Reduction, HIT Reduction, GRD Reduction   
      _buff:_ Enemy ATK Reduction, Enemy INT Reduction, Enemy DEF Reduction, Enemy HIT Reduction, Enemy GRD Reduction         
* `[PRIMARY STAT]* -00% inflicted by [BATTLE SKILL]`   
      _buff:_ Enemy ATK Reduction, Enemy INT Reduction, Enemy DEF Reduction, Enemy HIT Reduction, Enemy GRD Reduction 

* `Converts 00% of INT to ATK` `Converts 00% of ATK to INT`   
_buff:_ INT -> ATK, ATK -> INT   

* `ATK damage dealt +00%` `INT damage dealt +00%`   
      _buff:_ ATK Damage, INT Damage   
* `ATK damage taken` `INT damage taken`   
      _buff:_ ATK Damage Taken Reduction, INT Damage Taken Reduction  
      _buff:_ Enemy ATK Damage Taken, Enemy INT Damage Taken    
* `Damage dealt +00%`   
`Damage dealt +00% by [BATTLE SKILL]`   
      _buff:_ Damage   
* `Damage taken -00%`   
      _buff:_ Damage Taken Reduction   
      _buff:_ Enemy Damage Taken   
* `Damage taken +00% inflicted by [BATTLE SKILL]`   
      _buff:_ Enemy Damage Taken   

* `Elemental damage dealt +00%`   
      _notes:_ Game uses "All element damage dealt" or "All elemental damage dealt"   
* `[ElEMENT]* damage dealt +00%`   
*`Fire` `Ice` `Light` `Dark` `Lightning` `Earth` `Wind`   
      _buff:_ Fire Damage, Ice Damage, Light Damage, Dark Damage, Lightning Damage, Earth Damage, Wind Damage   
* `[ElEMENT]* damage taken -00%`   
*`Fire` `Ice` `Light` `Dark` `Lightning` `Earth` `Wind`   
      _buff:_ Fire Damage Reduction, Ice Damage Reduction, Light Damage Reduction, Dark Damage Reduction, Lightning Damage Reduction, Earth Damage Reduction, Wind Damage Reduction         

* `Damage dealt +00% to [RACE]*`   
      *`beasts` `birds` `divinities` `dragons` `humanoids` `insects` `machines` `plants` `undead`   
      _buff:_ Damage To Beasts, Damage To Birds, Damage To Divinities, Damage To Dragons, Damage To Humans, Damage To Insects, Damage To Machines, Damage To Plants, Damage to Undead   

* `Multiple target damage`   
      _buff:_ Multiple Target Damage   
      _notes:_ Game uses "Damage dealt +00% when attack hits multiple enemies"   
* `Single target damage`   
      _buff:_ Single Target Damage   
      _notes:_ Game uses "Damage dealt to a single enemy" or "Single-target damage"   

* `Additional hit that deals 00% more damage during normal attacks`  
`Additional hit that deals 00% more damage when using [BATTLE SKILL]`   

* `AP cost`   
      _buff:_ AP Cost Reduction, AP Cost Increase   
      _notes:_ Game usually uses "AP consumption"   
* `AP recovery +00%`   
      _buff:_ AP Recovery   
      _notes:_ Game uses 'AP recovery speed'   
* `Normal attack AP recovery +00%`   
      _buff:_ AP Recovery From Normal Attacks   
* `Evasion AP cost`   
      _notes:_ Game often uses "Agility AP consumption"   
* `Recovers AP for allies when using [BATTLE SKILL]`   
      _buff:_ AP Recovery

* `Symbology cast time -00%`   
      _buff:_ Cast Time Reduction    
      _notes:_ Game uses "Symbol invoking time"   

* `Stun rate`   
      _buff:_ Stun Rate   
      _notes:_ Game uses "+00% chance of causing stun"   

* `Critical hit chance`   
      _buff:_ Crit Rate   
* `Critical damage`   
      _buff:_ Crit Damage   
      _notes:_ Game uses "Critical hit damage dealt"   


* `Absorbs 00% of damage dealt by normal attacks as HP`   
`Absorbs 00% of damage dealt by skills as HP`   
      _notes:_ Also known as "lifesteal"   

* `Recovers +00% HP`   
`Recovers +00% HP every 00 seconds`   
* `Recovers +00% HP every 00 second(s) during charge assault standby` ? 


* `No flinching when taking damage of 00% HP or less`   
`No flinching when taking damage of 00% HP or less during an air attack`   
`No flinching when casting symbology`   
      _notes:_ Also known as "anti-flinch" or "super armor"   

* `00% chance of surviving a lethal attack at 00% HP or more`   
      _notes:_ Also known as "guts"   


* `Movement rate`?   

* `Evasion rate` ?   
* `Evasion distance` ?   

* `Evasion possible during air attacks`   
      _notes:_ Also known as "air dodge"   

* `Nullifies critical damage penalty during charge assault`   

* `Cancel bonus starts at 150% when using charge assault`  

* `Nullifies Rush Gauge Reduction Fields`   
* `Nullifies Movement Rate Reduction Fields`  
 
* `Nullifies [STATUS]*` `Nullifies [STATUS]* for 00 seconds`    
*`curse` `freeze` `paralysis` `poison` `silence`   
      _note:_ Duration must be manually written out in Talent descriptions   

* `Rush combo damage`   
      _meta:_ Rush Damage   
* `Rush gauge quota`   

* `Imbues attacks with [element]*`   
*`fire` `ice` `light` `dark` `lightning` `earth` `wind`   
   
* `Attacks have 00% chance to inflict [STATUS]*`   
*`curse` `freeze` `paralysis` `poison` `silence`   
      _buff:_ Curse Attack Chance, Freeze Attack Chance, Paralysis Attack Chance, Poison Attack Chance, Silence Attack Chance

* `Repel`   
* `Taunt`   
* `Hitcount timer +00 second(s)`   
_notes:_ Game uses "Hit counter"   
 

#### CONDITIONALS* 
*The meta field 'buffCondition' does not require exact phrasing and lettercase, but consistency is still helpful.    

* `at short range`   
      _buffCondition:_ Short Range   
* `at long range`   
      _buffCondition:_ Long Range
* `when behind target`   
      _buffCondition:_ Behind Target   
* `when in front of target`   
      _buffCondition:_ In Front of Target   

* `when at 100% HP`   
      _buffCondition:_ HP is 100% ?

* `when hitcount is 00 or more`   
      _buffCondition:_ Hit Count > 00 ?   
      _notes:_ Game uses "at 00 hits"   

* `when skill chain is 00 or more`   
      _buffCondition:_ Skill Chain 00+ ?   
      _notes:_ Game uses "during 00 skill chain or more" and "during 00 skill combos or more"   

* `when targeted by enemy`   
      _buffCondition:_ When Holding Aggro   
* `when not targeted by enemy`   
      _buffCondition:_ When Not Holding Aggro   

* `after using [BATTLE SKILL]`   


#### META FIELD "all:" 

* If talent/buff is party-wide:
>>> all: true   

* If talent/buff is conditional:    
>>> all: Attackers   
>>> all: Invokers   
>>> all: Short Range Weapons   
>>> all: Long Range Weapons

* If talent/buff has multiple conditionals:  
>>> all: Attackers/All Defenders   
>>> all: Invokers/All Healers/All Long Range Weapons   
>>> all: Enemies   

* If talent/buff has multiple conditionals that include self:   
>>> all: Attackers/Self   
>>> all: Long Range Weapons/All Sharpshooters/Self   


#### META FIELD "shortEffects:"

"shortEffects" allows you to optionally condense a multi-part talent or rush description so that it is shorter and easier to read when a character entry is pulled up on the app or the Discord. **Standard meta fields for each unique buff must still be filled in as usual.** Note that duration and party/self conditionals must be included in a shortEffects description.   

>>> AP cost -80% and symbology cast time -80% (Self/10s)   

>>> Recovers 50% HP, and ATK damage dealt +30% (All Party/20s)   

>>> No flinching when casting symbology (Self/40s), and AP recovery +50% (All Party/30s)   

>>> DEF +30% (All Party/20s) and DEF -30% (All Enemies/20s)   




