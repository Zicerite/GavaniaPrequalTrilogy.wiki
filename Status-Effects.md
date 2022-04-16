# Gavania Series Status Effects

These are various status effects that appear in various Gavania games. If a status has an exclusive game appearance, it will be stated as such. If moves are listed with the action called Cannot Move, it means the inflicted can not select any actions until the effect wears off.

Priority of a state more or less labels what is read first, from 100 to 0. 100 priority being always looked at first, with 0 being what's read last.

List is sorted by internal State ID, aside from Global Effects and game specific effects for convenience.

## Gavania Prequel Trilogy:

* Global Effects: (Effects all allies AND enemies)
    - Priority: 20
    - Effects:
      - Natural Hp Regen: +0.4%
      - Natural Mp Regen: +3%

* Down: (When you are at 0 Hp)
    - Priority: 100
    - Effects:
      - Xp Bonus: 0.8x

* Immortal: (Unused)
    - Priority: 0
    - Effects:
      - Immunity to Down State.

* Guard: (From Guard command)
    - Priority: 0
    - Effects:
      - Physical Damage Taken, Magic Damage Taken: 0.5x
      - Critical Evasion: +1000%

* Dodging:
    - Priority: 25
    - Effects:
      - Physical Evasion, Critical Evasion, Magic Evasion: 100%

* Countering:
    - Priority: 25
    - Effects:
      - Counter Rate, Reflection Rate: 100%
      - STR and INT multiplied by 2x. (In this context, it is for doubling the damage the countered attack would normally deal.)

* Dodging x:
    - Priority: 26
    - Effects:
      - Physical Evasion, Critical Evasion, Magic Evasion: 200%

* Countering x:
    - Priority: 26
    - Effects:
      - Counter Rate, Reflection Rate: 200%
      - STR and INT multiplied by 2.5x. (In this context, it is for doubling the damage the countered attack would normally deal.)

* Burn:
    - Priority: 50
    - Data:
      - Turns: 2-4
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Natural Hp Regen: -4%
      - Strength: 0.85x
      - Intelligence: 0.85x
      - Agility: 0.85x

* Frozen:
    - Priority: 50
    - Data:
      - Turns: 2-4
      - Remove by Damage: 20%
      - Restriction: Cannot Move
    - Effects:
      - Natural Hp Regen: -1%
      - Agility: 0.5x
      - Physical Evasion, Critical Evasion, Magic Evasion: -100%
      - Pyro Defense: -20%
      - Electro Defense: -20%

* Paralysis:
    - Priority: 50
    - Data:
      - Turns: 2-2
      - Remove by Damage: 0%
      - Restriction: Cannot Move
    - Effects:
      - Agility: 0.7x
      - Physical Evasion, Critical Evasion, Magic Evasion: -100%

* Soaked:
    - Priority: 50
    - Data:
      - Turns: 2-3
      - Remove by Damage: 0%
    - Effects:
      - Endurance: 0.85x
      - Willpower: 0.85x
      - Agility: 0.85x
      - Electro Defense: -30%

* Stun:
    - Priority: 55
    - Data:
      - Turns: 1-1
      - Remove by Damage: 100%
      - Restriction: Cannot Move
    - Effects:
      - Endurance: 0.5x
      - Willpower: 0.5x
      - Agility: 0.5x
      - Physical Evasion, Critical Evasion, Magic Evasion: -100%

* Poison:
    - Priority: 45
    - Data:
      - Turns: 2-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Natural Hp Regen: -3%
      - Natural Mp Regen: -7%
      - Agility: 0.85x

* Crippled:
    - Priority: 60
    - Data:
      - Turns: 2-3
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
      - Turns: 2-4
      - Remove by Damage: 25%
      - Restriction: Attack Anyone
    - Effects:
      - Agility: 0.8x

* Blinded:
    - Priority: 47
    - Data:
      - Turns: 2-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Physical Evasion, Critical Evasion, Magic Evasion, Critical Rate, Hit Rate: -50%

* Deranged:
    - Priority: 47
    - Data:
      - Turns: 2-3
      - Remove by Damage: 40%
      - Restriction: Attack an Ally
    - Effects:
      - Strength: 1.25x
      - Intelligence: 1.25x
      - Dice: 0.5x
      - Natural Hp Regen: -3%
      - Physical Evasion, Critical Evasion, Magic Evasion, Critical Rate: -20%

* Crushed:
    - Priority: 47
    - Data:
      - Turns: 2-3
      - Remove by Damage: 20%
      - Restriction: None
    - Effects:
      - Agility: 0.2x
      - Seal Skill Type: Physical
      - Physical Damage taken: 2x
      - Magic Damage taken: 2x

* Decay:
    - Priority: 47
    - Data:
      - Turns: 2-4
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Agility: 0.5x
      - Dice: 0x
      - Natural Hp Regen: -5%
      - Natural Mp Regen: -5%

* Bleeding:
    - Priority: 40
    - Data:
      - Turns: 2-8
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Strength: 0.9x
      - Endurance: 0.9x
      - Intelligence: 0.9x
      - Willpower: 0.9x
      - Agility: 0.9x
      - Dice: 0.9x
      - Natural Hp Regen: -1.5%
      - Natural Mp Regen: -2.5%

* Flinch:
    - Priority: 54
    - Data:
      - Turns: 1-1
      - Remove by Damage: 0%
      - Restriction: Cannot Move
    - Effects:
      - Agility: 0.9x
    - Note: Mainly used on skills to reset progress in a turn.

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
      - Turns: 2-2
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Strength: 1.25x
      - Intelligence: 1.25x

* Softened:
    - Priority: 70
    - Data:
      - Turns: 2-2
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Endurance: 0.75x
      - Willpower: 0.75x

* Expedited:
    - Priority: 70
    - Data:
      - Turns: 3-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Agility: 1.3x
      - Physical Evasion, Critical Evasion, Magic Evasion: 15%

* Flunky:
    - Priority: 70
    - Data:
      - Turns: 3-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Dice: 1.5x
      - Hit Rate, Critical Rate: 20%

* Enraged:
    - Priority: 52
    - Data:
      - Turns: 2-5
      - Remove by Damage: 33%
      - Restriction: None
    - Effects:
      - Strength: 1.2x
      - Intelligence: 1.2x
      - Agility: 1.2x
      - Physical Evasion, Critical Evasion, Magic Evasion, Critical Rate, Hit Rate: -20%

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

* Weak Extended HP Regen:
    - Priority: 65
    - Data:
      - Turns: 3-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Natural Hp Regen: 4%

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

* Weak Extended MP Regen:
    - Priority: 65
    - Data:
      - Turns: 3-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Natural Mp Regen: 4%

* Weak Charge Regen: (Unused)
    - Priority: 65
    - Data:
      - Turns: 3-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Natural Charge Regen: 4%

* Charge Regen: (Unused)
    - Priority: 65
    - Data:
      - Turns: 3-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Natural Charge Regen: 7%

* Weak Extended Charge Regen: (Unused)
    - Priority: 65
    - Data:
      - Turns: 3-3
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Natural Charge Regen: 4%

* Substitute: (Unused)
    - Data:
      - Turns: Infinite
      - State Priority: 80
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Guards against damage from an ally if the ally has less HP than the user.

* Slowed:
    - Data:
      - Turns: 3-3
      - State Priority: 70
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Agility: 0.7x
      - Physical Evasion, Critical Evasion, Magic Evasion: -15%

* Weak Absorb Barrier:
    - Data:
      - Turns: Infinite
      - State Priority: 35
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Grants a barrier with a certain amount of HP based on the caster's HP and the target's Endurance and Willpower stat.
      - Barrier's HP's Formula: (user.mhp * 0.2) + (target.def * 0.1) + (target.mdf * 0.1)
      - Barrier's HP's Formula in English: 20% of the max HP of the Caster, and 10% of both the target's Endurance and Willpower stat.

* Basic Absorb Barrier:
    - Data:
      - Turns: Infinite
      - State Priority: 35
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Grants a barrier with a certain amount of HP based on the caster's HP and the target's Endurance and Willpower stat.
      - Barrier's HP's Formula: (user.mhp * 0.3) + (target.def * 0.1) + (target.mdf * 0.1)
      - Barrier's HP's Formula in English: 30% of the max HP of the Caster, and 10% of both the target's Endurance and Willpower stat.

* Strong Absorb Barrier:
    - Data:
      - Turns: Infinite
      - State Priority: 35
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Grants a barrier with a certain amount of HP based on the caster's HP and the target's Endurance and Willpower stat.
      - Barrier's HP's Formula: (user.mhp * 0.4) + (target.def * 0.1) + (target.mdf * 0.1)
      - Barrier's HP's Formula in English: 40% of the max HP of the Caster, and 10% of both the target's Endurance and Willpower stat.

* Amazing Absorb Barrier:
    - Data:
      - Turns: Infinite
      - State Priority: 35
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Grants a barrier with a certain amount of HP based on the caster's HP and the target's Endurance and Willpower stat.
      - Barrier's HP's Formula: (user.mhp * 0.5) + (target.def * 0.1) + (target.mdf * 0.1)
      - Barrier's HP's Formula in English: 50% of the max HP of the Caster, and 10% of both the target's Endurance and Willpower stat.

* Weak Null Barrier:
    - Data:
      - Turns: Infinite
      - State Priority: 35
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Grants a barrier that blocks a certain number of hits, regardless of the attack's damage.
      - Nullify Points: 2

* Basic Null Barrier:
    - Data:
      - Turns: Infinite
      - State Priority: 35
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Grants a barrier that blocks a certain number of hits, regardless of the attack's damage.
      - Nullify Points: 3

* Strong Null Barrier:
    - Data:
      - Turns: Infinite
      - State Priority: 35
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Grants a barrier that blocks a certain number of hits, regardless of the attack's damage.
      - Nullify Points: 4

* Amazing Null Barrier:
    - Data:
      - Turns: Infinite
      - State Priority: 35
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Grants a barrier that blocks a certain number of hits, regardless of the attack's damage.
      - Nullify Points: 5

* Rested: (Mages of Gavania Exclusive)
    - Data:
      - Turns: Infinite
      - State Priority: 99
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
    - Data:
      - Turns: Infinite
      - State Priority: 98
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
    - Data:
      - Turns: Infinite
      - State Priority: 98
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
    - Data:
      - Turns: Infinite
      - State Priority: 98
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

* Vulnerable: (Hunters of Gavania Exclusive)
    - Data:
      - Turns: 1-1
      - State Priority: 99
      - Remove by Damage: 100%
      - Restriction: Cannot Move
    - Effects:
      - Agility: 0.2x
      - Physical Evasion, Critical Evasion, Magic Evasion: -100%
      - Physical Damage taken: 3x
      - Magic Damage taken: 3x

* Gamer: (Hunters of Gavania Exclusive) (TEMP Name)
    - Data:
      - Turns: 1-1
      - State Priority: 89
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Strength: 1.1x
      - Intelligence: 1.1x
      - Unleash Chance: +100%

* Overclocked: (Dragonica Exclusive)
    - Data:
      - Turns: Infinite
      - State Priority: 95
      - Remove by Damage: 0%
      - Restriction: None
    - Effects:
      - Max HP: 0.6x
      - Strength: 1.3x
      - Intelligence: 1.3x
      - Agility: 1.3x
      - Dice: 1.3x
