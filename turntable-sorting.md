# Turntable Sorting Line

**Year:** 2026 | **Tools:** Counter, Edge Detection, Set/Reset Logic

**Platform:** Siemens S7-1200, TIA Portal V16, Factory I/O simulation. Program by me; the scene came from the course.

Splits one flow of boxes evenly between two outgoing conveyors by using a rotating turntable.

## How it works
- **Sensors:** three turntable limit sensors (front, 0 and 90 degrees) and three diffuse sensors.
- **Sequence:** load box, turn to 90 degrees, unload to conveyor 2 or 3, return to 0 degrees and load the next box.
- **Logic:** an up counter alternates between 1 and 0 to run the turntable rollers forward or in reverse; each unload starts only when the 90-degree limit is reached, and the exit sensors trigger the return.

## Block diagram
![Block diagram](diagrams/LEC_8_TASK_2.png)

## Source files
Zipped TIA Portal V16 projects. Extract before opening.
- [turntable-sorting](source/turntable-sorting.zip)
