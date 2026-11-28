---
layout: post
title: "NES Tennis RL Measured Returns"
date: 2026-11-27 00:00:00 -0500
description: "Background from the previous article - a watchdog was pausing most NES Tennis training episodes at frame 300. Removing the pause moved the value loss, but the earlier policy did not play: it stood still or mashed buttons, served only by accident and never returned a CPU shot. Serve/return priming doubled measured returns, and a label-shuffle control reproduced the gain."
image: /assets/previews/tennis-returns.gif
math: true
---

**TL;DR** - A watchdog in the Lua bridge pressed Start whenever 300 frames passed without a score change, which pauses NES Tennis. When random play resolved a point, the median was 410 to 485 frames, so most episodes were frozen before they could score. Removing the pause moved the value loss off zero, but the policy that had been training did not play: it stood still or mashed buttons, served only by accident, and never returned a CPU shot. That run did not produce a winning policy. The main new result is negative: a short supervised pass on serve and return windows doubles measured racket contacts and returns, then a control with shuffled action labels reproduces the same gain. At 200 updates the gain follows the shot rate, not the exact action pairing, and it reverses on a second base checkpoint.

## NES Tennis RL: going somewhere from nowhere

In my [previous post](https://snaveenmathew.github.io/tech_non_tech_blog/2026/10/24/NES-Tennis-RL.html), the recording pipeline worked and the policy did not. It did not play. It either stood still or mashed buttons; a serve only happened by accident, and it never returned a CPU shot. The early runs suggested it had learned that refusing to serve was 'more rewarding' than serving: button mashing mostly lost the point, and learning to win it was nearly impossible. That was not the reward function's fault. The CPU is a surprisingly effective adversary for a model that learns to play by tracking the motion of the ball in a video.

I came up with a hierarchical PPO plan. This post covers what changed in the codebase and the first results. In the previous article I claimed the problem was close to 'solved'. That claim did not hold. The progress is real, but smaller than I implied.

### The pause at frame 300

The previous bridge had a stall watchdog after 300 frames without a score change. It began a button hold, starting with Start. In NES Tennis, Start pauses the game. Uniform random play needed a median of 410 to 485 frames to decide a point, so the watchdog usually froze the episode before a point could resolve. I confirmed the pause in Mesen, turned the watchdog off, and patched Start out of the pause path. A 10,000-frame check compared the action the policy chose with the input the emulator applied: zero mismatches and zero interventions. The patch is a registered ROM variant.

The harness also produced patched variants that start with the player serving or receiving, at a fixed CPU level and service side, so the serve and return trials below start from comparable states.

### What the rerun showed

With the watchdog off, the existing flat PPO reran for 30 updates (245,760 steps at 86 to 92 frames per second) on the same 13 recorded points.

| signal | before | rerun |
| :--- | ---: | ---: |
| value loss | ≤ 0.0001 in 21 of 23 updates | 0.0015 to 0.0081 |
| entropy | 0.99 → 2.18 | 1.05 → 2.48 |
| reported win rate | 0.0% | 0.0% |

The value loss moved into the range the plan expected once terminal rewards reached the critic. Nothing else did. The policy still stood still or mashed buttons, served only by accident and never returned a CPU shot. Removing the pause fixed a blocked reward signal; it did not turn the earlier policy into a player. That 0.0% is a blind counter, not a result: in plain point mode it only increments for scenario-assigned episodes, so it could not report a point either way.

The rest of the work was instrumentation: an episode log with a denominator, a validity mask so a worker restart is not a lost point, a run spec written before the first update, and a fixed eight-state suite scored every update.

### A fast core, with a caveat

| core | frames per second |
| :--- | ---: |
| Mesen with the Lua bridge | 23 |
| nes-py 9.0.1, in process | 717 |

Both rows run the same patched ROM through the same benchmark; only the emulator core changes - the code that executes the game and hands frames to the agent. Mesen is the desktop emulator I use for reference checks, driven through a Lua bridge that costs a file round trip per step: 23 frames per second. nes-py 9.0.1 is a C++ emulator that runs inside the training process: 717 frames per second. The same number of frames takes about two minutes there for every hour on the bridge.

The same ROM means both were given the same game; it does not prove they reproduce it the same way (parity of the game across emulators). The one cross-check so far is a scripted serve, which produced the same sequence of game states on both cores, within 3 frames. That is not pixel equality, and it is one serve, not a distribution. The planned comparison has not been run. Every measurement below is a nes-py result. Mesen remains the reference; the fast core is an experiment engine, not a substitute.

### Terms

The measurements below reuse a small vocabulary, collected here once instead of at each use.

| term | meaning here |
| :--- | :--- |
| serve in | the serve cleared the net, measured from the ball sprite |
| contact | the ball's ground shadow reverses beside the racket, with a shot press |
| return | a player-side contact, then the ball crosses the net toward the CPU |
| survival | the old metric: no score change in the 180 frames after the serve bounced; an untouched rally counts |
| shot probability | how often the policy presses a shot button on held-out states |
| sticky actions | the chosen action repeats for several frames instead of resampling every frame |
| priming | a short behaviour-cloning pass on the shared policy, using serve and return windows from recorded points |
| sham | the same pass on windows outside the serve and return intervals |
| permuted labels | the same windows and actions, with which action belongs to which state shuffled |
| fresh base | a separate checkpoint from a 1,024-step run, close to the initial policy |
| dose | the same pass stopped at 50, 200 or 500 updates |

### Baselines

Probe H ran 330 episodes for each policy and each starting side, at Level 1, deuce, with a 900-frame limit.

| policy | serving | receiving |
| :--- | ---: | ---: |
| idle | 0% (330 timeouts) | 0% |
| A every 30 frames | 0% (330 timeouts) | 0% |
| uniform random | 21.5% | 7.9% |
| sticky random | 25.8% | 11.2% |

Random play is neither zero nor good. Serving requires timing - a one-frame A press inside a specific frame window produced a serve attempt. The hard part is what happens to the ball after the hit.

### Measuring a return instead of surviving

Survival was the wrong signal. The game takes about two seconds to award a point after the ball lands, so a rally the player never touched also survived it. The replacement reads the ball and its ground shadow from the sprite buffer, which separates a racket that reached the ball from a rally that simply did not end.

| check | result |
| :--- | ---: |
| baseline survival ≥ 180 frames | 46/100, of which 3 real returns; 28 unresolved at 400 frames |
| ball sprite matches ROM tile bitmap | 99.1% of ball-tile frames |
| no-press control | 0 contacts, 0 returns in 20 trials |
| scripted tracker bot | 100% contact, 100% return in 12 trials |

### The sub-model idea, first attempt

The plan was to stop training one policy over a whole point and train several sub-models with narrower goals. The first attempt was not a separate network, just a short behaviour-cloning pass on the shared policy using serve and return windows from the recorded points. Let's call it 'priming'.

The pass sampled 23 windows from 9 training points and held out the other 4 points. Each variant got 200 updates at batch 8 and learning rate $3 \times 10^{-5}$ from the same 204,800-step checkpoint, then 100 serve trials and 100 return trials with fixed seeds. Return trials start at the CPU's serve contact, so the player gets the whole flight.

| variant | serve in | racket contact | real return | player points |
| :--- | ---: | ---: | ---: | ---: |
| baseline | 55% | 13% | 12% | 0 |
| serve + return primed | 78% | 27% | 24% | 6 |
| serve-only primed | 81% | 20% | 20% | 2 |
| return-only primed | 74% | 29% | 25% | 6 |
| permuted labels | 72% | 29% | 23% | 8 |
| sham (non-serve/return windows) | 33% | 19% | 14% | 4 |

The combined pass doubles returns, from 12% to 24%, and lifts serve-in from 55% to 78%. Six player points out of 100 is not a winning return game.

Then the controls:

| comparison | serve in | real returns |
| :--- | ---: | ---: |
| primed vs base | 78 vs 55 (p = 0.0009) | 24 vs 12 (p = 0.042) |
| sham vs primed | 33 vs 78 (p < 0.001) | 14 vs 24 (p = 0.104) |
| permuted vs primed | 72 vs 78 (p = 0.414) | 23 vs 24 (p = 1.000) |
| primed at the fresh base | 73 vs 70 (p = 0.754) | 15 vs 43 (p < 0.001) |

The sham spent the same budget on 18 windows outside the serve and return intervals, so it never saw a serve or return state. It cut shot probability from 0.188 to 0.038 and dropped both rates. Permuting the labels reproduced the gain. The pass mostly changes how often the policy presses shot - the exact pairing is not what carries it.

The fresh base is the only other checkpoint with the same architecture: a separate run saved after 1,024 steps, close to the initial policy. It returned 43% of serves while pressing less (0.145), because it got into position early. The same pass took it to 15% returns. The pass moves how often the policy swings, and the outcome depends on where the base already sits: it helps a base that presses too little and hurts one that already returns without pressing.

<figure>
  <img src="../../../data/tennis_priming_results.png" alt="Bar charts of serve-in and real-return rates for the priming variants, and of returns at two base checkpoints.">
  <figcaption>Fast-core results, 100 trials per cell. Left: priming against the 204,800-step base raises serve-in and real returns, while the sham lowers both. Right: the same pass raises returns at that base and lowers them at a second base that already returned 43% of serves.</figcaption>
</figure>

The dose run shows a step, not a dose response:

| updates | 0 | 50 | 200 | 500 |
| :--- | ---: | ---: | ---: | ---: |
| serve in | 55% | 64% | 78% | 80% |
| real returns | 12% | 15% | 24% | 23% |
| held-out shot probability | 0.188 | 0.189 | 0.271 | 0.275 |

The change happens between 50 and 200 updates and then stops. Return-only is the exception, still improving at 500 updates (31%, p = 0.002), so where the windows come from still matters even when the exact pairing does not.

### The model lineage

| model | what it is | training | role in this post |
| :--- | :--- | ---: | :--- |
| 13-leaf hierarchy | recurrent visual encoder, a manager over seven skills, 27 actions per skill, staged reverse curriculum | 1.9M env steps | frozen comparison arm; different architecture, not evaluated here |
| flat recurrent PPO ("base") | same encoder, 27 actions, sparse point reward | 204,800 env steps | the base for every priming number |
| fresh flat PPO | same architecture, separate run | 1,024 env steps | second base; already returned 43% without pressing |
| serve + return primed | base plus 200 behaviour-cloning updates on 23 windows from 9 points | 200 updates | the checkpoint in the clips |
| dose variants | the same pass stopped at 50, 200 and 500 updates | 50-500 updates | shows a step, not a dose response |

The hierarchy and DQfD checkpoints are different models, so "later in training" is untested; the fresh base is a separate run at 1,024 steps, not a later point on the same curve. The ROM variants, episode log, GAE mask, run spec, contact detector and fast core changed the measurement rig. Rightly so, none of them added a policy.

### What it looks like

Every clip below is the serve + return primed checkpoint (base policy not included). I tried to get the gifs to match the natural play speed of the original NES Tennis ROM.

<figure>
  <img src="../../../data/tennis_rl_serve.gif" width="512" height="480" style="image-rendering: pixelated;" alt="Five serves from the primed policy, from toss to the ball reaching the CPU.">
  <figcaption>Five serves from the primed checkpoint, toss to the ball reaching the CPU. The 100-trial serve-in rate is 55% to 78%.</figcaption>
</figure>

<figure>
  <img src="../../../data/tennis_rl_return.gif" width="512" height="480" style="image-rendering: pixelated;" alt="Five returns after a CPU serve, with the ball crossing the net back toward the CPU.">
  <figcaption>Five returns after a CPU serve. The 100-trial return rate is 12% to 24%. This 48-trial capture was flat (9/48 base, 8/48 primed), so it shows the stroke, not a sampled improvement.</figcaption>
</figure>

<figure>
  <img src="../../../data/tennis_rl_rally_won.gif" width="512" height="480" style="image-rendering: pixelated;" alt="Two whole points won by the primed policy after at least one return.">
  <figcaption>Two points that included at least one return and ended with a player point. In the 96-trial clip sample, that went from 0/96 to 5/96.</figcaption>
</figure>

<figure>
  <img src="../../../data/tennis_rl_rally_lost.gif" width="512" height="480" style="image-rendering: pixelated;" alt="Two whole points lost by the primed policy after at least one return.">
  <figcaption>The same condition when the CPU won: 5/96 to 8/96. A return still loses more rally points than it wins.</figcaption>
</figure>

| event | base | primed | basis |
| :--- | ---: | ---: | :--- |
| serve crossed the net | 55/100 | 78/100 | 100 trials; old label "serve landed in" |
| CPU serve returned | 12/100 | 24/100 | 100 trials |
| racket contact on return trials | 13/100 | 27/100 | 100 trials; old label "timed rally contact" |
| point won, legacy serve protocol | 2/100 | 16/100 | 100 trials starting 8 frames after the landing; not a match win rate (CPU 69/100) |
| return the CPU got back | 6/96 | 13/96 | clip sample |
| rally point won after a return | 0/96 | 5/96 | clip sample |
| rally point lost after a return | 5/96 | 8/96 | clip sample |

Clip rows illustrate, 48 trials per anchor; the 100-trial rows are the evidence.

### What this means for the sub-models

A behaviour-cloning pass on a shared trunk changes how often the policy swings. It does not give serve or return their own objective, and it does not teach timing; no skill gained yet.

Each sub-model needs its own reward and start distribution: serve from the toss, return from the CPU contact, with varied start states, input delay and sticky actions. The 13-leaf hierarchy is still frozen as a comparison arm. Any future sub-model should report contacts, returns and points with denominators, plus sham and permutation controls.

### What is still missing

No checkpoint has a measured match win rate against the built-in AI, the detector has not been checked in Mesen, and the fast core has only one determinism check. Every primed number above is a nes-py skill measurement.

The next three steps: the random-policy comparison at $n \approx 330$ in both cores; randomized serve and return start banks and PPO training on each sub-model's own sub-goal; a Mesen evaluation with contacts and returns beside the points.

I still do not have a winning policy. What changed is that a failed experiment now says why it failed, and I may have a path toward a winning policy.

Code is at [github.com/SNaveenMathew/tennis_rl_production](https://github.com/SNaveenMathew/tennis_rl_production).

---
*Tags: Reinforcement Learning, NES, Emulation, Imitation Learning, Hierarchical RL*
