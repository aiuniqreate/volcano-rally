# Volcano rally: make 3D look real, v2

**A free Claude skill that puts your three.js model into a realistic volcano world with one call. Made with Claude Opus 5.6.**

![The same rally scene as a toy and after the ten words](media/before-after.jpg)

"Make it realistic" is too vague for an AI. This repo holds the ten words from the VOLCANO reel, the skill that applies them, the full scene and the three car models.

### [⬇ Download everything](https://github.com/aiuniqreate/volcano-rally/archive/refs/heads/main.zip)

![The ten words, one after another](media/ten-words.gif)

## The ten words

Paste them to Claude one at a time and look at the result after each one.

| | Word | What it changes |
|---|---|---|
| 1 | Photogrammetry | Rocks and ground scanned from real places |
| 2 | High-poly models | Bevelled edges, separate panels, real tyre tread |
| 3 | Ridged noise | The cone becomes a volcano with gullies |
| 4 | HDRI lighting | A real sky lights everything |
| 5 | Shadow maps | The car sits on the ground |
| 6 | Edge wear | Rust, chips and dirt |
| 7 | Volumetric smoke | It erupts |
| 8 | Skid decals | Every slide leaves a mark |
| 9 | Instanced particles | Dirt flies off the tyres |
| 10 | Motion blur + color grade | The road blurs, the car stays sharp |

The full wording is in [`ten-words.md`](skills/make-3d-look-real-v2/references/ten-words.md).

## Install the skill

**Claude Code, one line:**

```bash
npx skills add aiuniqreate/volcano-rally
```

**By hand:** download the zip and put the `skills/make-3d-look-real-v2` folder in `~/.claude/skills/`.

Then open your three.js project and type:

```
Use make-3d-look-real-v2 on this scene. Put my car in the volcano world.
```

## See the volcano scene on your computer

From the downloaded folder:

```bash
python3 skills/make-3d-look-real-v2/scripts/get_assets.py volcano example/assets
python3 -m http.server 8000 --directory example
```

Then open http://localhost:8000 in Chrome. The first command downloads about 120 MB of free Poly Haven scans. The scene is heavy: it is made for rendering video, not for smooth live play, and the car drives itself.

## Good to know

- The skill has two worlds, volcano and canyon. For anything else, use the ten words as a plan.
- The skill gives your model real surfaces and light. It cannot fix a model made of plain boxes.
- It took many rounds to build. Expect several rounds on your scene too.
- Tested with three.js r186 in Chrome on an M1 Mac. Phones and Windows were not tested.
- The reel's sound and editing are not included.
- It is an independent skill, not made or endorsed by Anthropic.

Want something lighter that runs live? Use [v1](https://github.com/aiuniqreate/make-3d-look-real).

## Licence

[MIT](LICENSE) for our code and models. Third-party parts are listed in [THIRD-PARTY.txt](THIRD-PARTY.txt).

## Made by AIUNIQreate

More free kits: [Neon Bike Ride](https://github.com/aiuniqreate/neon-bike-ride) and [@aiuniqreate on Instagram](https://instagram.com/aiuniqreate).

Need a 3D demo or a custom Claude skill for your team? [Start a project](https://aiuniqreate.apps.grok.bot/#brief).
