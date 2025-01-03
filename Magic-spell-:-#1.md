Poing-TpTestG1:
    spell-class: ".targeted.HomingMissileSpell"
    name: "Poing-TpTestG1"
    projectile-velocity: 8
    projectile-gravity: 0
    spell: Poing-TpTestG1Pain
    tick-interval: 2
    cooldown: 19
    special-effect-interval: 1
    particle-name: spell
    particle-count: 10
    effects:
        eff1:
            position: special
            effect: particles
            horiz-spread: 0.1
            vert-spread: 0.1
            count: 10
            particle-name: blockcrack_95_0
            color: 000000
            effects:
    targeted: true
    target-players: true
    target-non-players: true
Poing-TpTestG1Pain:
    spell-class: ".targeted.PainSpell"
    damage: 11
    ignore-armor: false
    helper-spell: true
    effects:

PoingTestG1_up:
    spell-class: ".targeted.ForcetossSpell"
    horizontal-force: 0
    vertical-force: 30
    helper-spell: true
    cancel-damage: true
    effects:
         1:
          position: target
          effect: particles
          particle-name: smoke
          horiz-spread: 1
          vert-spread: 1
          count: 300

PoingTestG1_leap:
    spell-class: ".instant.LeapSpell"
    forward-velocity: 0
    upward-velocity: 30
    helper-spell: true
    cancel-damage: true
    effects:
       1:
         position: caster
         effect: particles
         particle-name: smoke
         horiz-spread: 1
         vert-spread: 1
         count: 300

PoingTest2G1_up:
    spell-class: ".targeted.ForcetossSpell"
    horizontal-force: 0
    vertical-force: 30
    helper-spell: true
    effects:
         1:
          position: target
          effect: particles
          particle-name: smoke
          horiz-spread: 1
          vert-spread: 1
          count: 300

Explosion_toss:
    spell-class: ".targeted.ForcetossSpell"
    horizontal-force: 20
    helper-spell: true
    vertical-force: 5
    effects:
        1:
            position: target
            effect: fireworks
            type: 1
            flicker: true
            trail: true
            colors: ffffff , ffffff, ffffff
            fade-colors: ffffff , ffffff, ffffff

Poing-TpTestG1MULTI2:
    spell-class: ".TargetedMultiSpell"
    check-individual-cooldowns: false
    require-entity-target: true
    helper-spell: false
    cast-item: blaze_rod
    spells:
        - Poing-TpTestG1PAIN2
Poing-TpTestG1MULTI3:
    spell-class: ".TargetedMultiSpell"
    check-individual-cooldowns: false
    require-entity-target: true
    cooldown: 25
    name: Poing-Denvole
    spells:
        - Poing-TpTestG1
        - DELAY 5
        - shadowstep 
        - DELAY 5
        - PoingTestG1_leap 
        - DELAY 1
        - PoingTest2G1_up
        - DELAY 20 
        - Explosion_toss
