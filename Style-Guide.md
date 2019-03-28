There be dragons here. 

**WIP!!!** Working on organization, in particular. Please don't hesitate to make suggestions for improvement!


### To discuss and resolve:

**Sentence case vs. title case / German-style sentence case**

   _Example of sentence case:_ The cow jumped over the moon
      (Only the first word capitalized, with exceptions for proper nouns, e.g. character/attack names, acronyms)

   _Example of title case:_ The Cow Jumped Over the Moon
      (All significant words capitalized)

   _Example of German-style sentence case:_ The Cow jumped over the Moon
      (All nouns are capitalized)

   Alnilam is strongly for sentence case because she feels it 
      * has a cleaner look
      * is easier to read
      * is easier to use and keep consistent, especially for new contributors
   and also because title case and German-style sentence case drive her crazy, but she is open to discussion.

**"Critical hit chance" vs. "Critical rate"**
   Notes: Game uses 'Critical hit chance'

**"Stun chance" vs. "Stun rate"**

**"silence" vs. "seal" **


***

In order to minimize confusion, this style guide generally (but not always) follows in-game descriptions and conventions. 

* Primary stats are abbreviated as in-game: ATK, INT, DEF, HP, HIT, GRD

* Other buffs and parameters are written out: Single target damage, Stun chance

* The stat/buff is written first, then number: ATK +25%, Single target damage +25% 

* Conditionals (hitcount, HP) are written last: ATK +50% when at 100% HP, INT +50% when hitcount is 100 or more, Damage taken -50% at short range



We use:

* `ATK` `INT` `DEF` `HP` `HIT` `GRD`
      Meta: ATK, INT, DEF, HP, HIT, GRD

* `ATK damage dealt`  `INT damage dealt`
      Meta: ATK Damage, INT Damage
* `ATK damage taken`  `INT damage taken
      Meta: ATK Damage Taken Reduction, INT Damage Taken Reduction
* `Damage dealt`
      Meta: Damage
* `Elemental damage dealt`
      Notes: Game uses "All element damage dealt" or "All elemental damage dealt"
* `Fire damage dealt`
* `Dark damage dealt`
* `Ice damage dealt`
* `Light damage dealt`
* `Lightning damage dealt`

* Multiple target damage
      Meta: Multiple Target Damage
      Notes: Game often uses "Damage dealt to 
* Single target damage
      Meta: Single Target Damage
      Notes: Game uses "Damage dealt to a single enemy" or sometimes "Single-target damage"

* `AP cost`
      Meta: AP Cost Reduction
      Notes: Game sometimes uses "AP consumption"
* `AP recovery`
      Meta: AP Recovery
      Notes: Game uses 'AP recovery speed'
* `Normal attack AP recovery`
      Meta: AP Recovery From Normal Attacks
* `Evasion AP cost`
      Notes: Game often uses "Agility AP consumption"

* `Symbology cast time`
      Meta: Cast Time Reduction _need to add Mavelle's cast time increase_
      Notes: Game uses "Symbol invoking time"

* `Critical hit chance`
      Meta: Crit Rate
* `Critical damage`
      Meta: Critical
      Notes: Games uses `Critical hit damage dealt`


* `Absorbs 00% of damage dealt by normal attacks as HP`
      Notes: Also known as "lifesteal"

* `Recovers +00% HP`
* `Recovers +00% HP every 00 seconds 
* `Recovers +00% HP every 00 second(s) during charge assault standby


* `No flinching when taking damage of 00% HP or less`
      Notes: Also known as "anti-flinch" or "super armor"

* `00% chance of surviving a lethal attack at 00% HP or more`
      Notes: Also known as "guts"


* `Movement rate`?

* `Evasion rate` ?
* `Evasion distance` ?

* `Evasion possible during air attacks`
      Notes: Also known as "air dodge"

* `Nullifies critical damage penalty during charge assault'

* `Nullifies Rush Gauge Reduction Fields`
* `Nullifies Movement Rate Reduction Fields`

* `Rush combo damage`
* `Rush gauge quota`

* `Attacks have 00% chance to inflict curse/freeze/paralysis/poison/silence`
      Meta: Curse Attack Chance, Freeze Attack Chance, etc.

* `Repel`
* `Taunt`



CONDITIONALS: POSITIONING

* `at short range`
      buffCondition: Short Range
* `at long range`
      buffCondition: Long Range
* `when behind target
      buffCondition: Behind Target
* `when in front of target`
      buffCondition: In Front of Target


CONDITIONALS: OTHER

* `when hitcount is 00 or more`
      Notes: Game uses "at 00 hits"

* `when skill chain is 3 or more`
      Notes: Game uses "during 00 skill chain or more" and "during 00 skill combos or more"

* `when targeted by enemy`
      Meta: When Holding Aggro
* `when not targeted by enemy`
      Meta: When Not Holding Aggro
