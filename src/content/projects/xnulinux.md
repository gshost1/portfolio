---
title: XNU/Linux
summary: I restored 128 macOS guests with iOS Simulator already running on one ARM Linux server in 19.983 seconds. Then I tried 256.
period: November 2026 to now
status: experimental fork
repo: https://github.com/gshost1/xnulinux
order: 5
stack: ["arm64 Linux", "XNU", "KVM", "Firecracker"]
---

I wanted to benchmark [PhoneRef](/projects/phoneref/) on 133 tasks. My MacBook Air has 8 GB of RAM. I figured I could rent an ARM server, run 32 iOS simulators, finish the benchmark and give the server back.

[Watch the 128-simulator replay at 4×](/writing/ios-simulators/wall-128-maps-4x.mp4) · [Read the full experiment](/writing/ios-simulators/)

## What I forked

[AFK-surf’s xnulinux](https://github.com/AFK-surf/xnulinux) runs XNU, the macOS kernel, alongside Linux on ARM. My first job was getting the macOS disk and the software rendering stack built on Linux without a Mac. That got me to a desktop. I still needed a way to make a lot of copies of a running simulator.

I put the Linux guest running XNU inside Firecracker on a bare-metal ARM host. Once the simulator was running, I took a snapshot. Each copy can read the same memory pages until it writes to one, at which point it gets its own copy of that page.

## How I checked the phones

All 128 guests had replied and been reseeded after 19.983 seconds. Then I had WebDriverAgent tap Maps in TrailBlaze in four groups of 32. I checked the screenshots from `simctl` for the orange tab. All 128 showed Maps.

At 256 guests with four vCPUs each, 228 showed Maps and 28 hit a kernel panic. With two vCPUs the panics went away. Every tap returned success, but even with an eight-second wait I could only verify 78 Maps screens.

That’s the problem I want to solve before I grade a model on what it does next. The full six-model benchmark is still ahead of me.
