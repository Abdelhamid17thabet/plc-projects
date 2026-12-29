# Elevator Transfer Line

**Year:** 2026 | **Tools:** Edge Detection, Latches

**Platform:** Siemens S7-1200, TIA Portal V16, Factory I/O simulation. Program by me; the scene came from the course.

Lifts items from a lower conveyor to an upper conveyor, then returns for the next item.

## How it works
- **Sensors:** inductive sensors at the lower and upper levels, and left and right limit sensors for item position.
- **Sequence:** load at the lower level, raise, unload to the upper conveyor, then lower for the next item.
- **Logic:** rising edges on the limit sensors start the up and down movements, which are held in separate latches; the inductive sensors confirm the level before items are transferred.

## Block diagram
![Block diagram](diagrams/LEC_7_TASK_2.png)

## Source files
Zipped TIA Portal V16 projects. Extract before opening.
- [elevator-transfer](source/elevator-transfer.zip)
