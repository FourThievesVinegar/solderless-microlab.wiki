# MicroLab Development

Welcome to the MicroLab development wiki. This is where you can find the latest status details and priorities for the MicroLab and its features.

The MicroLab is a DIY controlled lab reactor (CLR) that you can build with 3d printed and off-the-shelf parts for less than a thousand dollars. 

## Current Status

As of [release v0.6.0 in late 2024](https://fourthievesvinegar.org/2024/11/18/whats-next-for-the-microlab/), the MicroLab's base features are complete. This means it can stir, maintain temperature, and add reagents at appropriate times according to a pre-programmed recipe file. While this does allow some chemistry and functional testing to be performed, there are additional features and testing necessary before it has full parity with commercial CLRs.

A major goal of this wiki is to provide details on planned features so that (1) replicators can easily see what's possible with the current version and (2) hardware and software developers can easily find the next priorities to work on.

## Roadmap

![MicroLab roadmap of major features for the next 2 versions. v0.6.1: Open source reagent pumps, Hardened reactor, Simplified heating module, Auxiliary software basic features complete, Hello World recipes complete. v0.6.2: Finalized Printed Parts, Multilingual user interface, International BOMs, Printable / DIY alternatives for all scarce parts, Atmosphere control. v1.0: Raspberry Pi optional, Recipe repo launched, Auxiliary software suite complete and integrated, Optimized off-the-shelf parts list.](https://fourthievesvinegar.org/wp-content/uploads/2024/11/microlab-roadmap.jpg)

The image above shows the planned features for each MicroLab release up to the "final" version 1.0. There are no timelines as this is a volunteer project - it moves when contributors move it. More details about the features in the roadmap can be found in the requirements pages below.

## Requirements

There are several sets of requirements for the MicroLab:

- [Chemistry requirements](https://github.com/FourThievesVinegar/solderless-microlab/wiki/Chemistry-Requirements) - What a chemist will want from the machine. These are the big-picture requirements that relate to the chemistry it will ultimately support.
- [Software requirements](https://github.com/FourThievesVinegar/solderless-microlab/wiki/Software-Requirements) - Priorities for UX, software reliability, i18n, and other software priorities.
- [Hardware requirements](https://github.com/FourThievesVinegar/solderless-microlab/wiki/Hardware-Requirements) - Priorities for hardware design, printed part design, and BOMs.