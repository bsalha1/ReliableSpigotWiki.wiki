# Plugin Help

## Essentials
You cannot delete merged/stacked mobs with Essentials, you must use ClearLag or another plugin to remove mobs because Essentials doesn't let you kill mobs with nametags.

## ClearLag
- By default, you will not be able to clear merged/stacked mobs with ClearLag. You must go in the config.yml and change `remove-named` to `true`.
- Cannoning: 
  - `tnt-reducer` must be disabled
  - `dispenser-reducer` must be disabled
  - `limit`->`primed-tnt` must be disabled
  - `auto-removal`->`primed-tnt` must be disabled

## Fast Async WorldEdit (FAWE)
- By default, cannons will not work and sand will float in the air. You must go in the config.yml and change `tick-limiter` to `false`.
- After pasting a cannon with FAWE, if dispensers are connected to just redstone wire, some of the dispensers don't work.

## Citizens
For some reason, Citizens causes a large amount of lag while cannoning - we are working on figuring this one out.