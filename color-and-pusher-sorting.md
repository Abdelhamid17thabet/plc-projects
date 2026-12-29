# Color Sorting and Pusher Sorting Lines (2)

**Year:** 2026 | **Tools:** Vision and Diffuse Sensors

**Platform:** Siemens S7-1200, TIA Portal V16, Factory I/O simulation. Program by me; the scene came from the course.

Move selected parts from the main belt to side conveyors: one line sorts by color, the other pushes off detected parts.

## How it works
- **Logic:** two vision sensors trigger separate pushers for green and blue parts; on the second line, a diffuse sensor latches each part before pushing. Front limit sensors return the pushers.

## Block diagram
![Block diagram](diagrams/LEC_5_TASK_2.png)

![Block diagram](diagrams/LEC_5_TASK_1.png)

## Source files
Zipped TIA Portal V16 projects. Extract before opening.
- [color-sorting](source/color-sorting.zip)
- [pusher-sorting](source/pusher-sorting.zip)
