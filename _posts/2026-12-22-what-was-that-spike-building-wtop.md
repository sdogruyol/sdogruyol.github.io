---
title: "What Was That Spike? Building wtop, a Windows Monitor That Remembers"
subtitle: "By the time you open a system monitor, the thing you wanted to see is over. wtop keeps the last hour, processes included, in about 12 MB."
date: 2026-12-22 20:00:00 +0300
categories: programming iyi windows terminal
description: "wtop is a resource monitor for the Windows terminal that can go back in time. How an hour of process history fits in about 12 MB, and the bugs I met on the way."
header:
  teaser: wtop-busiest.png
---

The fans spin up. You open Task Manager. Whatever it was is already over, and every program in the list looks innocent.

System monitors are good at telling you what is happening now. By the time I open one, I usually want to know what happened thirty seconds ago, or twenty minutes ago, and which program did it.

So I built [wtop](https://github.com/sdogruyol/wtop), a resource monitor for the Windows terminal in the spirit of btop, with a memory. Press `b` and it goes back to the busiest moment of the last hour, with the process table as it was then. Click any other peak in the graph and it goes there instead.

![wtop 23 minutes in the past, at 98% CPU, with eight rustc.exe at the top of the table](/images/wtop-busiest.png)

It is a single 870 KB exe that needs no administrator rights, no driver and no configuration. It is written in [iyi](/why-i-built-iyi), my programming language, on top of Caner Mastan's terminal library [itui](https://github.com/canermastan/itui). The machine in the pictures is made up, so that they show nobody's processes.

This post is about what it took to keep an hour of history without becoming the heaviest thing in the list. You will find something in it for your own programs even if you never run wtop.

## The questions it answers

Going back in time is one of six questions wtop is built around:

- **What was that spike?** Press `b`, or click the peak. `[` and `]` step through the moments around it.
- **Who is using port 3000?** Press `f` and type `:3000`.
- **Which program has this file open?** Press `f` and paste the path.
- **What is leaking?** `d` sorts by how much memory grew over the last hour.
- **What just flashed by?** `a` lists what started and ended, how long it ran and what started it.
- **Which `svchost.exe` is this?** Each one is shown with the services it runs.

The file one deserves a closer look. When Windows says "the file is open in another program", it often leaves out which program, although it knows. `NtQueryInformationFile` can be asked for `FileProcessIdsUsingFileInformation`, and it answers with the process ids. All it needs is a handle that may read the file's attributes, and you can get one even while another program has the file locked. It takes about 50 ms.

![The table filtered by the path of orders.db, with the three processes that use it](/images/wtop-file.png)

## An hour of history without an hour of memory

The first version did the obvious thing. Every sample was a full copy of the process table, and it kept 300 of them, which is five minutes at one sample a second. On my machine, with around 450 processes, that history alone took 39 MB.

That is too much for a tool whose job is to point at programs that use too much. So I looked at what was in those copies, and it was mostly repetition: from one second to the next, most processes do nothing at all.

Now each process has a log of its own, and an entry is added only when something about it changed. With made-up numbers, it looks like this, where a dot means that nothing was stored:

```text
sample          1     2     3     4     5     6
explorer.exe    0%    .     .     .     .     .
node.exe        3%    .     .     9%    4%    .
rustc.exe                         61%   88%   .
```

To show the table as it was at sample 5, start in that column and go left in each row until you meet an entry: 0%, 4% and 88%. On a real machine there are hundreds of rows like the first one, and they cost next to nothing.

That made five minutes cheap, but an hour still adds up. Here it helped to ask what an old sample is for. You go back forty minutes to see a peak, and the quiet seconds around it can go. So the last 300 samples are all kept, and of everything older only the busiest sample of every ten seconds. Busy means the processor and the busiest GPU together, so a peak in one counts even when the other is idle. In that older part, changes too small to matter are left out as well, such as less than 1 MB of memory.

## Where the rest of the memory was

History was only part of it. This is 0.4.0 against 0.5.0, both with the same five minutes of history:

| | 0.4.0 | 0.5.0 |
|---|---|---|
| Memory at start | 32.7 MB | 5.4 MB |
| Memory with the history full | 71.8 MB | 6.8 MB |
| Threads | 20–22 | 4–5 |
| CPU, share of one core | 1.2% | 0.7–0.8% |

The rest came from asking what each of the other big items was there for.

**NVIDIA's library: 20 MB for one number.** I loaded `nvml.dll` to show the GPU's power in watts, and it gives none of that memory back when you unload it. But Windows already reports the card's power as a percentage of its limit, so the limit was all I needed, and I needed it once. Now wtop starts a second copy of itself, which loads the library, prints the limit and exits. The 20 MB go with it.

**`pdh.dll`: 4 MB and half a second.** The usual way to read performance counters loads the name of every counter on the system first. The same numbers are available one layer down, through `PerfOpenQueryHandle` and its siblings in `advapi32`, without the names.

**The garbage collector: defaults for a bigger program.** iyi's collector waits for 4 MB of garbage before it runs, and starts a thread for every core. wtop holds less than a megabyte, so most of its heap was garbage, with a crowd of threads waiting to clean it. Now it marks on one thread, and collects once half a megabyte has piled up.

## The terminal was doing half the work

In 0.7.0, wtop used 0.98% of a core. Then I measured the console window that displayed it: 1.02%.

A monitor changes a few digits every second. I was writing the whole row again for each of them, and the console had to parse, colour and lay out every character of it. Since 0.8.0, wtop compares each frame with the last one and writes only the cells that differ. The console went down to 0.30%.

If you write terminal programs, measure the terminal too. This cost never shows up in a profile of your own process, but your users pay for it all the same.

## Two bugs worth telling

**The mouse that never worked.** The README said the mouse worked. The code handled clicks, and the tests fed it clicks and passed. But in every release up to 0.7.0, not a single real click ever arrived.

The cause was one line in the code that sets up the terminal:

```crystal
defer disable_mouse if mouse
```

It reads as "if the mouse is on, turn it off when we are done". But in iyi a `defer` runs at the end of the block it is in, and the body of a trailing `if` is a block of its own. So the mouse was turned on, and then off again before the program drew its first frame. The fix is to move the condition inside:

```crystal
defer (disable_mouse if mouse)
```

I [sent it to itui](https://github.com/canermastan/itui/pull/1), and it was merged the same day. The uncomfortable part is that iyi is my language, and its own standard library [has the same mistake](https://github.com/iyilang/iyi/issues/340) in `File.tempfile`. A line that fools the people who know the language best should at least get a compiler warning.

The tests could not see any of this, because they started one step after the terminal. It took trying the program itself in a real console to find it.

**Memory that grew with the clock.** Once the hour of history was full, memory should have stayed flat. It kept growing instead, by up to 0.9 MB an hour, although the program held on to nothing new.

iyi's collector is conservative: when it finds a word in memory that could be an address, it checks. The check is a lookup in a 16 MB table, and Windows gives that table real memory only page by page, as it is touched. A touched page stays.

wtop keeps a record of every process that started or ended. It began with a flag, and then the number of the sample:

```text
           lower half      upper half
before     ended           sample number     looks like an address, a new one each time
after      sample number   ended             the upper half is always 0 or 1
```

A word with a small number in its upper half looks just like an address. And this number only goes up, so with every 16 samples the lookups could reach a page of the table that had never been touched. That is up to 4 KB every 16 seconds, which is the 0.9 MB an hour. After 18 hours the number would have been too large for an address, and the growth would have stopped by itself, at 16 MB at the most.

The fix was to swap the two fields. A few other records had the same problem, so a test now keeps the numbers that vary in the lower half:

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

The Windows calls live in 11 of its 23 modules, and those are the only ones marked `@[Unsafe]`. Everything else, from the history to the drawing, works on plain snapshots, so the tests can feed it machines I do not own.

## What I would tell myself at the start

- **Store changes, and decide what old data is for.** Those two ideas saved more memory than anything else.
- **Look at what you load for a single number.** A library you need once can live in a process that ends.
- **Measure the programs around yours.** Half of the cost was in the console.
- **Test the released program the way a person uses it.** 98 passing tests did not notice that the mouse was off.

## What it does not do

- **It samples.** A process that starts and ends between two samples is never seen. `-` brings the samples closer, down to 250 ms.
- **CPU temperature needs [Core Temp](https://www.alcpu.com/CoreTemp/) running.** Reading the sensor takes a driver. The one reading Windows offers without a driver said 27.9 °C on my machine, idle or under load, so I left it out.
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

If you have an AMD or Intel GPU, please [open an issue](https://github.com/sdogruyol/wtop/issues) with what `wtop --once 120x40` prints. And the next time your fans spin up, press `b`.
