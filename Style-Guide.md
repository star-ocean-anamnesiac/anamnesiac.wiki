There be dragons here. 

Please don't hesitate to make suggestions for improvement!

***

#### _To discuss and resolve:_  

* 


***
### THE STYLE GUIDE  

For simplicity and in order to minimize confusion, this style guide generally (though not always) follows in-game descriptions and conventions. Major changes or edits should not be made without discussion and consensus.  

* We use **sentence letter case**. Only the first letter of the sentence and proper nouns (character and skill names) are capitalized, and a period/stop is not necessary:   
>>> Critical hit chance +50% and critical damage dealt +30% when hitcount is >100     

* Primary stats are abbreviated as in-game: ATK, INT, DEF, HP, HIT, GRD

* Other buffs and parameters are written out:   
>>> Single target damage   
>>> Stun rate   

* Stat/buff is written first, then number:   
>>> ATK +25%   
>>> Single target damage +30%   
>>> Critical hit chance +15%

* Conditionals (hitcount, HP, positioning, etc.) are written last:   
>>> ATK +50% when HP is 100%
>>> INT +50% when hitcount is >100  
>>> Damage taken -20% at short range   

* Note that 'buff' and 'element' meta fields require exact phrasing and letter case.   

* When a **colon** ( : ) is used in a description, the sentence must be enclosed in quotation marks:
>>> "Damage dealt +20% by YoRHa Arms: Two"   


#### _WE USE:_   

* `[PRIMARY STAT]* +00%`      
`[PRIMARY STAT]* +00% after using [BATTLE SKILL]`   
*`ATK` `INT` `DEF` `HP` `HIT` `GRD`   
      _buff:_ ATK, INT, DEF, HP, HIT, GRD   

* `[PRIMARY STAT]* -00%`    
*`ATK` `INT` `DEF` `HIT` `GRD`   
      _buff:_ ATK Reduction, INT Reduction, DEF Reduction, HIT Reduction, GRD Reduction   
      _buff:_ Enemy ATK Reduction, Enemy INT Reduction, Enemy DEF Reduction, Enemy HIT Reduction, Enemy GRD Reduction         
* `[PRIMARY STAT]* -00% when hit by [BATTLE SKILL]`   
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
`Damage dealt +00% when using charge assault`   
      _buff:_ Damage   

* `Damage taken -00%`   
      _buff:_ Damage Taken Reduction   
* `Damage taken +00% when hit by [BATTLE SKILL]`   
      _buff:_ Enemy Damage Taken   

* `Elemental damage dealt +00%`   
      _buff:_ Elemental Damage
      _notes:_ Game uses "All element damage dealt" or "All elemental damage dealt"   
* `[ElEMENT]* damage dealt +00%`   
*`Fire` `Ice` `Light` `Dark` `Lightning` `Earth` `Wind`   
      _buff:_ Fire Damage, Ice Damage, Light Damage, Dark Damage, Lightning Damage, Earth Damage, Wind Damage   
* `[ElEMENT]* damage taken -00%`   
*`Fire` `Ice` `Light` `Dark` `Lightning` `Earth` `Wind`   
      _buff:_ Fire Damage Reduction, Ice Damage Reduction, Light Damage Reduction, Dark Damage Reduction, Lightning Damage Reduction, Earth Damage Reduction, Wind Damage Reduction         

* `Damage dealt to [RACE]* +00%`   
      *`beasts` `birds` `divinities` `dragons` `humanoids` `insects` `machines` `plants` `undead`   
      _buff:_ Damage To Beasts, Damage To Birds, Damage To Divinities, Damage To Dragons, Damage To Humans, Damage To Insects, Damage To Machines, Damage To Plants, Damage to Undead   
      _notes:_ Racial buffs require an additional meta field; see META FIELD: "slayer:" at end of guide   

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
* `Critical damage dealt`   
      _buff:_ Crit Damage      


* `Absorbs 00% of damage dealt by normal attacks as HP`   
`Absorbs 00% of damage dealt by skills as HP`   
      _notes:_ Also known as "lifesteal"   

* `Recovers 00% of max HP`   
`Recovers 00% of max HP every 00 seconds`   
* `Recovers 00% HP every 00 second(s) during charge assault standby` 


* `No flinching when taking damage of 00% of max HP or less`   
`No flinching when taking damage of 00% of max HP or less during an air attack`   
`No flinching when casting symbology`   
`No flinching when attacking`   
`No flinching after using [BATTLE SKILL]`   
      _notes:_ Also known as "anti-flinch" or "super armor"   

* `00% chance of surviving a lethal attack when at 00% of max HP or more`   
      _notes:_ Also known as "guts"   


* `Movement speed`  

* `Evasion speed`  
* `Evasion distance`   

* `Evasion possible during air attacks`   
      _notes:_ Also known as "air dodge"   

* `Nullifies charge assault critical damage penalty`   

* `Cancel bonus starts at 150% when using charge assault`  
* `Cancel bonus goes up 1 level every 0.5 seconds during charge assault standby`   

* `Nullifies rush gauge reduction fields`   
`Nullifies movement rate reduction fields`   
`Nullifies AP recovery reduction fields`   
`Nullifies AP recovery/movement rate reduction fields`    

* `Nullifies status ailments`    
* `Nullifies [STATUS]*` `Nullifies [STATUS]* for 00 seconds`    
* `00% chance to nullify [STATUS]*`    
*`curse` `freeze` `paralysis` `poison` `silence`   
      _note:_ Duration must be manually written out in Talent descriptions   

* `Rush combo damage`   
* `Rush combo damage +00% when battle timer is >00 seconds` ?
      _meta:_ Rush Damage   
      _notes:_ Game uses "Rush combo damage" or "Rush mode damage"   

* `Rush gauge quota`   

* `Rush gauge fills 00% every 00 second(s)`  
* `Rush gauge fills 00% when using [BATTLE SKILL]`  
* `Rush gauge fills by a small amount when using [BATTLE SKILL]` 

* `Imbues attacks with [element]*`   
*`fire` `ice` `light` `dark` `lightning` `earth` `wind`   
   
* `Attacks have 00% chance to inflict [STATUS]*`   
*`curse` `freeze` `paralysis` `poison` `silence`   
      _buff:_ Curse Attack Chance, Freeze Attack Chance, Paralysis Attack Chance, Poison Attack Chance, Silence Attack Chance

* `Repel`   
* `Taunt`   

* `Hitcount timer +00 second(s)`   
_notes:_ Game uses "Hit counter"   

* `Hitcount starts at 00`   
 
* `Buff effect of [SKILL] increases to +00%`

* `Able to heal over max HP`  
* `Gains up to 10,000 HP over max HP`    

#### CONDITIONALS* 
*The meta field 'buffCondition' does not require exact phrasing and letter case, but consistency is still helpful.    

* `at short range`   
      _buffCondition:_ Short Range   
* `at long range`   
      _buffCondition:_ Long Range
* `when behind target`   
      _buffCondition:_ Behind Target   
* `when in front of target`   
      _buffCondition:_ In Front of Target   

* `when HP is 100%`   
      _buffCondition:_ HP is 100
* `when HP is under 00%` ?  

* `when hitcount is >00`   
      _buffCondition:_ Hit Count > 00   
      _notes:_ Game uses "at 00 hits"   

* `when skill chain is >00`   
      _buffCondition:_ Skill Chain 00+ ?   
      _notes:_ Game uses "during 00 skill chain or more" and "during 00 skill combos or more"   

* `when targeted by enemy`   
      _buffCondition:_ When Holding Aggro   
* `when not targeted by enemy`   
      _buffCondition:_ When Not Holding Aggro   
* `when [CHARACTER] is at short range`   

* `after using [BATTLE SKILL]`   
* `when using [BATTLE SKILL]`   
* `when hit by [BATTLE SKILL]`  

* `when attacking`   
* `when casting symbology`  

* `when using charge assault`   

* `when stunned`   

* `when [STATUSed]*`  
*`cursed` `frozen` `paralyzed` `poisoned` `silenced`   

* `on perfect dodge`  
      _notes:_ Games uses "when damage is nullified by evading"   


#### META FIELD "all:" 

* If talent/buff is party-wide:
>>> all: true   

* If talent/buff is conditional:    
>>> all: Attackers   
>>> all: Invokers   
>>> all: Short Range Weapons   
>>> all: Long Range Weapons

* If talent/buff has multiple conditionals:  
>>> all: Attackers/Defenders   
>>> all: Invokers/Healers/Long Range Weapons   
>>> all: Enemies   

* If talent/buff has multiple conditionals that include self:   
>>> all: Attackers/Self   
>>> all: Long Range Weapons/Sharpshooters/Self   


#### META FIELD "shortEffects:"

Use of "shortEffects" is **optional**. It allows you to condense a multi-part Talent or Rush description so that it is shorter and easier to read when viewed on the app or the Discord. **Standard meta fields for each unique buff must still be filled in as usual.** Note that when applicable, duration and party/self/enemy conditionals must be included in a shortEffects description.   
For Talents, it is generally preferable to list unique buffs separately for clarity, but there will be times when this is not practical.   

>>> AP cost -80% and symbology cast time -80% (Self)   

>>> Recovers 50% of max HP and ATK damage dealt +30% (Party/20s)   

>>> No flinching when casting symbology (Self/40s) and AP recovery +50% (Party/30s)   

>>> DEF +30% (Party/20s) and DEF -30% (Enemies/20s)   

>>> Critical hit chance +10%/+20%/+30% when hitcount is >100/>150/>200 (Party)   

>>> Critical hit chance and critical damage dealt +20% when hitcount is >100 (Party)

>>> ATK/INT +30%/60% when hitcount is >100/>250 (Attackers)    


#### META FIELD "buffs:"   

When a Talent or Rush features multiple buffs that share the same number value, the meta field can be written in a shorthand version:   

*       - desc: ATK/INT/DEF/HIT/GRD +20% when hitcount is >100 
          meta:
            priority: 3
            buffs:
              - ATK
              - INT
              - DEF
              - HIT
              - GRD		
            buffCondition: Hit Count > 100			 
            buffValue: 20

#### META FIELD "slayer:"  
Indented to line up with _desc_ or _meta_:  
   
*         slayer: [RACE]* 
          slayerPct: 00
  
             *`Beast` `Bird` `Divinity` `Dragon` `Human` `Insect` `Machine` `Plant` `Undead`   