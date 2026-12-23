# Logan View

**A blue-and-gold macaw flies from Waikiki to Manhattan. One unbroken 30-second take, written in Python.**

![Logan flies from Waikiki to Manhattan](media/logan.gif)

There are no downloaded models, no photographs, no recorded sounds and no AI video in this film. Python builds every feather, palm, wave, taxi and sound. [Blender](https://www.blender.org/)'s Cycles path tracer lights the world, and a last Python step grades the picture.

A film by [Yuval Avidani](https://yuv.ai) (YUV.AI), made with Claude Code.

> **Inspired by [Squirrel View](https://github.com/Zambrini/squirrel-view-opus-5-6) by [Daniel Zambrini](https://x.com/DanielZambrini).** His film proved this could be done, and this project started by rebuilding it. See [Credits](#credits).

| | |
|:--|:--|
| ![Waikiki](media/1-waikiki.jpg) | ![Dolphins](media/3-dolphins.jpg) |
| ![Time-lapse](media/4-timelapse.jpg) | ![34th Street](media/5-34th-street.jpg) |
| ![Logan meets himself](media/6-mirror.jpg) | ![Sunrise](media/7-sunrise.jpg) |

## The flight

| Time | |
|---|---|
| 0.0 | On a hotel roof in Waikiki, sun through the palms, Diamond Head ahead and Koko Head behind it |
| 2.6 | The leap, down over the beach and the bathers |
| 6.8 | Low over the water beside a pod of dolphins, past the catamaran |
| 10.4 | Up into a cloud |
| 11.7 | Above the clouds: sunset, a night of star trails, dawn |
| 17.4 | Down through the clouds onto 34th Street at sunrise |
| 23.4 | Past the coffee shop and the sign |
| 25.2 | A wall of glass: Logan sees himself |
| 29.0 | Landing on a ledge opposite the Empire State Building |

## In numbers

| | |
|---|---|
| Code | 3,516 lines of Python in 15 files (3,112 without blank lines) |
| Logan | 6,740 feathers |
| Waikiki | about 58,000 objects made from 105 meshes; 1.2 billion triangles once every copy is counted |
| New York | about 19,600 objects made from 360 meshes; 48 million triangles |
| 30 fps version | 900 frames, 2 h 42 min on one RTX 4090 |
| 60 fps version | 1,800 frames, about 5 hours in all: 4.5 of rendering, the rest finishing |

The times are for 1920 × 1080. The 60 fps version was made by rendering the 900 frames between the frames of the 30 fps one. Nothing was interpolated.

## How it works

1. **One flight line.** `flight.py` bakes the whole take: where the eye is, where it looks, the bank, every wing beat. Picture and sound read the same file, so a wing beat is heard on the frame where it is seen.
2. **Three worlds.** Waikiki, the sky and New York each know only how to turn and shift that line into their own coordinates. Position, speed and wing beat are therefore continuous by construction.
3. **The hidden passage.** Nobody can fly from Hawaii to New York in 30 seconds. The world changes inside a cloud. The cloud is a 3D density field defined along the flight line, the same on both sides, and 16 frames are rendered in both worlds and cross-faded.
4. **Logan.** One feather formula, placed 6,740 times. The wings are posed in NumPy for every frame. His body is hidden from his own eye, but it casts his shadow and appears in the glass.
5. **Windows with rooms.** The shader follows each view ray through the glass to a back wall, side walls, ceiling and floor.
6. **Sparkle.** The glitter on the sea is drawn after denoising. The chance of a flash is the chance that a small facet of water tilts just right to mirror the sun.
7. **Sound.** Wind, wings, surf, dolphins, traffic and music are computed with NumPy.

| File | |
|---|---|
| `flight.py` | the performance |
| `bird.py` `logan.py` `macaw.py` | wings, beak, feet, plumage |
| `hawaii.py` `plants.py` | Waikiki |
| `crossing.py` | above the clouds |
| `nyc.py` `nykit.py` | New York and its parts |
| `lib.py` | meshes, shader nodes, instancing, sky, camera |
| `shoot.py` | renders the layers |
| `grade.py` | haze, cloud, light shafts, glitter, stars, tone |
| `sound.py` | the sound track |

## Build it

You need Blender 5.1, ffmpeg, a GPU, bash (Git Bash on Windows) and Python 3.11 or newer. Rendered on Windows 11 with an NVIDIA RTX 4090; other systems and GPUs are supported in the code but untested.

```bash
python -m venv .venv
```

```bash
.venv/bin/pip install -r requirements.txt
```

On Windows the second line starts with `.venv/Scripts/pip`.

See a few frames in a minute or two (world 0 is Waikiki, 1 the sky, 2 New York):

```bash
./look.sh "0:0,222 1:430 2:702,765" 3 first-look
```

The whole film small, to check the motion:

```bash
./make.sh motion 0.25 8
```

The real thing, at 30 or 60 frames a second:

```bash
./make.sh final 1 0
```

```bash
FPS=60 ./make.sh final60 1 0
```

A render can be stopped and started again. Full size needs about 20 GB of free disk at 30 fps and 40 GB at 60. If Python or Blender is not found, set `PY` and `BLENDER`.

## Make your own

[`skill/blender-code-film`](skill/blender-code-film) is an agent skill that teaches the method: the order of work, the checks, and the mistakes already paid for. Copy the folder into `~/.claude/skills/` and ask for a film "in Blender, code only".

It will not give you this from a single prompt. The first version of Logan had the camera inside his beak. What made it a film was many rounds of rendering, looking and fixing, with a person saying "not good enough".

## Credits

- **[Daniel Zambrini](https://github.com/Zambrini)**, whose [Squirrel View](https://github.com/Zambrini/squirrel-view-opus-5-6) is the reason this exists. The approach comes from his film: a first-person animal, a baked performance, layers finished outside Blender, sound computed from the same track. Several helper functions in `lib.py`, `logan.py`, `lut.py`, `flight.py` and `grade.py` are adapted from his code, which is under the MIT License ([notice](THIRD_PARTY_NOTICES.md)).
- **[Blender](https://www.blender.org/)** and Cycles, which do the light.
- **NumPy, SciPy, Numba, OpenCV, OpenEXR, Pillow** and **ffmpeg**.

## Licence

Code: [MIT](LICENSE). The licence does not cover the YUV.AI name and logo or the images in `media/`. "Starbucks" appears as part of a street scene; it is a trademark of its owner, which has no connection with this project.

---

<div dir="rtl">

## בעברית

סרט של 30 שניות בטייק אחד: Logan, מקאו כחול-זהב, טס מוואיקיקי למנהטן, והכול נראה דרך העיניים שלו. את העולם, הדמות, התנועה והסאונד בונה קוד Python. את האור מחשב Blender. אין כאן מודלים מוכנים, צילומים, הקלטות או וידאו AI.

הפרויקט נולד מ-[Squirrel View](https://github.com/Zambrini/squirrel-view-opus-5-6) של דניאל זמבריני. קודם שחזרתי את הסרט שלו כדי לבדוק אם זה אמיתי, ואז בניתי סרט חדש באותה גישה.

</div>
