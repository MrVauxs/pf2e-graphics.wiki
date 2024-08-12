# Contributing

This page goes over how to set up the dev environment and general guidelines as to making new default animations.

## Animations

All animations can be found in the [`animations/`](https://github.com/MrVauxs/pf2e-graphics/tree/main/animations) folder. They are plain JSON files that get concatenated when the module is compiled.

## Forking and Cloning Repository

On how to contribute to GitHub Projects in general, I recommend reading GitHubs [Contributing to a Project](https://docs.github.com/en/get-started/exploring-projects-on-github/contributing-to-a-project) page.

Once the module is downloaded onto your computer or server, you must install dependencies through `npm i`.

Afterwards, you are welcome to either modify the module and build it with `npm run build`, or run a local test server with `npm run dev` (You need to have an open Foundry instance on port 30000). The test server has hot module reloading, allowing you to quickly work on animations without refreshing the page every time you make a change.