# Gavania Series Status Effects

These are various status effects that appear in various Gavania games. If a status has an exclusive game appearance, it will be stated as such. If moves are listed with the action called Cannot Move, it means the inflicted can not select any actions until the effect wears off.

Priority of a state more or less labels what is read first, from 100 to 0. 100 priority being always looked at first, with 0 being what's read last.

List is (mostly) sorted by internal State ID, aside from Global Effects and game specific effects for convenience.

## Gavania Prequel Trilogy:

* Global Effects: (Effects all allies AND enemies) (REMOVED as of ?.?T)
    - Priority: 20
    - Effects:
      - Natural Hp Regen: +0.4%
      - Natural Mp Regen: +2%

* Down: (When you are at 0 Hp)
    - Priority: 100
    - Effects:
      - Xp Bonus: 0.8x

* Immortal: (Bosses only)
    - Priority: 0
    - Effects:
      - Immunity to Down State.

* Guard: (From Guard command)
    - Priority: 0
    - Effects:
      - Physical Damage Taken, Magic Damage Taken: 0.5x
      - Critical Evasion: +30%
      - Stat Debuff Immunity to: MHP, MMP, STR, END, INT, WIL, AGI, DCE.

* Dodging:
    - Priority: 25
    - Effects:
      - Physical Evasion, Critical Evasion, Magic Evasion: 100%

* Parry All:
    - Priority: 25
    - Effects:
      - Counter Rate, Reflection Rate: 200%
      - STR and INT multiplied by 2x. (In this context, it is for doubling the damage the countered attack would normally deal.)

* Dodging x:
    - Priority: 26
    - Effects:
      - Physical Evasion, Critical Evasion, Magic Evasion: 200%

* Parry All x:
    - Priority: 26
    - Effects:
      - Counter Rate, Reflection Rate: 200%
      - STR and INT multiplied by 2.5x. (In this context, it is for over doubling the damage the countered attack would normally deal.)

* Shattering:
    - Priority: 27
    - Effects:
      - Counter Rate: 200%,
      - Reflection Rate: 100%
      - STR multiplied by 3x, INT multiplied by 0.5x. (Much stronger physical counter, much weaker magical reflector.)

* Mirror Shattering:
    - Priority: 27
    - Effects:
      - Counter Rate: 100%,
      - Reflection Rate: 200%
      - INT multiplied by 3x, STR multiplied by 0.5x. (Much stronger magical reflector, much weaker physical counter.)

* Parry Physical:
    - Priority: 27
    - Data:
      - Turns: 2-2
    - Effects:
      - Counter Rate: 100%
      - STR multiplied by 1.5x. (In this context, it is for increasing the damage the countered attack would normally deal.)

* Parry Magical:
    - Priority: 27
    - Data:
      - Turns: 2-2
    - Effects:
      - Reflection Rate: 100%
      - Int multiplied by 1.5x. (In this context, it is for increasing the damage the reflected attack would normally deal.)

* Clearance:
    - Priority: 87
    - Data:
      - Turns: 2-2
    - Effects:
      - MP Cost Rate: 50%

* Savy:
    - Priority: 86
    - Data:
      - Turns: 2-2
    - Effects:
      - MP Cost Rate: 75%
      - Bonus Effect: Double Gold Drops.
      - Bonus Effect: Double Item Count Drops.
    - Overworld:
      - When the leader (Maryhyme, Mahzim, or Quen) has this status, shops sell their items for a 10% discount.

* Mental Breakdown:
    - Priority: 91
    - Data:
      - Turns: 3-6
      - Remove by Damage: 25%
      - Restriction: Attack an Enemy
    - Effects:
      - Natural Hp Regen: -2%
      - Strength: 2x
      - Intelligence: 2x
      - Agility: 1.5x
      - Auto Battle

* Burn:
    - Priority: 50
    - Data:
      - Actions: 2-4
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Natural Hp Regen: -4%
      - Strength: 0.85x
      - Intelligence: 0.85x
      - Agility: 0.9x

* Frozen:
    - Priority: 50
    - Data:
      - Turns: 2-4
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Natural Hp Regen: -1%
      - Strength: 0.9x
      - Intelligence: 0.9x
      - Agility: 0.75x
      - Physical Evasion, Critical Evasion, Magic Evasion: -20%
      - Pyro Defense: -20%
      - Electro Defense: -20%
      - Physical, Magical, Floor Damage taken: +15%

* Paralysis:
    - Priority: 50
    - Data:
      - Turns: 2-2
      - Remove by Damage: 0%
      - Restriction: Cannot Move
    - Effects:
      - Agility: 0.7x
      - Physical Evasion, Magic Evasion: -100%
      - Critical Evasion: -20%
      - Counter Rate, Magic Reflection: -100%

* Soaked:
    - Priority: 50
    - Data:
      - Actions: 2-4
      - Remove by Damage: 0%
    - Effects:
      - Endurance: 0.85x
      - Willpower: 0.85x
      - Agility: 0.9x
      - Electro Defense: -30%
      - Physical, Magical, Floor Damage taken: +10%

* Stun:
    - Priority: 55
    - Data:
      - Actions: 1-1
      - Remove by Damage: 0%
      - Restriction: Cannot Move
    - Effects:
      - Endurance: 0.5x
      - Willpower: 0.5x
      - Agility: 0.8x
      - Physical Evasion, Magic Evasion: -100%
      - Critical Evasion: -20%

* Poison:
    - Priority: 45
    - Data:
      - Actions: 2-4
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Natural Hp Regen: -3%
      - Natural Mp Regen: -7%
      - Agility: 0.9x

* Crippled:
    - Priority: 60
    - Data:
      - Turns: 2-4
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Strength: 0.8x
      - Endurance: 0.9x
      - Intelligence: 0.8x
      - Willpower: 0.9x
      - Agility: 0.8x
      - Dice: 0.9x

* Confused:
    - Priority: 45
    - Data:
      - Actions: 2-3
      - Remove by Damage: 0%
      - Restriction: Attack Anyone
    - Effects:
      - Agility: 0.9x

* Blinded:
    - Priority: 47
    - Data:
      - Turns: 2-4
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Physical Evasion, Magic Evasion, Critical Rate, Hit Rate: -50%
      - Critical Evasion: -20%

* Deranged:
    - Priority: 47
    - Data:
      - Actions: 2-3
      - Remove by Damage: 0%
      - Restriction: Attack an Ally
    - Effects:
      - Strength: 1.33x
      - Intelligence: 1.33x
      - Agility: 0.8x
      - Dice: 0.5x
      - Natural Hp Regen: -3%
      - Physical Evasion, Critical Evasion, Magic Evasion, Critical Rate: -20%

* Crushed:
    - Priority: 47
    - Data:
      - Turns: 1-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Agility: 0.7x
      - Seal Skill Type: Physical
      - Physical Damage taken: 2x
      - Magic Damage taken: 2x

* Decay:
    - Priority: 47
    - Data:
      - Actions: 2-4
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Agility: 0.75x
      - Dice: 0x
      - Natural Hp Regen: -5%
      - Natural Mp Regen: -5%
      - Physical, Magical, Floor Damage taken: +20%

* Focused:
    - Priority: 80
    - Data:
      - Turns: 3-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Hit Rate: +10%
      - Evasion, Crit Evasion, Magical Evasion: +10%
      - XP Bonus: 1.1x
      - Immunity: Stun, Confused, Deranged, Charmed, Flinch.

* Charmed:
    - Priority: 49
    - Data:
      - Actions: 3-5
      - Remove by Damage: 0%
      - Restriction: Attack an Ally
    - Effects:
      - Strength: 1.2x
      - Intelligence: 1.2x
      - Agility: 0.9x
      - Hit Rate: +20%

* Bleeding:
    - Priority: 40
    - Data:
      - Turns: 3-8
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Strength: 0.9x
      - Endurance: 0.9x
      - Intelligence: 0.9x
      - Willpower: 0.9x
      - Agility: 0.9x
      - Dice: 0.9x
      - Crit Evasion: -10%
      - Natural Hp Regen: -2%
      - Natural Mp Regen: -4%
      - Charge Regen: +2%

* Flinch:
    - Priority: 54
    - Data:
      - Turns: 1-1
      - Remove by Damage: 0%
      - Restriction: Cannot Move
    - Effects:
      - Agility: 0.9x
    - Note: Mainly used on skills to reset progress in a turn.

* Sated:
    - Priority: 93
    - Data:
      - Actions: 4-7
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Strength: 1.1x
      - Endurance: 1.1x
      - Intelligence: 1.1x
      - Willpower: 1.1x
      - Agility: 1.1x
      - Dice: 1.1x
      - Natural Hp Regen: 1%
      - Natural Mp Regen: 1%

* Auto Revival:
    - Priority: 99
    - Data:
      - Turns: Infinite
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Revives on Down with 20% of max HP.

* Enduring:
    - Priority: 60
    - Data:
      - Turns: Infinite
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Makes it impossible to be killed in a single hit, setting your HP on a fatal blow. You will get Downed when hit at 1 HP.

* Invigorated:
    - Priority: 70
    - Data:
      - Actions: 4-4
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Strength: 1.3x
      - Intelligence: 1.3x
      - Crit Rate: +10%

* Softened:
    - Priority: 70
    - Data:
      - Turns: 3-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Endurance: 0.7x
      - Willpower: 0.7x
      - Crit Evasion: -10%

* Expedited:
    - Priority: 70
    - Data:
      - Actions: 4-4
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Agility: 1.3x
      - Physical Evasion, Critical Evasion, Magic Evasion: 15%

* Flunky:
    - Priority: 70
    - Data:
      - Actions: 4-4
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Dice: 1.3x
      - Hit Rate, Critical Rate: 15%

* Enraged:
    - Priority: 52
    - Data:
      - Actions: 4-4
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Strength: 1.3x
      - Intelligence: 1.3x
      - Agility: 1.3x
      - Endurance: 0.66x
      - Willpower: 0.66x
      - Physical Evasion, Critical Evasion, Magic Evasion.: -20%

* Weak HP Regen:
    - Priority: 65
    - Data:
      - Turns: 3-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Natural Hp Regen: 4%

* HP Regen:
    - Priority: 65
    - Data:
      - Turns: 3-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Natural Hp Regen: 7%

* Strong HP Regen:
    - Priority: 65
    - Data:
      - Turns: 3-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Natural Hp Regen: 10%

* Weak MP Regen:
    - Priority: 65
    - Data:
      - Turns: 3-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Natural Mp Regen: 4%

* MP Regen:
    - Priority: 65
    - Data:
      - Turns: 3-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Natural Mp Regen: 7%

* Strong MP Regen:
    - Priority: 65
    - Data:
      - Turns: 3-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Natural Mp Regen: 10%

* Weak Charge Regen:
    - Priority: 65
    - Data:
      - Turns: 3-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Natural Charge Regen: 4%

* Charge Regen:
    - Priority: 65
    - Data:
      - Turns: 3-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Natural Charge Regen: 7%

* Charge Regen:
    - Priority: 65
    - Data:
      - Turns: 3-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Natural Charge Regen: 10%

* Substitute: (Unused)
    - Priority: 80
    - Data:
      - Turns: Infinite
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Guards against damage from an ally if the ally has less HP than the user.

* Slowed:
    - Priority: 70
    - Data:
      - Turns: 3-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Agility: 0.7x
      - Physical Evasion, Critical Evasion, Magic Evasion: -20%

* Enfeeble:
    - Priority: 70
    - Data:
      - Turns: 3-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Strength and Intelligence: 0.7x
      - Crit Rate: -10%

* Rigidify:
    - Priority: 70
    - Data:
      - Actions: 4-4
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Endurance and Willpower: 1.25x
      - Crit Evasion: +10%

* Hapless:
    - Priority: 70
    - Data:
      - Turns: 3-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Dice: 0.5x
      - Hit Rate: -20%
      - Crit Rate: -20%

* Taunt: 
    - Priority: 87
    - Data:
      - Actions: 2-5
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Disables the use of Status and Unique moves.

* Safeguard:
    - Priority: 99
    - Data:
      - Actions: 3-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Grants immunity towards all negative statuses. Self-Inflicted included.

* Unfazed:
    - Priority: 99
    - Data:
      - Actions: 3-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Grants immunity towards all negative stat debuffs. Self-Inflicted included.

* Provoke:
    - Priority: 11
    - Data:
      - Actions: 4-4
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Forced to attack the caster that caused this status.

* Hemorift:
    - Priority: 95
    - Data:
      - Turns: Infinite
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Strength: 0.8x
      - Endurance: 0.8x
      - Intelligence: 0.8x
      - Willpower: 0.8x
      - Agility: 0.8x
      - Dice: 0.5x
      - Crit Evasion: -20%
      - Natural Hp Regen: -3%
      - Natural Mp Regen: -5%
      - Charge Regen: +3%

* Learning:
    - Priority: 93
    - Data:
      - Actions: 3-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - XP Gains +25%

* Pressing:
    - Priority: 75
    - Data:
      - Actions: 3-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - STR + 15%
      - INT + 15%
      - XP Gains +15%
      - Immunity: Stun, Flinch.

* Investigating:
    - Priority: 75
    - Data:
      - Actions: 4-4
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - AGI + 15%
      - DCE + 15%
      - XP Gains +15%
      - Immunity: Enfeeble, Softened.

* Dark Curse:
    - Priority: 99
    - Data:
      - Actions: Infinite (Until battle end)
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - MHP, MMP, STR, END, INT, WIL, AGI, DCE: -10%
      - Hit Rate, Physical Evasion, Magic Evasion, Crit Evasion: -10%
      - Crit Rate, Counter Chance, Reflection Chance: -10%
      - Guard Effect, Item Bonus, Healing Bonus: -10%
      - Physical, Magical, and Floor damage taken: +10%
      - Natural HP, MP and CP regeneration: -3%
      - MP Costs: 1.1x Increased
      - CP Charge Rate: 0.9x Decreased

* Foresight:
    - Priority: 98
    - Data:
      - Actions: 4-4
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Physical Evasion, Magic Evasion: 100%
      - Critical Evasion: +30%
      - AGI: +30%
      - Recovery Time: -20%

* {Element} Reforce:
    - Priority: 37
    - Data:
      - Actions: 2-2
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Deals double damage of that element next turn and increases the attack state rate of that element's corresponding status ailment to 100%. Ie: Pyro Reforce doubles pyro damage and increases the chance of typeless attacks to cause burn by 100%.

* Weak Absorb Barrier:
    - Priority: 35
    - Data:
      - Turns: Infinite
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Grants a barrier with a certain amount of HP based on the caster's HP and the target's Endurance and Willpower stat.
      - Barrier's HP's Formula: (user.mhp * 0.2) + (target.def * 0.1) + (target.mdf * 0.1)
      - Barrier's HP's Formula in English: 20% of the max HP of the Caster, and 10% of both the target's Endurance and Willpower stat.

* Basic Absorb Barrier:
    - Priority: 35
    - Data:
      - Turns: Infinite
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Grants a barrier with a certain amount of HP based on the caster's HP and the target's Endurance and Willpower stat.
      - Barrier's HP's Formula: (user.mhp * 0.3) + (target.def * 0.1) + (target.mdf * 0.1)
      - Barrier's HP's Formula in English: 30% of the max HP of the Caster, and 10% of both the target's Endurance and Willpower stat.

* Strong Absorb Barrier:
    - Priority: 35
    - Data:
      - Turns: Infinite
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Grants a barrier with a certain amount of HP based on the caster's HP and the target's Endurance and Willpower stat.
      - Barrier's HP's Formula: (user.mhp * 0.4) + (target.def * 0.1) + (target.mdf * 0.1)
      - Barrier's HP's Formula in English: 40% of the max HP of the Caster, and 10% of both the target's Endurance and Willpower stat.

* Amazing Absorb Barrier:
    - Priority: 35
    - Data:
      - Turns: Infinite
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Grants a barrier with a certain amount of HP based on the caster's HP and the target's Endurance and Willpower stat.
      - Barrier's HP's Formula: (user.mhp * 0.5) + (target.def * 0.1) + (target.mdf * 0.1)
      - Barrier's HP's Formula in English: 50% of the max HP of the Caster, and 10% of both the target's Endurance and Willpower stat.

* Weak Null Barrier:
    - Priority: 35
    - Data:
      - Turns: Infinite
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Grants a barrier that blocks a certain number of hits, regardless of the attack's damage.
      - Nullify Points: 2

* Basic Null Barrier:
    - Priority: 35
    - Data:
      - Turns: Infinite
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Grants a barrier that blocks a certain number of hits, regardless of the attack's damage.
      - Nullify Points: 3

* Strong Null Barrier:
    - Priority: 35
    - Data:
      - Turns: Infinite
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Grants a barrier that blocks a certain number of hits, regardless of the attack's damage.
      - Nullify Points: 4

* Amazing Null Barrier:
    - Priority: 35
    - Data:
      - Turns: Infinite
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Grants a barrier that blocks a certain number of hits, regardless of the attack's damage.
      - Nullify Points: 5

* Go Again: (Unused)
    - Priority: 27
    - Data:
      - Turns: 1-1
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Strike Attack Hit Bonus: +1
      - Attacking Turns: +100%

* Invincibility: 
    - Priority: 50
    - Data:
      - Turns: 1-1
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Physical Damage Taken, Magical Damage Taken, Floor Damage Taken: 0x

* Invincibility: 
    - Priority: 50
    - Data:
      - Turns: 2-2
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Physical Damage Taken, Magical Damage Taken, Floor Damage Taken: 0x

* Formless Shield:
    - Priority: 99
    - Data:
      - Actions: 5-5
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Typeless Damage, Arcane Damage: 0x

* Rested: (Mages of Gavania Exclusive)
    - Priority: 99
    - Data:
      - Turns: Infinite
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Strength: 1.15x
      - Endurance: 1.15x
      - Intelligence: 1.15x
      - Willpower: 1.15x
      - Agility: 1.15x
      - Luck: 1.15x
      - Natural Hp Regen: +2%
      - Natural Mp Regen: +1%
      - Crit Rate: +5%
      - Xp Bonus: 1.15x

* Tired: (Mages of Gavania Exclusive)
    - Priority: 98
    - Data:
      - Turns: Infinite
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Strength: 0.9x
      - Endurance: 0.9x
      - Intelligence: 0.9x
      - Willpower: 0.9x
      - Agility: 0.9x
      - Luck: 0.9x
      - Natural Mp Regen: -0.5%

* Very Tired: (Mages of Gavania Exclusive)
    - Priority: 98
    - Data:
      - Turns: Infinite
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Strength: 0.8x
      - Endurance: 0.8x
      - Intelligence: 0.8x
      - Willpower: 0.8x
      - Agility: 0.8x
      - Luck: 0.8x
      - Natural Mp Regen: -1%

* Extremely Tired: (Mages of Gavania Exclusive)
    - Priority: 98
    - Data:
      - Turns: Infinite
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Strength: 0.7x
      - Endurance: 0.7x
      - Intelligence: 0.7x
      - Willpower: 0.7x
      - Agility: 0.7x
      - Luck: 0.7x
      - Natural Mp Regen: -2%

* Tainted:
    - Priority: 99
    - Data:
      - Actions: 3-5
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Cannot be granted any stat buffs.
      - Cannot be granted any non-special positive effects.
        - Exceptions to the above: 
          - Formless Shield
          - Submission
          - Mental Breakdown
          - Foresight
          - Arcsuit
          - Aero Form
          - System Repair
          - Overclocked
          - Go Again

* Vulnerable:
    - Priority: 99
    - Data:
      - Action: 1-1
      - Remove by Damage: 100%
      - Restriction: Cannot Move
    - Effects:
      - Agility: 0.2x
      - Physical Evasion, Magic Evasion: -100%
      - Critical Evasion: -30%
      - Physical Damage taken: 3x
      - Magic Damage taken: 3x

* Gamer: (Hunters of Gavania Exclusive) (TEMP Name)
    - Priority: 89
    - Data:
      - Turns: 1-1
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Strength: 1.1x
      - Intelligence: 1.1x
      - Unleash Chance: +100%

* Overclocked: (Dragonica Exclusive)
    - Priority: 95
    - Data:
      - Turns: Infinite
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Max HP: 0.6x
      - Strength: 1.3x
      - Intelligence: 1.3x
      - Agility: 1.3x
      - Dice: 1.3x

* System Repair: (Dragonica Exclusive)
    - Priority: 93
    - Data:
      - Turns: 3-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Natural Hp Regen: 5%

* Urgent Shielding: (Dragonica Exclusive)
    - Priority: 98
    - Data:
      - Turns: 2-2
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Physical Damage Taken, Magical Damage Taken, Floor Damage Taken: 0x

* Charged Weapons: (Dragonica Exclusive)
    - Priority: 81
    - Data:
      - Turns: Infinite
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Strength and Intelligence: 1.25x
      - Endurance and Willpower: 0.85x

* Charged Shielding: (Dragonica Exclusive)
    - Priority: 81
    - Data:
      - Turns: Infinite
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Strength and Intelligence: 0.85x
      - Endurance and Willpower: 1.25x

* Charged Healing: (Dragonica Exclusive)
    - Priority: 81
    - Data:
      - Turns: Infinite
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Strength, Endurance, Intelligence, Willpower, Agility, Dice: 0.88x
      - Natural Hp Regen: +8%
      - Natural Mp Regen: +5%
      - Recovery Effect: 1.15x
      - Pharmacology: 1.15x

* Charged Mobility: (Dragonica Exclusive)
    - Priority: 81
    - Data:
      - Turns: Infinite
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Agility: 1.35x
      - Strength, Endurance, Intelligence, Willpower: 0.85x
      - Evasion Rate, Crit Evasion, Magic Evasion: +20%

* Charged Forevermore: (Dragonica Exclusive)
    - Priority: 82
    - Data:
      - Turns: Infinite
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Strength, Endurance, Intelligence, Willpower, Agility: 1.15x
      - Dice: 2x
      - Evasion Rate, Crit Evasion, Magic Evasion: +10%
      - Physical Damage Taken, Magical Damage Taken, Floor Damage Taken: 2x
