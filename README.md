# PLC projects

PLC programs I wrote in TIA Portal V16 for the Siemens S7-1200 during my automation course in 2026. The production lines run in Factory I/O, a 3D factory simulator.

You can also see these projects on [my portfolio site](https://abdelhamid17thabet.github.io).

![Block diagram of the turntable sorting line](diagrams/LEC_8_TASK_2.png)

| Project | What it does |
|---|---|
| [Turntable Sorting Line](turntable-sorting.md) | Splits one flow of boxes evenly between two outgoing conveyors by using a rotating turntable. |
| [Two-Station Batching Line](two-station-batching.md) | Builds a batch of two green and two blue parts by stopping the main belt at two loading stations. |
| [Bottle Filling Line](bottle-filling.md) | Fills bottles one at a time from a tank, counts them, and refills the tank automatically after every 10 bottles. |
| [Elevator Transfer Line](elevator-transfer.md) | Lifts items from a lower conveyor to an upper conveyor, then returns for the next item. |
| [Height Sorting Lines (2)](height-sorting.md) | Measure the height of each part on a moving belt and push the selected size off the line. |
| [Color Sorting and Pusher Sorting Lines (2)](color-and-pusher-sorting.md) | Move selected parts from the main belt to side conveyors: one line sorts by color, the other pushes off detected parts. |
| [Motor Sequencing and Timed Control (8 PLC programs)](motor-sequencing.md) | Ladder programs for motor and machine control, with testing on physical Siemens, Allen-Bradley and Schneider PLCs. |
| [Motor Drive (VFD) Control Tasks](motor-drives.md) | Parameter setup and control wiring for conveyor, fan and pump motors, tested in simulation and on physical drives. |

Each page explains how the program works. The production line pages also have a block diagram.

## Open a project

1. Download the zip file from the project page and extract it.
2. Open the `.ap16` file in TIA Portal V16 or newer.

The Factory I/O scenes are not included.

## Credits

I wrote the programs. The Factory I/O scenes and the exercises came from the course, and most of the production line projects start from the "FactoryIO_Template_S7-1200_V16" project.

## License

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

My programs, diagrams and text are under the [MIT License](LICENSE). It does not cover the course template or the exercises.
