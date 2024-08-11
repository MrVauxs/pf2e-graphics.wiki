# Making Animations in PF2e Graphics

This guide will go over creating your own animations in PF2e Graphics and the logic behind the system. 

As an user/GM, you can edit animations on the following entities, in the order of hierarchy in the animation tree.
- `Item`, available in the item sheet
- `Actor`, available in the actor sheet
- `User`, available in the settings
- `World` (GM), available in the settings

What does hierarchy mean in this case? It means that the animations stored in a given entity will override whatever was set below. For example, a specific `Item` animation will override a `User` animation.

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
