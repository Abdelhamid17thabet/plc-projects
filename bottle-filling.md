# Bottle Filling Line

**Year:** 2026 | **Tools:** Two On-Delay Timers, Counter, Memory Bits

**Platform:** Siemens S7-1200, TIA Portal V16, Factory I/O simulation. Program by me; the scene came from the course.

Fills bottles one at a time from a tank, counts them, and refills the tank automatically after every 10 bottles.

## How it works
- **Sensors and actuators:** one diffuse sensor for bottle position, a fill valve, a discharge valve and a conveyor.
- **Sequence:** fill tank (20 s), move bottle, discharge (1 s), count bottle, then repeat.
- **Logic:** memory bits hold each state, and the timers trigger the change to the next one; at 10 bottles the counter resets and the tank refills. Stop works from any state.

## Block diagram
![Block diagram](diagrams/LEC_7_TASK_1.png)

## Source files
Zipped TIA Portal V16 projects. Extract before opening.
- [bottle-filling](source/bottle-filling.zip)
