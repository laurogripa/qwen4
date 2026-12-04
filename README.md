# qwen4

The [inkling](https://laurogripa.github.io/inkling/) experiments, same prompts, run by [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) ([Unsloth UD-IQ4_XS GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)) as the omp agent on the MiniPC's RTX 3090. Each page is the model's own output; only the panel values were filled in afterwards from the session log.

**Live:** https://laurogripa.github.io/qwen4/

| | |
|---|---|
| [pelican-bike](pelican-bike/) | Animated SVG pelican on a bike |
| [pagoda](pagoda/) | Voxel pagoda diorama, orbiting camera |
| [heptagon](heptagon/) | 20 balls bouncing in a spinning heptagon |

## pelican-bike

Session `01a240f9-8ebb-715f-ad1d-f03f58c45504`.

| | |
|---|---|
| Model | Qwen4 35B-A3B · UD-IQ4_XS · 128K (q8_0 KV) · qwen4/qwen4 |
| Server | [llama.cpp](https://github.com/ggml-org/llama.cpp/commit/a4e5552) a4e5552 (CUDA) · MTP draft head, 2 draft tokens · engram table on CPU |
| Effort | high (thinking on) |
| Turns | 28 |
| Model time | 296.8 s (4.9 min) |
| Output tokens | 37,528 |
| Rate (model time only) | 126.4 tok/s |

Same opening prompts as Inkling's run: `let's run a quick experiment: create an html with a pelican riding a bike`, then `refine and animate it`, then a request to move it into `pelican-bike/index.html` with a specs panel on the right.

## pagoda

Session `01a240fe-c0e0-711a-bfb3-80844aeb0a6a`.

| | |
|---|---|
| Model | Qwen4 35B-A3B · UD-IQ4_XS · 128K (q8_0 KV) · qwen4/qwen4 |
| Server | [llama.cpp](https://github.com/ggml-org/llama.cpp/commit/a4e5552) a4e5552 (CUDA) · MTP draft head, 2 draft tokens · engram table on CPU |
| Effort | high (thinking on) |
| Turns | 53 |
| Model time | 153.7 s (2.6 min) |
| Output tokens | 20,125 |
| Rate (model time only) | 130.9 tok/s |

The [voxel pagoda](https://museumofmodels.com/q/voxel-pagoda) prompt verbatim, then an animated, auto-orbiting diorama (as the versions shared on X) and the page shell:

```text
Design and create a very creative, elaborate, and detailed voxel art scene of a pagoda in a beautiful garden with trees, including some cherry blossoms. Make the scene impressive and varied and use colorful voxels. Use whatever libraries to get this done but make sure I can paste it all into a single HTML file and open it in Chrome.

Present it as an animated diorama: the garden sits on a base, and the camera slowly orbits around it on its own (an orbit camera that also responds to mouse drag), always framing the whole pagoda including its spire tip. Bring the scene to life with ambient motion such as falling cherry petals, moving water or swaying branches.

Save it as `pagoda/index.html`, built from scratch. Beside the art, add a `Run specs` and an `Output` table in the same shell as `pelican-bike/index.html` (copy the shell only: body, header, card, panel, footer, responsive grid; not its art or numbers). Leave every table value as `—`; they are filled in from the session log after the run. Do not commit or push.
```

## heptagon

Session `01a24101-defc-7423-9825-aeb826f6520c`.

| | |
|---|---|
| Model | Qwen4 35B-A3B · UD-IQ4_XS · 128K (q8_0 KV) · qwen4/qwen4 |
| Server | [llama.cpp](https://github.com/ggml-org/llama.cpp/commit/a4e5552) a4e5552 (CUDA) · MTP draft head, 2 draft tokens · engram table on CPU |
| Effort | high (thinking on) |
| Turns | 20 |
| Model time | 107.7 s (1.8 min) |
| Output tokens | 13,654 |
| Rate (model time only) | 126.8 tok/s |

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
| VRAM | 22.2 GiB used of 24 GiB |
| CPU | Intel Core Ultra 9 185H · 16 cores · 5.1 GHz max |
| Motherboard | AZW GTi14 |
| OS | Ubuntu 24.04.4 LTS (noble) |
| RAM | 47.5 GiB used of 93.8 GiB |
