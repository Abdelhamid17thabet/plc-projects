# Motor Drive (VFD) Control Tasks

**Year:** 2026 | **Tools:** Yaskawa J1000, Delta VFD-M, LS M100

Parameter setup and control wiring for conveyor, fan and pump motors, tested in simulation and on physical drives.

## How it works
- **PLC-controlled drive (LS M100):** PLC outputs select direction and speed to step a motor through 10, 30 and 50 Hz forward, then back down in reverse, changing every 5 s.
- **Six-speed motor (Yaskawa J1000):** three digital inputs select speeds from 5 to 50 Hz, with a 6 s acceleration ramp, a 10 s deceleration ramp, a 3 s fast stop and reverse disabled.
- **Conveyor protection:** an NPN inductive sensor triggers a 3 s fast stop when it detects metal in wood before the saw (Yaskawa); a forward/reverse conveyor trips on a normally closed emergency stop (Delta).
- **Analog speed control:** set gain and bias to scale a 0-10 V sensor signal, so that a fan starts above 20 degrees C and speeds up with temperature, and a pump slows down as its tank fills.

## Source files
There are no project files for these tasks. They were set as exercises in the drives part of my automation course.
