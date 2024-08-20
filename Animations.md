# Making Animations in PF2e Graphics

This guide will go over creating your own animations in PF2e Graphics and the logic behind the system. 

You can edit animations on the following entities, in the order of hierarchy in the animation tree. You can find them at the top of their respective sheets.
- `Item`, available in the item sheet
- `Actor`, available in the actor sheet
- `User`, available in the settings
- `World` (GM), available in the settings

What does hierarchy mean in this case? It means that the animations stored in a given entity will override whatever was set below. For example, a specific `Item` animation will override a `User` animation.

Opening the menu, you are presented with an animations creation menu. You will have to input the primary Roll Option the animation will be keyed off. [__If you don't know what Roll Options are, check out the pf2e system wiki.__](https://github.com/foundryvtt/pf2e/wiki/Quickstart-guide-for-rule-elements)

This primary Roll Option works like a predicate. If you have an animation for `item:base:shortsword` with two animations inside, the two animations inside will act as if they had a predicate of `["item:base:shortsword", "...other-predicates-inside"]`.

Once created, you will have the option to create a New Child Animation. There is no limit for the amount.

Inside, you will be able to set:

## Preset

| Trigger | Description |
| :-------: | ----------- |
| Ranged | |
| Melee | |
| On Token | |
| Template | |
| Macro | |

## Trigger

| Trigger | Description |
| :-------: | ----------- |
| Attack Roll | |
| Damage Roll | |
| Template Place | |
| Spell Cast | |
| Toggle  | Triggers whenever a rule element changes. It is recommended when making a `toggle` animation to not only set the predicate to whatever roll option you are looking for, but also the slug of the feat you are animating. Ex. [`feat:slug:trap-finder`](https://github.com/MrVauxs/pf2e-graphics/blob/73a9eaeefb164315e343e89fd42330a9e641205a/animations/animations.json#L2) |
| Effect Granted | |
| 'Use' Effect | When you send a message with the "Use" button. |
| Start of Turn | |
| End of Turn | |
| Damage Taken | |
| Saving Throw | |
| Check | |
| Skill Check | |
| Flat Check | |
| Initiative Roll | |
| Perception Roll | |
| Counteract Check | |
| [Modifiers Matter](https://github.com/shemetz/pf2e-modifiers-matter?tab=readme-ov-file#integration-with-other-modules) | |

## Module Extensions

Modules can also extend the existing animations in PF2e Graphics by providing a JSON file path in its `module.json` file.

This path shall be stored in a `pf2e-graphics` flag, as below:
```json
{
  "id": "example",
  ...
  "flags": {
    "pf2e-graphics": "modules/example/exampleAnimations.json"
  }
}
```
