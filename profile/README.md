<p align="center">
  <a href="https://openkangal.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/openkangal/openkangal/main/assets/logo/openkangal-lockup-dark.png">
      <img src="https://raw.githubusercontent.com/openkangal/openkangal/main/assets/logo/openkangal-lockup.png" alt="OpenKangal: a kangal puppy above the name" width="260">
    </picture>
  </a>
</p>

<h3 align="center">Don’t draw it. Design it.</h3>

<p align="center">
  Free, open-source CAD and engineering analysis in one program.<br>
  Draw a part, find out whether it holds, make it better, all on one model and on your own computer.
</p>

<p align="center">
  <a href="https://github.com/openkangal/openkangal/releases/latest"><b>Download</b></a> ·
  <a href="https://github.com/openkangal/openkangal/blob/main/docs/guide/start.md"><b>Your first part in ten minutes</b></a> ·
  <a href="https://github.com/openkangal/openkangal/blob/main/docs/guide/README.md">Guide</a> ·
  <a href="https://github.com/openkangal/openkangal/discussions">Discussions</a> ·
  <a href="https://openkangal.com">Website</a>
</p>

<p align="center">
  <a href="https://github.com/openkangal/openkangal">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/openkangal/openkangal/main/assets/showcase/gearbox.png">
    <img src="https://raw.githubusercontent.com/openkangal/openkangal/main/assets/showcase/gearbox.webp" alt="An 8-speed gearbox is designed in OpenKangal, step by step" width="760">
  </picture></a>
  <br>
  <sub>An 8-speed gearbox, built step by step in OpenKangal. Sped up.</sub>
</p>

| Design | Compute | Improve |
|:---:|:---:|:---:|
| <img src="https://raw.githubusercontent.com/openkangal/.github/main/profile/design.png" alt="A small jet engine cut open, a design study" width="205"> | <img src="https://raw.githubusercontent.com/openkangal/.github/main/profile/compute.png" alt="A bearing bracket in vibration" width="205"> | <img src="https://raw.githubusercontent.com/openkangal/.github/main/profile/improve.png" alt="A design graph that changes a thickness" width="205"> |
| Parts, surfaces, sheet metal, assemblies and drawings | Strength, vibration, heat, flow, sound and more | A graph changes the design and computes again |

## Where things are

| Repository | What it holds |
|---|---|
| **[openkangal](https://github.com/openkangal/openkangal)** | The program: window, solvers, documents, and the same commands for scripts and AI agents. Written in Rust |
| **[openkangal-plugins](https://github.com/openkangal/openkangal-plugins)** | Tools for one trade: wing sections, spur gears, laser-cut boxes, cutting lists and more |

**Do you use an AI assistant?** Tell it what you need, and it draws, checks and computes it in OpenKangal:
[how to connect it, and three requests to copy](https://github.com/openkangal/openkangal/blob/main/docs/guide/assistant.md).

## What you can check yourself

- **53 problems with known answers** are solved by the program and [listed with their errors](https://github.com/openkangal/openkangal/blob/main/docs/verification.md).
- **What goes wrong is written down,** wrong numbers first, with a way round each: [known faults](https://github.com/openkangal/openkangal/blob/main/docs/KNOWN-FAULTS.md).
- **Our own core:** the geometry kernel, the constraint solver and the solvers for analysis are open to read, in Rust, under the AGPL.
- **11 plugins** show how the program is extended, each with its own checks.

## What comes next

Repairs of what people report come first. Then fewer refused shapes, more speed on large products, and more problems with
known answers. [The roadmap](https://github.com/openkangal/openkangal/blob/main/docs/ROADMAP.md)

## Who makes it, and how to help

OpenKangal is made by [Abdullah Çelebi](https://github.com/abcmakine). It is free and stays open source for everybody.

- **Try it and tell us.** A [report](https://github.com/openkangal/openkangal/issues/new/choose) of what went wrong helps most.
  Questions and ideas are welcome in the [discussions](https://github.com/openkangal/openkangal/discussions).
- **Take part:** [how to contribute](https://github.com/openkangal/openkangal/blob/main/CONTRIBUTING.md).
- **Support it.** Sponsoring is being set up. It will pay for test computers with Linux and macOS, the signing of the programs, the
  website, and time to work on OpenKangal.

> 0.1.1 is the first release, an early version. Read [how to judge a result](https://github.com/openkangal/openkangal/blob/main/docs/guide/trust.md) before you rely on one.

<sub>The name comes from the kangal, the shepherd dog of Anatolia: strong, calm and reliable.</sub>
