# Height Sorting Lines (2)

**Year:** 2026 | **Tools:** Memory Bits, Interlocks, Selector Switch

**Platform:** Siemens S7-1200, TIA Portal V16, Factory I/O simulation. Program by me; the scene came from the course.

Measure the height of each part on a moving belt and push the selected size off the line.

## How it works
- **Sensors:** low and high diffuse sensors to classify part height, and front and back limit sensors on the pusher.
- **Logic:** part height is stored in a memory bit and the pusher fires once the part clears the sensor; the belt is held until the pusher is back home. On one line, a selector switch sets the mode: push all, tall only or small only.

## Block diagram
![Block diagram](diagrams/LEC_6_TASK_1.png)

![Block diagram](diagrams/LEC_6_TASK_2.png)

## Source files
Zipped TIA Portal V16 projects. Extract before opening.
- [height-sorting-selectable](source/height-sorting-selectable.zip)
- [height-sorting](source/height-sorting.zip)
