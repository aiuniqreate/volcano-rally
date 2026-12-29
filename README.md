<p align="center"><img src="media/hero.jpg" width="100%" alt="A rusty blue rally car drifting toward an erupting volcano, with a small picture of the plain toy car it started from"></p>

<h1 align="center">Volcano Rally</h1>

<p align="center"><b>Ten words that turn a toy car into this.<br>Free Claude skill, full three.js scene and three 3D cars.</b></p>

<p align="center">
<a href="#install-the-skill"><b>Install the skill</b></a> &nbsp;·&nbsp;
<a href="#the-ten-words"><b>See the ten words</b></a> &nbsp;·&nbsp;
<a href="https://aiuniqreate.github.io/#brief"><b>Start a project with me</b></a>
</p>

<p align="center"><img src="media/volcano-rally.webp" width="100%" alt="Moving clip: the car swings from one side to the other in a drift, with the volcano smoking ahead"></p>

<p align="center">⭐ <b>Star this repo</b> to keep it, and <a href="https://github.com/aiuniqreate"><b>follow @aiuniqreate</b></a> to get the next world.</p>

## Same car, same road, same second

<p align="center"><img src="media/before-after.webp" width="100%" alt="A line sweeps across the picture: plain toy car on one side, finished volcano scene on the other"></p>

"Make it realistic" is too vague for an AI. Naming the exact upgrade is not. Each word below changes one thing you can see.

## The ten words

<table>
<tr>
<td width="50%"><img src="media/words/01.jpg" width="100%" alt="Step 1: Rocks and ground scanned from real places"><br><b>1. Photogrammetry</b><br>Rocks and ground scanned from real places</td>
<td width="50%"><img src="media/words/02.jpg" width="100%" alt="Step 2: Bevelled edges, separate panels, real tyre tread"><br><b>2. High-poly models</b><br>Bevelled edges, separate panels, real tyre tread</td>
</tr>
<tr>
<td width="50%"><img src="media/words/03.jpg" width="100%" alt="Step 3: The cone becomes a volcano with gullies"><br><b>3. Ridged noise</b><br>The cone becomes a volcano with gullies</td>
<td width="50%"><img src="media/words/04.jpg" width="100%" alt="Step 4: A real sky lights everything"><br><b>4. HDRI lighting</b><br>A real sky lights everything</td>
</tr>
<tr>
<td width="50%"><img src="media/words/05.jpg" width="100%" alt="Step 5: The car sits on the ground"><br><b>5. Shadow maps</b><br>The car sits on the ground</td>
<td width="50%"><img src="media/words/06.jpg" width="100%" alt="Step 6: Rust, chips and dirt"><br><b>6. Edge wear</b><br>Rust, chips and dirt</td>
</tr>
<tr>
<td width="50%"><img src="media/words/07.jpg" width="100%" alt="Step 7: It erupts"><br><b>7. Volumetric smoke</b><br>It erupts</td>
<td width="50%"><img src="media/words/08.jpg" width="100%" alt="Step 8: Every slide leaves a mark"><br><b>8. Skid decals</b><br>Every slide leaves a mark</td>
</tr>
<tr>
<td width="50%"><img src="media/words/09.jpg" width="100%" alt="Step 9: Dirt flies off the tyres"><br><b>9. Instanced particles</b><br>Dirt flies off the tyres</td>
<td width="50%"><img src="media/words/10.jpg" width="100%" alt="Step 10: The road blurs, the car stays sharp"><br><b>10. Motion blur + color grade</b><br>The road blurs, the car stays sharp</td>
</tr>
</table>

Paste them to Claude one at a time and look at the picture after each one. The full wording is in [`ten-words.md`](skills/make-3d-look-real-v2/references/ten-words.md).

## Install the skill

**Claude Code, one line:**

```bash
npx skills add aiuniqreate/volcano-rally
```

Then open your three.js project and type:

```
Use make-3d-look-real-v2 on this scene. Put my car in the volcano world.
```

**By hand:** [download the skill](https://github.com/aiuniqreate/volcano-rally/raw/main/make-3d-look-real-v2.zip), unzip it, and put the `make-3d-look-real-v2` folder in `~/.claude/skills/`.

## Run the scene on your computer

Get the project with `git clone https://github.com/aiuniqreate/volcano-rally`, open a terminal in its folder, then:

```bash
python3 skills/make-3d-look-real-v2/scripts/get_assets.py volcano example/assets
python3 -m http.server 8000 --directory example
```

Open http://localhost:8000 in Chrome.

The first command downloads about 120 MB of free Poly Haven scans. The scene is made for rendering video, so it is too heavy for smooth live play, and the car drives itself.

## What is inside

| | |
|---|---|
| `skills/make-3d-look-real-v2` | The Claude skill: puts your own model in the volcano world with one call |
| `example` | The full scene from the reel, with the three car models |

## Good to know

- The skill has two worlds, volcano and canyon. For anything else, use the ten words as a plan.
- It gives your model real surfaces and light. It cannot fix a model made of plain boxes.
- It took many rounds to build. Expect several rounds on your scene too.
- Tested with three.js r186 in Chrome on an M1 Mac. Phones and Windows were not tested.
- The reel's sound and editing are not included.
- Want something lighter that runs live? Use [v1](https://github.com/aiuniqreate/make-3d-look-real).
- It is an independent skill, not made or endorsed by Anthropic.

## Used it? Give credit

Post what you made and tag [@aiuniqreate](https://instagram.com/aiuniqreate). I love seeing them. Please add this line to your post or project:

```
Made with Volcano Rally by AIUNIQreate: https://github.com/aiuniqreate/volcano-rally
```

If you copy the code or models, the licence says you must keep the AIUNIQreate copyright notice. The AIUNIQreate name and logo are not free to use as your own.

## More free worlds

| | |
|---|---|
| ❄️ [Snow Rally](https://github.com/aiuniqreate/snow-rally) | A truck jumps and slides through deep snow |
| 🏍️ [Neon Bike Ride](https://github.com/aiuniqreate/neon-bike-ride) | A rainy neon street you can ride in the browser |
| 🤖 [Make 3D look real](https://github.com/aiuniqreate/make-3d-look-real) | A lighter Claude skill for any three.js scene, runs live |
| 🐈 [One Cat, Ten Styles](https://github.com/aiuniqreate/one-cat-ten-styles) | One cat, ten art styles, one file |

New ones appear first on [Instagram @aiuniqreate](https://instagram.com/aiuniqreate).

## Want something like this for your product?

I'm Nasim, founder of AIUNIQreate. I build launch reels, playable 3D demos and custom Claude skills for brands and teams.

### [Start your project →](https://aiuniqreate.github.io/#brief)

## Licence

[MIT](LICENSE) for our code and models. Third-party parts are listed in [THIRD-PARTY.txt](THIRD-PARTY.txt).
