# THE HOLLOW

A deeply cursed Minecraft Bedrock world recipe and behavior pack. The world is
locked in a thunderous midnight; the pack adds a one-command opening ritual and
a repeatable ambient event for when the world feels too normal.

## Get the add-on

Download `dist/the-hollow.mcpack` from this repository and open it with
Minecraft Bedrock. Minecraft imports it as a behavior pack.

## Make the world

1. Create a new world in Bedrock Edition.
2. Set the world name to **THE HOLLOW** and choose **Survival**.
3. In **Experiments**, enable **Cheats** (required to run the pack functions).
4. Under **Behavior Packs → My Packs**, activate **The Hollow**.
5. Create the world, open chat, and run `/function cursed/start`.
6. Whenever you want the world to get worse, run `/function cursed/event`.

The start function freezes time at midnight, summons a thunderstorm, disables
natural regeneration, and marks everyone present as having crossed the
threshold. The event function adds a short bout of nausea, an ominous message,
cave ambience, and smoke around each player. Both functions are safe to repeat.

## Build from source

Requires Python 3.8+ and only the Python standard library:

```sh
python3 tools/build_pack.py
```

The output is `dist/the-hollow.mcpack`. The source pack is in `behavior_pack/`.

## Compatibility

Targets Minecraft Bedrock 1.20.0 and newer. The exact menu labels can vary by
platform/version. This pack uses vanilla commands and does not require
experimental scripting APIs.
