---
title: "What Was That Spike? Building wtop, a Windows Monitor That Remembers"
subtitle: "By the time you open a system monitor, the thing you wanted to see is over. wtop keeps the last hour, processes included, in about 12 MB."
date: 2026-12-22 20:00:00 +0300
categories: programming iyi windows terminal
description: "wtop is a resource monitor for the Windows terminal that can go back in time. How an hour of process history fits in about 12 MB, and the bugs I met on the way."
header:
  teaser: wtop-busiest.png
---

The fans spin up. You open Task Manager. It is already over, and the process list in front of you is a list of innocent programs.

Most system monitors answer "what is happening right now?", and that is rarely the question I have. By the time I have a reason to look, I want to know what happened thirty seconds ago, or twenty minutes ago, and who did it.

So I built [wtop](https://github.com/sdogruyol/wtop): a resource monitor for the Windows terminal, in the spirit of btop, that remembers. Press `b` and it jumps to the busiest moment of the last hour, with the process table as it was then. Or click any peak in the graph.

![wtop 23 minutes in the past, at 98% CPU, with eight rustc.exe at the top of the table](/images/wtop-busiest.png)

It is a single 870 KB exe. No administrator rights, no driver, nothing to configure. It is written in [iyi](/why-i-built-iyi), my programming language, and the terminal layer is [itui](https://github.com/canermastan/itui) by Caner Mastan. (The machine in the pictures is made up, so that they show nobody's processes.)

## The questions it answers

I did not want another wall of gauges. The features that matter each answer a question:

- **What was that spike?** `b`, or click the peak.
- **Who is using port 3000?** Press `f` and type `:3000`.
- **Which program has this file open?** Press `f` and paste the path.
- **What is leaking?** `d` sorts by how much memory grew over the last hour.
- **What just flashed by?** `a` lists what started and ended, how long it ran and what started it.
- **Which `svchost.exe` is this?** Each one is shown with the services it runs.

The file one deserves a closer look, because Windows has known the answer all along. When it says "the file is open in another program", it often leaves out which. But `NtQueryInformationFile` has an information class that returns the ids of the processes using a file, and it only needs a handle that can read the file's attributes. You can get one for a file somebody else has locked. No elevation, no driver, about 50 ms.

![The table filtered by the path of orders.db, with the three processes that use it](/images/wtop-file.png)

## An hour of history without an hour of memory

The first version did the obvious thing. Every sample was a full copy of the process table, and it kept 300 of them, which is five minutes at one sample a second. On my machine, with around 450 processes, that history alone took 39 MB.

A monitor that sits near the top of its own list is embarrassing, so I looked at what was in those copies. Mostly nothing: from one second to the next, most processes do not do anything at all.

So the history is no longer a list of tables. Each process has a log of its own, and gets a new entry only when something about it changed. To show the table as it was at sample 1,200, wtop takes each process's last entry at or before 1,200.

That made five minutes cheap, but an hour still adds up. The trick there is to decide what an old sample is for. Nobody scrolls back forty minutes to compare two quiet seconds; you go back for the peak. So the last 300 samples are all kept, and of everything older, only the busiest sample of every ten seconds survives. In that older part, changes too small to matter, such as less than 1 MB of memory, are dropped too.

## Where the rest of the memory was

History was only part of it. This is 0.4.0 against 0.5.0, both with the same five minutes of history:

| | 0.4.0 | 0.5.0 |
|---|---|---|
| Memory at start | 32.7 MB | 5.4 MB |
| Memory with the history full | 71.8 MB | 6.8 MB |
| Threads | 20–22 | 4–5 |
| CPU, share of one core | 1.2% | 0.7–0.8% |

Very little of that came from making code smarter. Most of it came from asking what each dependency was really there for.

**NVIDIA's library: 20 MB for one number.** I loaded `nvml.dll` to show the GPU's power in watts, and it gives none of that memory back when you unload it. But Windows already reports the card's power, as a percentage of its limit. The only thing missing was the limit, and that does not change every second. So at the start wtop runs a second copy of itself, which loads the library, prints the limit and exits. The 20 MB leave with it.

**`pdh.dll`: 4 MB and half a second.** The usual way to read performance counters loads the name of every counter on the system first. The same numbers are available one layer down, through `PerfOpenQueryHandle` and its siblings in `advapi32`, without the names.

**The garbage collector: a sensible default for a different program.** iyi's collector waits for 4 MB of garbage before it runs, and starts a marking thread for every core. That is reasonable for a server. wtop holds less than a megabyte, so it was carrying several times its own weight in garbage and keeping a crowd of threads around to clean it. Now it marks on one thread, and collects once half a megabyte has piled up.

## The terminal was doing half the work

Around 0.7.0 I measured something I had been ignoring: the console window. wtop used 0.98% of a core. The console that displayed it used 1.02%.

I was rewriting a whole row whenever one digit in it changed, and every one of those bytes had to be parsed, styled and laid out by somebody. That it was not my process did not make it free. 0.8.0 compares each frame with the last one and writes only the cells that differ. The console went from 1.02% to 0.30%.

If you write terminal programs, measure the terminal too. Your own profiler will never show you this cost.

## Two bugs worth telling

**The mouse that never worked.** The README said the mouse worked. The code handled clicks, the tests fed it clicks, and the tests passed. In every release up to 0.7.0, not a single real click ever arrived.

The cause was one innocent line in the code that sets up the terminal:

```crystal
defer disable_mouse if mouse
```

It reads as "if the mouse is on, turn it off when we are done". But in iyi a `defer` runs at the end of the block it is in, and the body of a trailing `if` is a block of its own. So the mouse was turned on, and then off again before the program drew its first frame. The fix is to move the condition inside:

```crystal
defer (disable_mouse if mouse)
```

I [sent it to itui](https://github.com/canermastan/itui/pull/1), and it was merged the same day. The uncomfortable part is that iyi is my language, and its own standard library [has the same mistake](https://github.com/iyilang/iyi/issues/340) in `File.tempfile`. When a line reads one way and does another, and it catches the people who know the language best, that is not a user error. It is a candidate for a compiler warning.

**The leak that was not a leak.** After the hour of history filled up, memory should have gone flat. Instead it kept growing, by up to 0.9 MB an hour. Nothing was being retained.

iyi's collector is conservative: it looks at a word of memory and asks whether it could be an address. One of the things it accepts is a word whose upper half is a small number, and it then looks that word up in a 16 MB table. Windows only backs the pages of that table that have been touched, but once touched, they stay.

Now picture a record with a 32-bit sample number sitting in the upper half of a word. The number is small, so the word looks like an address. And it only ever goes up, so every 16 samples it led the collector to a page of the table it had never touched before. That is 4 KB every 16 seconds, or 0.9 MB an hour.

The fix was to change the order of the fields, so that the numbers that vary sit in the lower half of a word. A test keeps them there:

```crystal
test "no number that varies is where the collector takes it for an address" do
  assert_eq 0, offsetof(Event, @at) % 8
  assert_eq 0, offsetof(RawProcess, @handles) % 8
  assert_eq 0, offsetof(Socket, @port) % 8
  assert_eq 0, offsetof(GpuInfo, @watts) % 8
  assert_eq 0, offsetof(GpuInfo, @fan) % 8
end
```

In an accelerated run with made-up processes, three simulated hours went from 9.8 MB to 7.3 MB. The better fix belongs in the collector, where every iyi program would get it.

## What it takes now

On my desktop (an i5-14400F with an RTX 5060), sampling once a second:

- **7.0 MB** of memory after five minutes, and **11.9 MB** after a full hour of history. That was 0.8.0, before the fix above.
- About **0.9% of one core**, which is under 0.1% of the whole processor.
- **6,180 lines** of iyi and 126 tests.

The Windows calls live in 11 of its 23 modules, and those are the only ones marked `@[Unsafe]`. Everything else, from the history to the drawing, is ordinary code that takes a snapshot and returns a result. That is also why the tests can run against machines I do not own.

## What it does not do

- **It samples.** A process that starts and ends between two samples is never seen. `-` brings the samples closer, down to 250 ms.
- **CPU temperature needs [Core Temp](https://www.alcpu.com/CoreTemp/) running.** Reading the sensor takes a driver. The one reading Windows offers without one said 27.9 °C on my machine, idle or under load, so I left it out.
- **Traffic per process needs Windows 11 24H2.** Before that, Windows does not count it. Some system processes show a `?`, because Windows tells only administrators about them.
- **AMD and Intel GPUs are covered by tests, not by hardware.** The same goes for batteries and for machines with more than 64 logical processors. I have an Intel processor and an NVIDIA card, and that is all it has really run on.

## Try it

On 64-bit Windows 10 or 11, in PowerShell:

```powershell
irm https://raw.githubusercontent.com/sdogruyol/wtop/master/install.ps1 | iex
```

Then run `wtop`, and press `?` for the keys. If you would rather not pipe a script into your shell, take `wtop.exe` from the [releases](https://github.com/sdogruyol/wtop/releases/latest).

- Source (MIT): [github.com/sdogruyol/wtop](https://github.com/sdogruyol/wtop)
- The language underneath it: [iyi.dev](https://iyi.dev)
- The terminal library: [github.com/canermastan/itui](https://github.com/canermastan/itui)

If you have an AMD or Intel GPU, please [open an issue](https://github.com/sdogruyol/wtop/issues) with what `wtop --once 120x40` prints. And the next time your fans spin up for no reason, press `b`.
