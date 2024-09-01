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
