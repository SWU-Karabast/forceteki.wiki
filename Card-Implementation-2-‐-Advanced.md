# Advanced behaviors
This section describes features for handling more complex card card behaviors.

## The word "if"
Many cards will have an effect conditioned with "if", e.g. "if [X], do [Y]." How exactly to implement this condition depends on whether it is being used in a triggered or action ability vs constant abilities.

### If conditions in triggered / action abilities
If an effect in a triggered or action ability has the word "if", _except in the special case of "if you do,"_ then use `AbilityHelper.immediateEffects.conditional().` See Jedha Agitator:
```typescript
this.addOnAttackAbility({
    title: 'If you control a leader unit, deal 2 damage to a ground unit or base',
    targetResolver: {
        cardCondition: (card) => (card.isUnit() && card.location === Location.GroundArena) || card.isBase(),
        immediateEffect: AbilityHelper.immediateEffects.conditional({
            condition: (context) => context.source.controller.leader.deployed,
            onTrue: AbilityHelper.immediateEffects.damage({ amount: 2 }),
            onFalse: AbilityHelper.immediateEffects.noAction()
        })
    }
});
```

<!-- TODO: fill this out when we add "if you do" support -->
### Special case: "if you do"
Abilities that say "if you do," usually in the form "you may [X]. If you do, then [Y]", are not yet supported.

#### If conditions in constant abilities
If there is an "if" condition in a constant ability, it is handled using the `condition` property. For example, see the Sabine unit's constant ability:

```typescript
this.addConstantAbility({
    title: 'Cannot be attacked if friendly units have at least 3 unique aspects',
    condition: (context) => countUniqueAspects(this.controller.getOtherUnitsInPlay(context.source)) >= 3,
    ongoingEffect: AbilityHelper.ongoingEffects.cardCannot(AbilityRestriction.BeAttacked)
});
```

## Abilities with multiple effects
If a card ability has multiple discrete effects, use one of the following "meta-effects" which allow chaining other effects together.

### Effects resolving in the same window
In most cases, when an ability says to do multiple things they are being resolved simultaneously in the same window. These are typically worded in one of the following forms:

- **"Do [X] and do [Y]."** Covert Strength: "Heal 2 damage from a unit and give an Experience token to it."
- **"Do [X]. Do [Y]."** Asteroid Sanctuary: "Exhaust an enemy unit. Give a Shield token to a friendly unit that costs 3 or less."

These are examples of effects that resolve simultaneously. In these cases, use `AbilityHelper.immediateEffects.simultaneous()` with a list of effects to resolve. For example, The Force is With Me:

```typescript
this.setEventAbility({
    title: 'Give 2 Experience, a Shield if there is a Force unit, and optionally attack',
    targetResolver: {
        controller: RelativePlayer.Self,
        immediateEffect: AbilityHelper.immediateEffects.simultaneous([
            AbilityHelper.immediateEffects.giveExperience({ amount: 2 }),
            AbilityHelper.immediateEffects.conditional({
                condition: (context) => context.source.controller.isTraitInPlay(Trait.Force),
                onTrue: AbilityHelper.immediateEffects.giveShield({ amount: 1 }),
                onFalse: AbilityHelper.immediateEffects.noAction()
            }),
            AbilityHelper.immediateEffects.attack({ optional: true })
        ])
    }
});
```

### Effects resolved sequentially
In some specific cases, the ability will indicate that an effect(s) should be fully resolved before the next effect(s) take place. This is usually indicated in one of two ways:

- **The word "then."** Leia leader: "Attack with a Rebel unit. Then, you may attack with another Rebel unit."
- **"Do [X] [N] times."** Headhunting: "Attack with up to 3 units (one at a time). ..."

In these situations, there are two equivalent options. First, you can use the `then` property to chain abilities together. See the Leia leader:
```typescript
this.addActionAbility({
    title: 'Attack with a Rebel unit',
    cost: AbilityHelper.costs.exhaustSelf(),
    initiateAttack: {
        attackerCondition: (card) => card.hasSomeTrait(Trait.Rebel)
    },
    then: {
        title: 'Attack with a second Rebel unit',
        optional: true,
        initiateAttack: {
            attackerCondition: (card) => card.hasSomeTrait(Trait.Rebel)
        }
    }
});
```

An alternative that is useful for longer chains is using the sequential system. See Headhunting:

```typescript
public override setupCardAbilities() {
    this.setEventAbility({
        title: 'Attack with up to 3 units',
        immediateEffect: AbilityHelper.immediateEffects.sequential([
            this.buildBountyHunterAttackEffect(),
            this.buildBountyHunterAttackEffect(),
            this.buildBountyHunterAttackEffect()
        ])
    });
}

// create the effect that selects the target for attack. See section below for details.
private buildBountyHunterAttackEffect() {
    return AbilityHelper.immediateEffects.selectCard({
        innerSystem: AbilityHelper.immediateEffects.attack({
            targetCondition: (card) => !card.isBase(),
            attackerLastingEffects: {
                effect: AbilityHelper.ongoingEffects.modifyStats({ power: 2, hp: 0 }),
                condition: (attack: Attack) => attack.attacker.hasSomeTrait(Trait.BountyHunter)
            },
            optional: true
        })
    });
}
```

### Resolving targets inside an effect chain
One current drawback of `simultaneous()` and `sequential()` is that you cannot use a standard target resolver inside of the chain. For situations where you need to resolve a target in an effect sequence (such as the Headhunting example above), use the helper tool `AbilityHelper.immediateEffects.selectCard()`.

As shown above, `selectCard()` has an `innerSystem` property which declares the system that is being targeted for. It also supports all of the same filtering and condition options as `targetResolver`.

## Lasting effects ("for this phase", "for this attack")

In some cases, a triggered or constant ability will create an ongoing effect with a specific time duration. This is called a "lasting" effect. The two most common examples in SWU are:

- **For this phase**: e.g., Disarm: `Give an enemy unit -4/-0 for this phase.`
- **For this attack**: e.g., Surprise Strike: `Attack with a unit. It gets +3/+0 for this attack.`

Lasting effects use the same properties as constant abilities, above. How they are created depends on which type you are using (phase-lasting effects or attack-lasting effects).

### "For this phase" effects

Effects that last for the remainder of the phase are created using `AbilityHelper.immediateEffects.forThisPhaseCardEffect()`. Here is an example with Disarm:

```typescript
public override setupCardAbilities() {
    this.setEventAbility({
        title: 'Give an enemy unit -4/-0 for the phase',
        targetResolver: {
            cardTypeFilter: WildcardCardType.Unit,
            controller: RelativePlayer.Opponent,
            immediateEffect: AbilityHelper.immediateEffects.forThisPhaseCardEffect({
                effect: AbilityHelper.ongoingEffects.modifyStats({ power: -4, hp: 0 })
            })
        }
    });
}
```

### "For this attack" effects

Any lasting effects applied to the attacker or the defender for the duration of the attack can be added via the `attackerLastingEffects` and `defenderLastingEffects` properties of an attack. There is also a condition property which can be used to control whether the effect is applied. See Fleet Lieutenant for an example:

```typescript
// When Played: You may attack with a unit. If it's a Rebel unit, it gets +2/0 for this attack.
this.addWhenPlayedAbility({
    title: 'Attack with a unit',
    optional: true,
    initiateAttack: {
        attackerLastingEffects: {
            effect: AbilityHelper.ongoingEffects.modifyStats({ power: 2, hp: 0 }),
            condition: (attack: Attack) => attack.attacker.hasSomeTrait(Trait.Rebel)
        }
    }
});
```
