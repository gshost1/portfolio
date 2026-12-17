---
title: How I got 128 iOS Simulators running on one Linux server
date: 2026-12-17
summary: My MacBook Air has 8 GB of RAM. I wanted 32 iOS Simulators for a benchmark, got 128 to tap Maps on one Linux server and ran into 28 kernel panics trying for 256.
---

I’d been wanting to run macOS on a Linux server for about 3 months. I don’t have enough RAM on my Mac for the things I want to do.

The two things I kept running into were CI and benchmarking. For CI I had 5 free Mac runners on GitHub for my public repos, which is great, but the queue times get frustrating. Could I use something like Blacksmith? Sure. I wanted to tailor it to me specifically and the work I do.

The benchmarking part takes a little more explaining.

During the Halo hackathon we were working on post-training models that could use an iPhone and run locally on your Mac. In order to show any results you need a benchmark. Okay, how do you benchmark 6 models, 2 base and 4 post-trained, on 133 tasks each using the iOS Simulator?

You either have the hardware to do it or you rent a Mac mini. The minimum allocation I could get was 24 hours.

Well, there is another way. It’s painful and long but it’s free. Use those same 5 Macs GitHub gives you. We split iOSWorld into 5 shards and ran them in parallel on GitHub Actions. On one run the shards took anywhere from 3 hours 6 minutes to 3 hours 33 minutes. On another one GitHub never gave us a Mac for shard 3, so we had to go back and run those 26 tasks separately.

My plan was to rent a bare-metal ARM server for however long it takes to run the benchmark, load 32 simulators on it, run the thing and give the server back. I figured it’d be cheaper than renting a Mac mini for 24 hours and, on top of that, faster.

I got a little carried away with the 32 part. [Here’s the 4× replay of 128 of them running TrailBlaze](/writing/ios-simulators/wall-128-maps-4x.mp4). I also tried 256, which is how I ended up going through screenshots of the same app trying to see which of two tabs was orange.

<video controls playsinline preload="none" width="1280" height="720" style="display:block;width:100%;height:auto;margin:1.5rem 0;border-radius:8px" aria-label="128 simulators running TrailBlaze in four groups, replayed at 4× speed" poster="/writing/ios-simulators/wall-128-maps-4x.png" src="/writing/ios-simulators/wall-128-maps-4x.mp4"></video>

When I stumbled on [AFK-surf’s xnulinux](https://github.com/AFK-surf/xnulinux) on X I figured I could finally run macOS somewhere else. Then I saw it was ARM only.

## Getting macOS to boot

I thought it would be awesome to get this running on x86. You can emulate an ARM machine with QEMU, but given how much work I wanted to run on it, I wasn’t particularly interested in finding out how slow that would be. So we scrapped the x86 idea. This version of macOS already runs on ARM64. How much of it actually depends on the ARM CPU being made by Apple?

AFK-surf already had macOS booting to the desktop, Finder, Safari, etc. The setup I’d seen was running Linux in a VM on Apple Silicon. I wanted to try it on an Arm Neoverse V2 server. Well, no better time to do it than now.

I’ve been learning how this works myself. There are two kernels involved here, Linux and XNU, the kernel macOS uses. Then there’s FKI, the Foreign Kernel Interface, which is basically the middleman between the two.

The part that confused me was how you could have two kernels running on the same CPU. In [xnulinux](https://github.com/AFK-surf/xnulinux#readme), each CPU XNU sees is a Linux kernel thread pinned to a CPU. Say XNU needs Linux to do some I/O. It calls through FKI, Linux handles the request and execution can return to XNU. Both kernels stay in RAM the whole time. And while that’s happening on one CPU, another one can still be running XNU.

One of the first boots got all the way into IOKit. The bare kernel was missing a crypto component that ships in Apple’s kernel collection. We also had to account for the hardware counter running at 1 GHz on the server when XNU expected 24 MHz. There’s a boot argument to scale it. A few weeks later I was doing that conversion by hand to check a panic log.

I ended up renting a Mac anyway to make the disk. Within hours I had macOS 27.2 running on the Linux server with 3 CPUs and software rendering.

On December 14 I ran the whole setup from scratch with one command on two fresh servers, including making the disk without a Mac. All 15 stages and the checks for all 26 apps passed both times.

## Six seconds to boot macOS

By November 26 I already had something I could use for CI. For each job I’d take a device-mapper snapshot of the base disk, keep the changes in RAM and throw them away when the job finished. A headless boot took 5.68–6.57 seconds.

Six seconds to boot macOS is pretty nice. But if I’m going to use this for all my CI, why am I booting the same Mac from scratch for every job? I could boot it once and fork the running machine.

With the simulator I could take that a bit further. What if the phone was already booted too?

## Can we get the iOS Simulator working?

First I had to get one working. I could get `launchd_sim` up but `backboardd` kept crashing.

Initially I thought I needed to run the whole macOS desktop. There were WindowServer errors and I was trying to run headless. So I brought the desktop up and `backboardd` crashed there too.

The stack went through `CA::WindowServer::SimServer::renderer()`. The renderer was null. It turned out the simulator was trying to create a Metal command queue with `newCommandQueueWithDescriptor:` and the CPU implementation of Metal, `XnuCpuMetal`, didn’t have that method.

Once that was implemented, `simctl bootstatus -b` finished in 26 seconds on that run. SpringBoard and `backboardd` stayed up. We actually left the desktop running for a while after that because we still had it written down that the simulator needed WindowServer. When we went back and tried it again without WindowServer or a login session the simulator worked fine.

One of the other fixes was for a Rust `eprint!` in the graphics plug-in. `DTServiceHub` had closed stderr and libdispatch had reused fd 2 for a `kqueue`. So now when the plug-in tried to print an error it was writing to a `kqueue` and panicking.

As soon as I had one phone running without a desktop I wanted to know how many more I could fit on the same server.

## 32 copies of what exactly?

Ideally I’d boot macOS once, boot the simulator, install the apps, get the phone to the point where I can hand it over to a model and save it there. Now if I want to compare the base model with the post-trained one I can give them both a copy of that exact phone.

I was thinking okay, XNU has 8 GiB of RAM, can I just save the 8 GiB, the registers etc. and whenever I need macOS back put it all back where I found it? Well that’s great if all I want to do is use the same Mac twice. I want to use it 32 times simultaneously.

So let’s say I have another 8 GiB right next to it and I copy the whole thing over. Where are the page tables? Well, I just copied those too. Where are they pointing? Right back into the first 8 GiB. I’d really like for both copies of macOS to think they own the exact same physical memory and somehow have Linux figure it out.

Which is how I ended up running Linux inside Linux.

This is also where I had the whole bare metal thing backwards. I thought with [Firecracker](https://github.com/firecracker-microvm/firecracker) I wouldn’t have a hypervisor and could do nested virtualization. Firecracker uses KVM. I needed access to KVM and a CPU with Arm pointer authentication. I couldn’t get KVM on the VMs I was renting. And what am I going to nest? The second Linux just loads `fki.ko` and `xnu.ko` the same way I was doing it before.

Now I can leave those page tables alone. As far as either copy of XNU is concerned, page P is still at the same physical address. Except it’s physical as far as the VM is concerned. Arm has a second stage of translation and KVM gets to say where P actually is on the server, separately for each VM. So I can start out with both of them pointing at the same page on the server and change my mind later.


| Where does guest physical page P end up? | In VM A | In VM B |
| --- | --- | --- |
| I just restored both | Same host page S | Same host page S |
| A wrote to P | A’s private copy | Still S |
| B wrote to P as well | A’s private copy | B’s private copy |

So now instead of trying to pull XNU out of Linux to save it I’m saving the entire Firecracker microVM. The part I find pretty cool is how little you have to do to share the RAM. On [restore](https://github.com/firecracker-microvm/firecracker/blob/main/docs/snapshotting/snapshot-support.md) you can just mmap the same file in every Firecracker process with [`MAP_PRIVATE`](https://man7.org/linux/man-pages/man2/mmap.2.html).

What I couldn’t wrap my head around was how much RAM I’d actually have to allocate for each copy. You can try the part I was stuck on with a single page of memory and Python 3.8 or later on Linux with `memfd` support.

```python
import mmap
import os

fd = os.memfd_create("snapshot")
with os.fdopen(fd, "w+b") as f:
    f.truncate(mmap.PAGESIZE)
    f.write(b"A")
    f.flush()

    def child():
        return mmap.mmap(f.fileno(), 0,
                         access=mmap.ACCESS_COPY)

    with child() as a, child() as b:
        a[0:1] = b"X"
        assert a[:1] == b"X"
        assert b[:1] == b"A"
        assert f.seek(0) == 0
        assert f.read(1) == b"A"
```

I wrote A to the file once. Now I have two children, a and b. Where’s the X I just wrote? Only a can see it. I can even go back and read the file and it still says A. That’s copy-on-write. There’s a bit more work involved when a and b are Macs, e.g. restoring CPU and device state, giving each one somewhere to write to disk and figuring out how to talk to 32 copies of the exact same machine.

What if I write X to b as well? I end up with two private copies of a page with exactly the same thing on them. Linux handles the write before it goes through. It doesn’t compare what I’m about to write with what I wrote in the other VM. Do that in all 32 and I’ve got 32 copies.

I’d seen a number earlier that had me worried, about 104 MB per simulator per hour. But that was from a 3 hour test with 3 simulators per Mac, actively using them, and I wasn’t even forking Macs yet. How much memory do I lose in an hour just leaving 64 of these copies sitting on the Home screen? I didn’t run the 64 long enough to find out.

What I did have was a 10 minute test with a forked Mac and a booted simulator. We changed the order XNU reused free pages in (`vm_free_lifo`). With that change the guest dirtied 462–495 MiB in 10 minutes. Before that it was 2,365–2,466 MiB.

I was curious how much of the speedup came from just skipping the copy. For this comparison I used a 20 GiB build VM without a simulator and tried both ways on the same server, sharing the image and giving each child a full copy up front.

```text
Shared image              ███                  0.54 s
Full private copy         ████████████████████ 3.38 s
```

It took 2.82 seconds to copy 20,581 MiB and about 0.55 seconds to restore once the copy was there. The shared version took 0.54 seconds and I measured 103.5 MiB extra per child in that test.

## 31 out of 32

I used WebDriverAgent to open TrailBlaze, read the accessibility tree and tap Maps. Then I took a screenshot with `xcrun simctl io booted screenshot`. Takes about 37 seconds. 31 finished. One had a kernel panic. The Linux server was fine, no OOM kills.

This one took a while to figure out. We had to get it to panic again with tracing on, and initially we were logging so much that we were dropping events and slowing the whole thing down. We cut down which lock events we logged and kept the CPU switches and calls out of XNU. Eventually we got another panic with no dropped records on any of the 3 XNU CPUs.

I took the addresses out and wrapped the lines here.

```text
Ticket spinlock[<addr>] timeout after 3170356 ticks
cticket: 0x6d, nticket: 0x70, waiting for 0x6e
current owner: <addr> (on CPU 1)
start time: 14653605140, now: 14656775496
timeout: 3000000 @lock_ticket.c:469
```

CPU 2 is waiting for ticket `0x6e`. We’re on `0x6d`. CPU 1 owns the lock and needs to release it for the counter to advance.

The first thing I wanted to know was whether we’d saved the parent with the lock held. We could see the parent release that lock before the snapshot. The child itself had already taken and released it 3 times.

The second was whether 125 ms had actually gone by. We’re messing with the clock to begin with and then we’re pausing the whole machine and resuming it later.

3,000,000 ticks at 24 MHz gives you the 125 ms timeout. Take `now` minus `start time` from the panic and you get 3,170,356 ticks, or 132.10 ms. The start lined up with CPU 2’s spin loop within 1.2 µs and the end was within 36 µs of the panic call.

Okay, so what’s CPU 1 doing for that long?

This is reconstructed from the trace. CPU 1’s times are in seconds. CPU 2 starts waiting 576 ms after resume and spends another 132.10 ms waiting.

```text
CPU 1    610.463707   RELAX
         610.463733   OUT 811
         610.463741   IN  811
                      … no further records

CPU 2    +576 ms      waiting for the lock
         +132.10 ms   elapsed in the wait → panic
```

That’s all we got from CPU 1. It switched out, switched back in 8 µs later and by the time CPU 2 panicked we hadn’t heard from it in 235.2 ms. There was no open call into the host. One of the events we’d cut to keep the trace size down was the fast-path acquire for this particular class of lock, so the best we could do was put the hold somewhere between 140.2 and 235.2 ms.

What helped here was that we’d managed to get a different lock to time out. The first time it was a work queue lock, owned by a different CPU, halfway through the UI task. This time the phone hadn’t even started the task. In both cases the CPU holding the lock stopped making progress.

All 32 machines had resumed within 210 ms of each other. Each microVM had 4 vCPUs, 3 running XNU. That gave us 128 vCPU threads waking up on a 96-CPU server. At one of the points where this child stalled, 23 of the other 31 were reporting that they were ready.

## Huge pages

I’d picked 2 MiB pages because I was trying to get Swift to compile faster. Now I’m trying to figure out why a phone panicked. What does one have to do with the other?

The part I had to go back and learn about was the TLB. Remember the two sets of page tables we just gave ourselves by putting Linux inside Linux? I’d prefer the CPU didn’t have to go through all that every time I wanted to read something from RAM. It remembers translations it’s done already in the TLB. Say I can keep 100 of them. At 4 KiB apiece that gets me 400 KiB. At 2 MiB I can get to 200 MiB with the same 100 entries. Pretty nice for compiling Swift.

Now go back to the Python example and change that one byte from A to X on 32 machines at the same time. How much memory did I just ask Linux to copy? If it copies 2 MiB every time that’s 64 MiB to change 32 bytes. If it’s 4 KiB that’s 128 KiB. And [Linux can split a huge page](https://docs.kernel.org/admin-guide/mm/transhuge.html) so I can’t just multiply by 32 and call it a day.

We ran 20 at a time, switched page sizes, ran another 20 etc. until we had 100 of each on the same server. I also wanted to know if I was even getting huge pages when I asked for them. About 4 GB per VM was actually mapped that way vs zero with 4 KiB.

Comparing the number of faults gets a little weird when 1 page on one side is 512 pages on the other. What I found interesting was how often we’d fault, go back to the very same instruction and fault again. 33% with the huge pages, 14.7% without. Here’s what we saw in the traces.

| 20 children per wave | 2 MiB | 4 KiB |
| --- | ---: | ---: |
| Guest stalls ≥20 ms | 25 | 3 |
| Longest stall | 45.2 ms | 23.7 ms |
| Whole-VM stops ≥20 ms | 4 | 0 |

No panics either way. And then I ran it again with the supposedly better 4 KiB pages and it looked awful. At one point I had the entire VM marked as stopped. I’ve got 3 CPUs, 2 are idle, what’s the third one doing? Running the guest, doing something I don’t trace. Which is a fairly important distinction to make if I’m about to blame Linux for stopping the whole VM.

We went back through the old captures with that fixed. Here’s how many stops of 20 ms or more we could still attribute to the host.

| Same traces, corrected count | 2 MiB | 4 KiB |
| --- | ---: | ---: |
| Attempt 9 | 4 | 0 |
| Attempt 11 | 2 | 0 |

What happened to attempt 10? I left both runs on 4 KiB pages and changed how many Macs I woke up at once, 32 vs 20. I got zero stops either way. On attempt 11 you can actually see the host dealing with memory faults during the 2 stops. Can I go back to the 235.2 ms where I have absolutely nothing from CPU 1 and tell you that’s what it was doing the whole time? No.

I was more interested in whether I could get the 32nd phone to finish at this point. So I kept the 4 KiB pages and went back to the 32, with one other change. I still want all 32 running at once but why do I need all 32 to wake up within 210 ms of each other? Let the first 20 resume, then do the other 12.

We did that 32 times. **1,024 out of 1,024 finished**. I’d love to know which one of the two changes I could get away with dropping but I’m keeping both for now.

## My MacBook Air has 8 GB of RAM. How much do I need for 32 Macs?

I was going to tell you I got 32 Macs to fit in 128 GB. There is a slight problem with that statement, the server I used has 742 GiB.

Each VM saw 28 GiB. I put all 32 in a cgroup, set `memory.max` to 128,000,000,000 bytes and disabled swap for it. I also conveniently left the Mac I made the 32 copies from sitting there paused outside of it, along with the original snapshot.

So let’s get rid of that Mac and the extra snapshot, leave just the image the 32 are sharing and look at how much RAM the entire server is using once a second. I did 3 runs, rented a fresh server and did another 3 because I wanted to know if I’d get the same numbers back.

| Peak host use | Boot A | Boot B |
| --- | ---: | ---: |
| Wave 1 | 117.34 GB | 117.50 GB |
| Wave 2 | 117.91 GB | 117.47 GB |
| Wave 3 | 117.69 GB | 117.05 GB |

All 192 finished. Would I rent a 128 GB server based on this? I’d try it. I haven’t done it yet. For one I’m sampling once a second so I can miss a spike. Also if I go by `memory.current` for just the cgroup I’m up against the 128 GB limit in the later runs, which is more than the 117.91 GB I got for the whole machine. Depends how you account for the memory.

I had 3 things I wanted out of a disposable Mac. Can I have it in under a second, can I leave it alone for a minute and still be under 256 MiB of additional private dirty memory and when I’m done with it can I get rid of it in 250 ms? These are another 96 idle Macs per boot. I threw in the times for getting rid of the ones I actually used as well.

| Median / maximum | Boot A | Boot B |
| --- | ---: | ---: |
| Ready, ms | 315.4 / 360.5 | 306.6 / 387.3 |
| Private dirty, MiB | 154.9 / 160.9 | 155.8 / 161.9 |
| Idle discard, ms | 180.1 / 197.2 | 182.1 / **268.7** |
| After UI work, ms | 308.7 / 533.1 | 306.4 / 431.7 |

The 306.6 ms on the second boot is pretty insane to me. I’d been happy with the 6 seconds and I still had to boot an iPhone after that. Granted I’m cheating a little here, I booted both of them before I started the timer.

Now what if you’re reading this and you want to reproduce the 155.8 MiB? I figured the easiest way to do that would be to start one Mac. I got 2,031 MiB. Same process, same `/proc/<pid>/smaps`, I have 179.2 MiB anonymous. Where the hell is the other 1.8 GiB coming from?

Well, who am I sharing the image with if I only have one Mac running? Linux can count a dirty page from the image as private if I’m the only one mapping it. I need to run more than one of the damn things to find out how much one adds.

As for the 250 ms, I missed it once out of 192. I went and looked at the 268.7 thinking maybe I’m trying to kill a bunch of them at the same time. It’s the last one in its batch of 10 and 265 ms of that is just waiting for it to exit. I still haven’t figured that one out. I should probably be more worried about the last row though considering I do plan on using the phone before throwing it away.

## Can I have my Mac runners now?

Remember how I was complaining at the beginning about only having 5 Macs on GitHub? I got to 48 doing clean debug builds of `swift-argument-parser` on the same server. No iPhones involved here. I did try using the 4 KiB pages from the simulator experiment for Swift as well. I was willing to give up 15% on the second build in a child and I ended up giving up about 22% compared to the parent using transparent huge pages. I’ll stick with the huge pages for this one.

| How many copies am I compiling? | Time spent building | If I kept doing this for an hour |
| --- | ---: | ---: |
| 32 | 40.02 s | 2,879 builds |
| 48 | 45.39 s | 3,807 builds |
| 48 on a fresh server | 44.32 s | 3,899 builds |

I would love to tell you I did 3,899 Swift builds in an hour. I divided 3,600 by 44.32 and multiplied by 48. I didn’t even include the time it takes me to get the server, restore the 48 Macs and get rid of them afterwards.

Here’s what I got back from the last run.

```json
{
  "loaded": 48,
  "builds_rc0": 48,
  "oom_kill": 0,
  "guest_panics": 0,
  "parent_first_build_T_median_s": 31.61,
  "child_real_s_median": 41.1,
  "build_phase_wall_s": 44.32,
  "cg_current_max": 111636320256,
  "host_used_max_bytes": 185221406720
}
```

Two things here. If you’re me and you just pushed a commit and all you want is for that one build to finish, congratulations, you managed to make it about 30% slower. 31.61 seconds for the first build on the parent vs 41.1 median on the 48 children. I’d still take that over sitting in the queue waiting for a Mac.

And look at the last 2 lines. The cgroup peaked at 112 GB and the server at 185 GB. Where did all that extra RAM go? Well, before I even started the 48 I was already using 84 GB on the server. About 77 GB of that was shared memory, including 3 snapshots I’d left in `/dev/shm` outside the cgroup. So please don’t go rent a 185 GB machine based on this number. The increase from where I started to the peak was about 101 GB.

## How do you film 32 headless simulators?

I wanted to film the 32. The problem with having spent all this time figuring out how to get rid of the desktop is, well, what are you going to film?

I saved the screenshots from `simctl` and the timestamps for each frame and each WebDriverAgent tap. So in the video at the top you’re looking at each simulator’s actual Home and Maps screens. In between the two it’s just holding the last frame I got. I don’t have 128 live video streams coming out of the server.

We filmed 32 twice, once with the terminal in the shot. 3.831 seconds on the first take and 3.824 on the second, from launching the first batch until the last Mac answered a shell command. The simulator was already booted when I took the snapshot.

There’s one more thing I have to do. If I make 32 copies of the same running Mac I also get 32 copies of the state of its random number generator. So I write fresh random bytes to `/dev/random` on each Mac. If I leave the timer running until that finishes I get 3.915 and 3.871 seconds. That’s where I stop the clock for 64, 128 and 256. Opening the app and tapping Maps is a separate test.

I was going to try 48 next. Then I figured I could always come back to 48 if 64 didn’t boot. All 64 restored in 10.27 seconds and I got 64 screenshots of Maps back. So I doubled it again.

## I threw away 56 screenshots

I gave each VM 28 GiB. 128 × 28 GiB is 3.5 TiB on a machine that has 742 GiB. I was a lot more interested in that `Private_Dirty` number now.

First try, all 128 restored in 19.992 seconds. Okay, they’re all up at once. Can I use all 128 at once?

I’d given each one 15 seconds from tapping Maps to getting a screenshot back. 72 made it. The slowest took 28.24 seconds. I would’ve loved to see what was on that screenshot. For whatever reason I put the line that saves it for the video *after* the check for whether I got it in time. So I sat there for 28 seconds waiting for a screenshot, got it and threw it away.

I moved that line up. For the second take I also split the app work into 4 groups of 32. After each guest’s minute of idle time I added a delay depending on which group it was in. Zero, 42, 84 or 126 seconds. The first Home screenshots from each group came in roughly 48, 48 and 42 seconds apart.

On that second take all 128 restored in 19.983 seconds. I’m still doing at most 20 at a time and waiting 3 seconds after the last resume in each batch. Do the math on that one. 7 batches, 6 gaps, 18 seconds of the 19.983 are me waiting on purpose.

Same 15 second deadline. All 128 made it, the slowest took 9.35 seconds. That’s the run in the video. The clock in it starts with the first Home screenshot, after the restore and the minute I spent watching the RAM. Here’s what I got for `Private_Dirty` on that run.

| Guest | After a minute idle | After using TrailBlaze |
| --- | ---: | ---: |
| 1 | 168.5 MiB | 1,928.6 MiB |
| 2 | 169.6 MiB | 1,916.7 MiB |
| 3 | 169.2 MiB | 1,922.5 MiB |
| All 128 | 21.06 GiB | 240.59 GiB |

That’s just the guest RAM mapping in `/proc/<pid>/smaps`. I took the second reading as each guest finished. If you want to know how much RAM the server was using at any particular point in time you can’t get that by adding up this column.

## We have 133 tasks, why am I doing 256?

Honestly at this point I just wanted to see how far I could take it.

[All 256 restored in 39.717 seconds](/writing/ios-simulators/wall-256-maps-4k.mp4). I’d cut the app work down to 24 at a time. I got 228 screenshots of Maps and 28 kernel panics.

<video controls playsinline preload="none" width="1280" height="720" style="display:block;width:100%;height:auto;margin:1.5rem 0;border-radius:8px" aria-label="256 guests with four vCPUs each, 228 Maps screens verified" poster="/writing/ios-simulators/wall-256-maps-4k.png" src="/writing/ios-simulators/wall-256-maps-4k.mp4"></video>

Remember the ticket spinlock from the 31 out of 32 run? All 28. I went through the lock addresses and 23 of them were the same.

I have 1,024 vCPUs on 96 physical cores. My guess is the vCPU holding the lock got scheduled out long enough for another one to use up the entire 125 ms waiting for it. I didn’t have the scheduling trace for these 28 to check that.

For the next run I cut each guest from 4 vCPUs to 2. One for Linux and one for XNU. Now there’s no second XNU CPU to sit there spinning while the first one holds the lock.

[Here’s the second 2-vCPU run with the 8 second wait](/writing/ios-simulators/wall-256-2vcpu-4k.mp4).

<video controls playsinline preload="none" width="1280" height="720" style="display:block;width:100%;height:auto;margin:1.5rem 0;border-radius:8px" aria-label="256 guests with two vCPUs each, 78 Maps screens verified" poster="/writing/ios-simulators/wall-256-2vcpu-4k.png" src="/writing/ios-simulators/wall-256-2vcpu-4k.mp4"></video>

| vCPUs per guest | Wait before asking for a screenshot | Guest panics | Maps selected |
| ---: | ---: | ---: | ---: |
| 4 | 4 s | 28 | 228 |
| 2 | 4 s | 0 | 72 |
| 2 | 8 s | 0 | 78 |

The funny part is if I’d stopped at the return code from tapping Maps I would’ve been telling you 256/256 worked. Both times.

TrailBlaze highlights the selected tab in orange. On the first run with 2 vCPUs, Home was still orange on 181 of the screenshots and 3 were somewhere in between. I figured okay, maybe 4 seconds is too soon to ask for the screenshot. I tried 8 seconds on a fresh run and got 78. That’s 6 more in total, but only 21 of the same numbered slots showed Maps both times. I can’t tell how much the extra 4 seconds helped from that.

Of the 178 still showing Home, how many were actually on Maps by then? No idea. I have the screenshot from `simctl` and a successful tap response from WebDriverAgent. I want to ask the app itself which tab it has selected at the time I take the screenshot.

## Back to the hackathon

Say the model taps Maps, I give it a screenshot of Home and it taps Maps again. How am I supposed to grade that?

This is the part I want to figure out before I run all 133 tasks. I still want to get the phone ready for each task once and give a copy to each of the 6 models. For CI I need to wire the fork backend into `xnu-runnerd` and `xnu-ci`.

I haven’t done those 798 runs on this server yet, so I don’t know how much time I’d save or whether it works out cheaper.

I could’ve run the benchmark on GitHub quite a few times in the time it took me to do all this. The engineering part is fun too.

[My fork and setup instructions](https://github.com/gshost1/xnulinux) · [Upstream xnulinux](https://github.com/AFK-surf/xnulinux)
