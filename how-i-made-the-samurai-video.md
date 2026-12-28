# How I made the samurai video

**There was no magic prompt.** Claude Opus 5.6 wrote the code, Blender rendered it, and I kept sending it back until it looked right. There is no AI image or video generator anywhere in it.

Below: what the labels in the video mean, the real numbers, and a starter prompt you can paste today.

## What the labels mean

| On screen | What it really is |
|---|---|
| Claude Opus 5.6 + Blender | One simple script. This is what you get if you just ask for "a samurai village" |
| Skills | A skill I built with Claude: the steps every video follows, from the idea to the final render. I also looked at public Blender skills and didn't use them, because their own before-and-after test showed no visible improvement |
| Custom Tools | About 11,700 lines of Python shared by all my videos: trees, cloth, wind, haze, and a checker that looks for mistakes |
| Real Textures | Photographed materials from Poly Haven and ambientCG, free to use |
| Cinematic Light | One low sun, haze that grows with distance, and colour grading. It adds no new objects and changes more than anything else |

## The real numbers

- About 6,800 lines of code just for this video
- 1,728 frames, a bit over 3 hours of rendering on a mid-range gaming laptop
- The samurai moves with motion capture of real people, not hand-made animation
- The hits are recordings of real instruments. The wind is generated from the speed of the camera

## What actually made the difference

1. **Showing it the level I wanted.** A few reference images say more than a page of adjectives.
2. **Making it look at its own work.** It renders one frame, opens it, says what looks fake, fixes the worst thing and repeats.
3. **Complaining in plain words.** You don't need to know 3D. "It moves like a robot" is enough.
4. **Writing down every lesson,** so the next video starts where the last one ended.

## What you need

- [Claude Code](https://claude.com/claude-code) with a paid Claude plan. Projects like this use a lot of it, so work in short sessions
- A computer with a decent graphics card. It works without one, but much slower
- Patience. Your first evening should give you one good still image and a short draft, not a finished film

Everything else is free, and the prompt tells Claude where to get it: [Blender](https://www.blender.org/download/), [FFmpeg](https://ffmpeg.org/download.html), [Poly Haven](https://polyhaven.com), [ambientCG](https://ambientcg.com), [CMU motion capture](https://github.com/una-dinosauria/cmu-mocap) and [VCSL instruments](https://github.com/sgossner/VCSL).

## The starter prompt

1. Make an empty folder. If you have images whose quality you love, put them inside, in a folder called `references`.
2. Open Claude Code in that folder.
3. Fill in the lines in [brackets] and paste this:

```text
You are my 3D artist, director and technical lead. In this folder we are going to build a small video studio where every frame comes from code: you write Python, Blender renders it and FFmpeg puts it together. No AI image or video generators.

MY VIDEO
- Scene: [place, time of day, weather, and the one thing that happens]
- Length and format: [10] seconds, vertical 1080x1920, 30 fps
- References: the images in ./references, if there are any, show the level of detail I want. Match the level, never copy the picture.

1. SET UP
Check my computer first (graphics card, video memory, RAM, free disk) and tell me what it can handle. Then install portable copies of Blender and FFmpeg in ./tools, plus a Python environment with numpy, scipy and pillow. Ask me before each download. Run Blender from the command line, without its window. Your knowledge of its Python API may be out of date: test small pieces before you build on them.

2. WRITE DOWN HOW WE WORK
Create a CLAUDE.md with my rules, and a skill of your own in .claude/skills/new-video/SKILL.md with the steps below. Keep docs/lessons.md: add what you learned at the end of each session and read it before the next one.

3. REAL MATERIAL
Textures, skies and models from Poly Haven and ambientCG (CC0). If there are people, move them with motion capture from the CMU library, never by hand. Log every download in LICENSES.csv with its source and licence.

4. WHAT MAKES IT LOOK REAL
- Real sizes, in metres. Nothing on screen can be a bare cube, cylinder or sphere: give it bevels, separate parts, wear, and small differences between copies.
- One main light with a reason to be there, warm against cool, and haze that grows with distance.
- Foreground, middle ground, background, and something beyond the last thing you can see.
- Something small always moving: dust, petals, snow, cloth.
- A camera with a real lens, motion blur and a smooth, continuous speed.

5. THE LOOP (this matters more than any tool)
a) Render one still frame, small and fast. Open the image and look at it. List the five things that most give it away as computer graphics, fix the worst one and render again. Repeat until nothing obvious is left, then show it to me.
b) Write check.py. It must catch objects that float or pass through each other, the camera inside something, missing textures, flicker between frames, and black or burnt-out frames. Never show me anything that fails it.
c) Render a low-quality draft of the whole video and review it as a contact sheet. Show it to me.
d) Time three frames at final quality, tell me how long the full render will take, and wait for my OK.
e) Render the final version with Cycles and export an H.264 MP4 ready for Instagram.

6. BE HONEST
Tell me what you checked, what you could not check and what still looks wrong.

Start with step 1. Then give me three different ideas for the shot and tell me which one you would pick.
```

## When the first image looks bad (it will)

Don't start over. Say what bothers you, one thing at a time:

- "This looks like an old video game. Tell me what gives it away and fix the worst thing first."
- "The character moves like a robot. Use real motion capture."
- "The world ends at the mountains. Put something behind them."
- "Everything is too clean. Add wear."
- "The camera jerks. Keep its speed continuous."

If you make something with this, send it to me. I'd love to see it.
