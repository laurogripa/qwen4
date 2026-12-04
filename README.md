# qwen4

The [inkling](https://laurogripa.github.io/inkling/) experiments, same prompts, run by [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) ([Unsloth UD-IQ4_XS GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)) as the omp agent on the MiniPC's RTX 3090, served by [Strata](https://github.com/alesha-pro/Strata/tree/qwen4-opt). Each page is the model's own output; only the panel values were filled in afterwards from the session log.

**Live:** https://laurogripa.github.io/qwen4/

| | |
|---|---|
| [pelican-bike](pelican-bike/) | Animated SVG pelican on a bike |
| [pagoda](pagoda/) | Voxel pagoda diorama, orbiting camera |
| [heptagon](heptagon/) | 20 balls bouncing in a spinning heptagon |

## pelican-bike

Session `01a24131-9992-72b5-a6b3-9a4a45bd8b52`.

| | |
|---|---|
| Model | Qwen4 35B-A3B · UD-IQ4_XS · 256K (int8 KV) · qwen4/qwen4 |
| Server | [Strata](https://github.com/alesha-pro/Strata/tree/qwen4-opt) qwen4-opt `a8f4598` (CUDA 12.8, `q4_lite`) · all 10,240 experts in VRAM · native MTP, `--spec 4` · n-gram table in RAM |
| Effort | high (thinking on) |
| Turns | 26 |
| Model time | 78.5 s (1.3 min) |
| Output tokens | 18,151 |
| Rate (model time only) | 231.2 tok/s |

Same opening prompts as Inkling's run: `let's run a quick experiment: create an html with a pelican riding a bike`, then `refine and animate it`, then a request to move it into `pelican-bike/index.html` with a specs panel on the right.

## pagoda

Session `01a24133-157d-7135-9eff-d2371ca1dd53`.

| | |
|---|---|
| Model | Qwen4 35B-A3B · UD-IQ4_XS · 256K (int8 KV) · qwen4/qwen4 |
| Server | [Strata](https://github.com/alesha-pro/Strata/tree/qwen4-opt) qwen4-opt `a8f4598` (CUDA 12.8, `q4_lite`) · all 10,240 experts in VRAM · native MTP, `--spec 4` · n-gram table in RAM |
| Effort | high (thinking on) |
| Turns | 31 |
| Model time | 139.9 s (2.3 min) |
| Output tokens | 32,515 |
| Rate (model time only) | 232.4 tok/s |

The [voxel pagoda](https://museumofmodels.com/q/voxel-pagoda) prompt verbatim, then an animated, auto-orbiting diorama (as the versions shared on X) and the page shell:

```text
Design and create a very creative, elaborate, and detailed voxel art scene of a pagoda in a beautiful garden with trees, including some cherry blossoms. Make the scene impressive and varied and use colorful voxels. Use whatever libraries to get this done but make sure I can paste it all into a single HTML file and open it in Chrome.

Present it as an animated diorama: the garden sits on a base, and the camera slowly orbits around it on its own (an orbit camera that also responds to mouse drag), always framing the whole pagoda including its spire tip. Bring the scene to life with ambient motion such as falling cherry petals, moving water or swaying branches.

Save it as `pagoda/index.html`, built from scratch. Beside the art, add a `Run specs` and an `Output` table in the same shell as `pelican-bike/index.html` (copy the shell only: body, header, card, panel, footer, responsive grid; not its art or numbers). Leave every table value as `—`; they are filled in from the session log after the run. Do not commit or push.
```

## heptagon

Session `01a24135-7958-72a9-86c9-53b88aadbeb9`.

| | |
|---|---|
| Model | Qwen4 35B-A3B · UD-IQ4_XS · 256K (int8 KV) · qwen4/qwen4 |
| Server | [Strata](https://github.com/alesha-pro/Strata/tree/qwen4-opt) qwen4-opt `a8f4598` (CUDA 12.8, `q4_lite`) · all 10,240 experts in VRAM · native MTP, `--spec 4` · n-gram table in RAM |
| Effort | high (thinking on) |
| Turns | 30 |
| Model time | 90.9 s (1.5 min) |
| Output tokens | 17,956 |
| Rate (model time only) | 197.5 tok/s |

[KCORES](https://github.com/KCORES/kcores-llm-arena/tree/main/benchmark-ball-bouncing-inside-spinning-heptagon) spinning-heptagon test, verbatim except the language: an HTML file with Canvas 2D instead of a Python file with tkinter, so it runs in the page. KCORES scores it on an 18-item, 90-point rubric.

```text
Write an HTML/JavaScript program that shows 20 balls bouncing inside a spinning heptagon:
- All balls have the same radius.
- All balls have a number on it from 1 to 20.
- All balls drop from the heptagon center when starting.
- Colors are: #f8b862, #f6ad49, #f39800, #f08300, #ec6d51, #ee7948, #ed6d3d, #ec6800, #ec6800, #ee7800, #eb6238, #ea5506, #ea5506, #eb6101, #e49e61, #e45e32, #e17b34, #dd7a56, #db8449, #d66a35
- The balls should be affected by gravity and friction, and they must bounce off the rotating walls realistically. There should also be collisions between balls.
- The material of all the balls determines that their impact bounce height will not exceed the radius of the heptagon, but higher than ball radius.
- All balls rotate with friction, the numbers on the ball can be used to indicate the spin of the ball.
- The heptagon is spinning around its center, and the speed of spinning is 360 degrees per 5 seconds.
- The heptagon size should be large enough to contain all the balls.
- Do not use a physics library (Matter.js, Box2D, Planck.js, etc.); implement collision detection algorithms and collision response etc. by yourself. Use only plain JavaScript and the browser's Canvas 2D API, no external libraries.
- All codes should be put in a single HTML file.

Save it as `heptagon/index.html`, built from scratch. Beside the animation, add a `Run specs` and an `Output` table in the same shell as `pelican-bike/index.html` (copy the shell only: body, header, card, panel, footer, responsive grid; not its art or numbers). Leave every table value as `—`; they are filled in from the session log after the run. Do not commit or push.
```

Specs — MiniPC, usage measured live during these runs (`nvidia-smi`, `free`):

| | |
|---|---|
| GPU | NVIDIA GeForce RTX 3090 · 24,576 MiB · driver 580.196.07 |
| VRAM | 23.5 GiB used of 24 GiB |
| CPU | Intel Core Ultra 9 185H · 16 cores · 5.1 GHz max |
| Motherboard | AZW GTi14 |
| OS | Ubuntu 24.04.4 LTS (noble) |
| RAM | 72.6 GiB used of 93.8 GiB |

## Earlier run: llama.cpp

The first version of these pages ran on llama.cpp master (`a4e5552`, 128K q8_0 KV, MTP draft 2, engram table on CPU); its pages are in the git history. Same model file, same prompts:

| | llama.cpp tok/s | Strata tok/s |
|---|---|---|
| pelican-bike | 126.4 | 231.2 |
| pagoda | 130.9 | 232.4 |
| heptagon | 126.8 | 197.5 |
