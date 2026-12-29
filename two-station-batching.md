# Two-Station Batching Line

**Year:** 2026 | **Tools:** Two Counters, Comparisons, Interlocks

**Platform:** Siemens S7-1200, TIA Portal V16, Factory I/O simulation. Program by me; the scene came from the course.

Builds a batch of two green and two blue parts by stopping the main belt at two loading stations.

## How it works
- **Sensors:** six diffuse sensors for batch position and part counting, and a pusher front limit sensor.
- **Sequence:** stop the main belt at station 1, add two green parts, move to station 2, add two blue parts, then release.
- **Logic:** one counter per station restarts the main belt at a count of 2; the pusher fires only if a part is waiting, the batch is at station 2 and the count is below 2.

## Block diagram
![Block diagram](diagrams/LEC_8_TASK_1.png)

## Source files
Zipped TIA Portal V16 projects. Extract before opening.
- [two-station-batching](source/two-station-batching.zip)
