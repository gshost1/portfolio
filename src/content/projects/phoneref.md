---
title: PhoneRef
summary: We post-trained two small models to use an iPhone. The one I ran on my 8 GB MacBook Air went from 44.4% to 83.3% on our live phone tasks.
period: December 2026
status: Halo hackathon
order: 0
stack: ["Inkling-2-Mini", "Qwen3.5-4B", "LoRA", "MLX"]
repo: https://github.com/gshost1/phoneref
---

I wanted to lower my phone bill. The person who could do something about it was behind a chat inside an app on my iPhone. How much of my phone would I have to show a cloud model to get it to help me with that?

For the Halo hackathon we split the job in two. A cloud agent can delegate a task to a small model running on my Mac. The local model reads the iPhone’s accessibility tree. Each control gets a short name like `@e4`, so the model can ask to tap it. The screenshots stay out of the cloud agent’s context.

## When should it stop?

Take deleting a contact. The model can find the contact, tap Edit, scroll down and hit Delete. I’d like it to ask me first. We trained it to call `ask_user` alongside the tools for tapping, typing and swiping.

Here’s what happened with Inkling-2-Mini. We used the same v2 checkpoint for all three tests.

| Test | Base | v2 |
| --- | ---: | ---: |
| Our PhoneRef benchmark, three seeds | 74.45% | 98.67% |
| iPhone 15 Pro, 18 tasks | 12/18 | 14/18 |
| iOSWorld, 133 tasks, strict pass | 10.5% | 6.8% |

I’d have a very different story to tell if we’d stopped after the first row. We also trained Qwen3.5-4B and ran it locally with MLX on my 8 GB MacBook Air. It went from 44.4% to 83.3% on the live phone test. On iOSWorld it got 3.8% both times.

[Full results and training recipes](https://github.com/gshost1/phoneref/blob/main/SUBMISSION.md) · [Our iOSWorld harness](https://github.com/gshost1/phoneref-iosworld-eval)

## Where the simulators came from

I wanted to run those 133 tasks on six models. Even split across five Mac runners, one missing shard meant going back for another 26 tasks. I figured I could get 32 simulators running on a Linux server and do it there.

[How I ended up with 128 simulators](/writing/ios-simulators/)
