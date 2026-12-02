# SO Claus: voice-driven SO-101 manipulation · 1st place at Mosaico Physical Education Vol. 1

[![1st place](https://img.shields.io/badge/1st_place-Mosaico_Physical_Education_Vol._1-d4a017)](#the-challenge)
![Python 3.13](https://img.shields.io/badge/python-3.13-3776ab)
![LeRobot](https://img.shields.io/badge/LeRobot-0.7-ffcc4d)
![Policies](https://img.shields.io/badge/policies-ACT_%C2%B7_SmolVLA-555)
![ElevenLabs Agents](https://img.shields.io/badge/voice-ElevenLabs_Agents-000)
![MuJoCo](https://img.shields.io/badge/sim-MuJoCo-2b6cb0)

**A judge speaks to the robot. An LLM voice agent plans the request as a queue of short skills,
and 13 small ACT policies run that queue on a real SO-101 arm.**
Built in 48 hours by team **FunCatsEast** at the Mosaico *Physical Education Vol. 1* hackathon
(Milan, 27–29 November 2026): **1st of 10 teams with 67 points** (2nd: 51, 3rd: 49), including
the +5 bonus for the most qualified data contributed to Mosaico.

[Pitch deck (PDF)](docs/presentation.pdf) · [Architecture](docs/ARCHITECTURE.md) ·
[Voice agent](docs/VOICE_AGENT.md) · [Code tour](docs/CODE_TOUR.md) · [Digital twin](laptop/sim/README.md)

<table>
  <tr>
    <td align="center" width="50%"><img src="docs/media/judging_run.webp" width="400" alt="A judged cube-tower run in front of the room, driven by voice, no teleoperation"></td>
    <td align="center" width="50%"><img src="docs/media/team_first_place.jpg" width="400" alt="Team FunCatsEast, 1st place"></td>
  </tr>
  <tr>
    <td align="center"><sub>A judged run in front of the room: a voice command at the laptop, then the stacking policies build the tower. 1.5× speed, no teleoperation. <a href="docs/media/judging_run.mp4">Full video with audio</a></sub></td>
    <td align="center"><sub>Team FunCatsEast, 1st place</sub></td>
  </tr>
</table>

## At a glance

| | |
|---|---|
| **13** ACT policies | one per (skill, object), chained into **3** named sequences |
| **911** episodes, **3 h 54 min** | pushed to Mosaico across 21 datasets: 31% of everything the room recorded |
| **52.5 GB → 2.35 GB** | image parquet sent over the venue wifi as AV1 video, decoded back on the GPU box |
| **17–52 min** per policy | ACT, 20k steps on an RTX PRO 4500 |
| **312** episodes, **3** teams | one SmolVLA fine-tune on our demos plus other teams' data, conformed to our layout |
| **12** voice tools | every call returns at once, so the conversation never stalls while the arm moves |

## The challenge

Each team had an SO-101 leader/follower pair, a wrist camera, a static camera, a cloud GPU, and
access to **Mosaico**, a shared robotics data store where every team's recordings are visible to
every other team. A three-person jury set each task up at random at the team's station and ran it
three times. A trial counts only if it is autonomous: touching the robot or the objects, restarting
mid-trial or teleoperating is an intervention, while giving the instruction or talking to the robot
as part of the design is not.

| Task | Goal | Points |
|---|---|---|
| 1. Toy packing | pick the requested Christmas figurines and put them in a box | 10 |
| 2. Shape rack | put five shapes on their matching pegs | 15 |
| 3. Cube tower | stack three cubes, then push the tower forward 1 cm without it falling | 20 |
| Voice (ElevenLabs) | voice drives the robot or explains it from its own Mosaico data; latency, interruptions | 20 |
| AI and technical approach | learning beyond hard-coded motion, real use of the Mosaico data, generalisation | 20 |
| Innovation and creativity | novelty, originality, ambition | 15 |
| Data bonus | most qualified data in Mosaico: valid, non-duplicate, recorded during the event | +5 / +3 / +1 |

Task points split into successful trials, best accuracy and robustness (no human intervention).

55 of the 100 points did not depend on the arm. We built one system that scores in every
category at once, rather than spending the 48 hours on one perfect policy.

## System architecture

```mermaid
flowchart LR
    J([Judge speaks]) --> A["ElevenLabs agent<br/>LLM planner, 12 tools"]
    A -- "HTTPS tool call<br/>ngrok + bearer token" --> S["Tool server<br/>laptop/orchestrator"]
    S -- "returns at once<br/>with a spoken line" --> A
    S --> Q["Skill queue<br/>worker thread"]
    Q -. "opt-in" .-> H["Homing<br/>scripted joint move"]
    Q --> R["lerobot-rollout<br/>ACT per (skill, object)"]
    H -.-> R
    R --> ARM[[SO-101 follower]]
    ARM -. "opt-in" .-> G["Self-check<br/>gripper · HSV stack"]
    Q --> JR[("Rollout journal<br/>JSONL")]
    G -.-> JR
    JR -. "opt-in publisher" .-> M[("Mosaico<br/>ours + every team's")]
    S -- "ssh → cloud → mosaico CLI" --> M
    S --> UI["Judges' screen /ui<br/>polls /state at 1 Hz"]
```

Dashed edges are implemented and tested from the terminal, but were switched off in the
configuration we demoed (see [what ran on demo day](#what-ran-on-demo-day)).

![The system slide from the pitch deck](docs/media/slide_system.png)

## Key engineering decisions

### 1. Language in the planner, skills in the policies

ACT sees only camera images and joint angles. It never reads the task sentence, so one ACT policy
cannot be told *which* figurine to pick. Instead of one language-blind monolithic policy, every
task is split into short sub-skills, with one policy per (skill, object) pair registered in
[`laptop/skills.toml`](laptop/skills.toml). The LLM agent does the planning: "pack the snowman
and the tree" becomes two `run_skill` calls, and phrasings nobody wrote down still work. Aliases
absorb speech-to-text errors ("christmas three" resolves to the tree).

| Task | Sub-skills on the arm | Demos per policy |
|---|---|---|
| Toy packing | `pick_and_box` × {bear, snowman, tree} | 50 |
| Shape rack | `place_on_rack` × {circle, triangle, pentagon, rectangle, square} | 58–60 |
| Cube tower | `stack_cube` × 4 orders, then `push_stack` | 49–50 |

**Trade-off:** 13 sets of weights instead of one. In return, each policy trains in 17–52 min, a
failed grasp costs one step rather than the whole task, and the judge chooses the build order by
voice ("tower from the left": purple first, green on purple, push).

### 2. Non-blocking tools, so the voice never goes quiet

A skill takes 15–30 s, and a voice agent that blocks on a 30 s tool call falls silent. Every tool
therefore returns immediately with a `spoken` sentence to read out. The skill joins a queue, and a
single worker thread ([`server.py`](laptop/orchestrator/server.py)) drains it one rollout at a
time, so a new request queues instead of being refused. The agent polls `status`. The judges'
screen polls `/state` once a second and is served only on loopback, so the ngrok tunnel cannot
reach it. Tool definitions for the ElevenLabs dashboard are generated from the registry, so the
agent cannot drift from what is actually trained.

![The judges' screen at /ui: animated scene, SO Claus, live transcript](docs/media/scene_task1.jpg)

### 3. A person ends each step, not a timer

ACT has no notion of "done": it keeps retrying inside its action chunks. Fixed timeouts cut slow
successes short. In the demo configuration (`[run] manual_stop = true`), the person watching says
"done" and the queue moves on, or says "stop" to kill the motion and drop the plan. Per-skill
timeouts sized from the demos (p90 episode length + 2.5 s) are kept for unattended runs. Under the
event rules this is normal voice interaction, not a human intervention.

<img src="docs/media/judging_voice_log.jpg" alt="SO Claus side log during judging: the team closes the step by voice and the run is logged as checked by human" width="480">

### 4. Deterministic homing against out-of-distribution starts

Chained skills fail when skill N+1 starts from a state its demos never covered.
[`homing.py`](laptop/orchestrator/homing.py) drives the arm to a fixed joint pose before each skill
with a closed loop. The loop steps toward the target because LeRobot's `max_relative_target` caps
every command, and it leaves torque on so the arm does not sag before the policy takes over. If
the pose is not reached, the skill is refused. The pose was not hand-picked: it is the last frame
of 76 demo episodes, where all three figurine policies already converge (shoulder lift −102.2°,
σ 0.5°). So homing is a short correction, not a journey.

### 5. Asymmetric physical self-assessment

The robot grades itself only where a measurement can be trusted, and only in the direction it can
be trusted:

- **Gripper: one-way failure detection.** The gripper is a normalised 0–100 joint. After a
  put-it-in-the-box skill, jaws still held apart mean the toy never left
  ([`grasp.py`](laptop/orchestrator/grasp.py)). That is logged as a failure with no human in the
  loop. "Empty" is never upgraded to success, because the expected end state is not proof.
- **Camera: two-way goal verification.** The cube tower is the one task with a machine-readable
  goal. [`vision.py`](laptop/orchestrator/vision.py) thresholds each cube colour in HSV, takes the
  largest blob per colour, checks that the blobs are vertically aligned, and orders them by height.
  A colour order that matches the request is evidence of success; a mismatch is evidence of
  failure.

Every rollout lands in `outputs/journal/rollouts.jsonl` with `graded_by` set to `gripper`,
`camera` or `human`, and ungraded runs stay ungraded. Asked "how reliable are
you?", the agent answers from graded runs only, and says so when there are none. The publisher
([`publisher.py`](laptop/orchestrator/publisher.py)) writes each final run back to Mosaico as its
own sequence, with outcome, policy and spoken instruction as metadata, next to the demos the
policy learned from.

### What ran on demo day

The judges graded by voice, and a sensor that is confidently wrong in front of a judge is worse
than no sensor. So the sensors shipped as opt-in flags, each measured on the arm before use:

| Feature | Status | Switch |
|---|---|---|
| Per-skill ACT + LLM planning | on | — |
| Non-blocking tools, queue, `/state` | on | — |
| Person ends each step | on | `[run] manual_stop` |
| Homing to the measured pose | off | `[home] enabled`, `just home` |
| Gripper failure detection | off | `[grasp] enabled`, `just grasp` |
| HSV tower verification | off (terminal only) | `[stack] enabled`, `just verify` |
| Publish runs to Mosaico | off | `MOSAICO_AUTOPUBLISH=1` |
| Warm rollout worker (~10 s → ~1 s startup per skill) | off | `ROLLOUT_WARM=1` |

## Data: record, share, pool, train

```mermaid
flowchart LR
    REC["Record on laptop<br/>parquet frames"] --> VID["Encode AV1<br/>52.5 GB → 2.35 GB"]
    VID -- "rsync over venue wifi" --> DEC["Decode on GPU box<br/>back to images"]
    DEC --> PUSH["just push"]
    PUSH --> MOS[("Mosaico")]
    MOS --> EXT["just extract / harvest<br/>ours + other teams"]
    EXT --> CONF["Conform + merge<br/>rename, rotate, retask"]
    CONF --> TRAIN["Train<br/>ACT / SmolVLA"]
    TRAIN --> PULL["Pull checkpoint<br/>register in skills.toml"]
```

![911 episodes pushed to Mosaico, 31% of the room](docs/media/slide_data_contribution.png)

- **Demonstrations.** Recorded by leader–follower teleoperation, 50–60 per policy, with one fixed
  camera layout for every dataset.
- **Bandwidth.** The venue wifi uploaded at under 1 MB/s. Frames were shrunk at record time
  (wrist 640×360, front 320×240, 30 fps) and shipped as AV1 video
  ([`convert_to_video.py`](cloud/scripts/convert_to_video.py),
  [`convert_to_images.py`](cloud/scripts/convert_to_images.py)). States, actions and timestamps
  stay bit-identical; images come back at about 39 dB PSNR.
- **Harvesting the room.** [`harvest.py`](cloud/scripts/harvest.py) polled Mosaico and indexed
  142 datasets as they landed. Of 2,006 episodes shared by the other nine teams, 747 could not be
  read (malformed metadata), and none of the usable ones matched our camera layout as recorded. [`conform_dataset.py`](cloud/scripts/conform_dataset.py)
  renames cameras, rotates the wrist view 180°, resizes, and copies our schema, while leaving
  actions and states untouched. It streams in batches because some teams shipped single 4–8 GB
  parquet files.
- **Two policy tracks.** ACT specialists did the tasks. In parallel, a SmolVLA fine-tune
  (vision-language backbone frozen, batch 64, 20k steps, 4 h 14 min, loss 0.34 → 0.042) learned
  all figurines from one sentence each, on 312 episodes: 250 of ours plus 62 conformed from two
  other teams. Only a 200 MB delta was shipped back, not the 907 MB checkpoint
  ([`smolvla_delta.py`](cloud/scripts/smolvla_delta.py)). It drove the arm on first runs; there is
  no success rate yet.

![ACT specialists versus SmolVLA](docs/media/slide_two_tracks.png)

## Digital twin

A MuJoCo model of the SO-101 ([`laptop/sim/`](laptop/sim/README.md)) replays any episode, from
Mosaico or from disk, mirrors the arm live during teleop or rollout, and draws the policy's planned
action chunk. Solid arm = measured joints; blue ghost = commanded action; orange line = gripper
path. A per-joint offset reconciles LeRobot's mid-sweep calibration with the model's zero pose;
without it the gripper went 4 cm through the table.

| Push tower (from Mosaico) | Shape rack: circle | Bear into the box |
|---|---|---|
| [![push](docs/media/push_tower_ep3.jpg)](docs/media/push_tower_ep3.mp4) | [![circle](docs/media/circle3.jpg)](docs/media/circle3.mp4) | [![bear](docs/media/bear15_mosaico.jpg)](docs/media/bear15_mosaico.mp4) |

## Failures worth knowing about

- **Recording dropped to 0.3 Hz:** iCloud was re-uploading 400–800 MB episode files from the
  Desktop. Data, models and the venv now live outside iCloud, which also hid `.pth` files that
  Python 3.13 then skipped.
- **Cameras swapped between runs:** macOS renumbers them on every USB re-enumeration.
  [`resolve-cameras.sh`](laptop/scripts/resolve-cameras.sh) resolves them by name at every run.
- **Wrist camera stalls under fast motion:** it shared a USB hub with the servo bus. It now has
  its own port.
- **OOM-killed training:** dataset merges ran next to three trainings on a 30 GB box, and one
  6.8 GB parquet hit Arrow's 2 GB offset limit. Heavy jobs now run at a high OOM score, so the
  kernel kills them instead of the training.
- **SmolVLA camera mapping lost at rollout:** `lerobot-rollout` dropped the rename map saved at
  training time. `just rollout` reads it back from the checkpoint.

## Repository layout

```
laptop/                  runs next to the arms (macOS)
  orchestrator/          tool server, queue + executor, homing, settle, grasp and HSV checks,
                         rollout journal, Mosaico bridge and publisher, judges' screen (ui/)
  skills.toml            registry: one entry per policy, aliases, timeouts, sequences, sensor flags
  sim/                   MuJoCo digital twin of the SO-101
  scripts/               camera resolver, voice launcher, tool-config check, dataset helpers
  calibration/           arm calibration shared by the team
  justfile               record, upload, rollout, up, skill, order, sim-*
cloud/                   GPU box: the only machine that reaches Mosaico
  scripts/               harvest, AV1 encode/decode, conform, merge, retask, publish runs
  justfile               push, extract, harvest, train, train-skill, finetune
docs/
  presentation.pdf       final pitch deck
  ARCHITECTURE.md        design decisions and known limits
  CODE_TOUR.md           one spoken sentence traced down to a motor command
  VOICE_AGENT.md         wiring the ElevenLabs agent, tool by tool
  STARTER_GUIDE.md       the organisers' setup guide: install, calibrate, record, train
  media/                 photos, slides, twin renders
```

## Quickstart

Hardware: an SO-101 leader/follower pair, a wrist camera and a static camera. Software: `uv`,
`just` and Python 3.13 ([PREREQUISITES.md](PREREQUISITES.md)). Setup, calibration, recording and
training follow the [starter guide](docs/STARTER_GUIDE.md).

```bash
cd laptop
just setup                                 # creates .env from .env.example, installs deps
just skills                                # what is registered, and which checkpoints exist
just up-rehearse                           # full voice stack with no arm: every skill is a no-op
just skill pick_and_box bear               # one sub-skill on the arm
just order "pack the bear and the tree"    # plan and run a typed instruction
just up                                    # tool server + ngrok tunnel; judges' screen at localhost:8787/ui
just sim-replay push_tower 3               # replay an episode in the digital twin
```

On the GPU box:

```bash
cd cloud
just push bear_horizontal                  # dataset → Mosaico
just harvest --once                        # pull every team's datasets out of Mosaico
just train-skill bear_horizontal           # ACT, tuned settings, 20k steps
```

Checkpoints and datasets are not in the repository (hundreds of MB each). The datasets live in
the event's Mosaico store as `Fun-Cats-East_<dataset>_episode_NNNNNN`.

## Team

**FunCatsEast:** Kirill Kolotilin · Riccardo Rossini · Ferdinando Conte

<table>
  <tr>
    <td align="center" width="50%"><img src="docs/media/teleop_leader_follower.jpg" width="400" alt="Recording a demonstration: the leader arm drives the follower"></td>
    <td align="center" width="50%"><img src="docs/media/team_at_work.jpg" width="400" alt="The team working on the voice stack"></td>
  </tr>
  <tr>
    <td align="center"><sub>Recording a demonstration: the leader arm (right) drives the follower</sub></td>
    <td align="center"><sub>Wiring the voice agent to the arm</sub></td>
  </tr>
</table>

Photos by [@lea_sarra](https://www.instagram.com/lea_sarra/).

## Acknowledgements

Built on the [Mosaico starter repo](https://github.com/mosaico-labs/hackathon-physical-education-vol1),
[LeRobot](https://github.com/huggingface/lerobot), [Mosaico](https://mosaico.dev),
[ElevenLabs Agents](https://elevenlabs.io/docs/agents-platform/overview), and the SO-101 MuJoCo
model from [TheRobotStudio](https://github.com/TheRobotStudio/SO-ARM100) (Apache 2.0, see
`laptop/sim/so101/LICENSE`). Under the event rules, results created during the hackathon are
assigned to Mosaico S.r.l.
