# Features
## `DefaultSimulation`
In the `example.py` module there exists a `DefaultSimulation` class which is able to run a simulation with minimal features/text/buttons.
It is simply capable of adding a compatible vehicle with a driver to move around the track. 
Once the car crashes within the default simulation, the car will reset and the iteration count increased by 1.

## `Car`
In the `example.py` module there exists a `Car` class which contains a barebones implementation of a functional car.

## Car features:
- **_Acceleration_**
  - Acceleration multiplier can be set when initializing the car, this will change how fast the car speeds up
- **_Braking_**
  - The braking system slows the car down using the acceleration multiplier.
- **_Turning_**
  - The turning angular speed increases as the car velocity increases, as this is similar (kind of) to how cars would work if a car had perfect traction.

## `GameControlDriver`
In the `example.py` module there exists a `GameControlDriver` class which allows the user to control the vehicle using the arrow keys on the keyboard.

## `example.py` Overview
This module contains all default implementations of abstract classes. If this file is ran, it contains a main method which will run a default simulation with a `DefaultSimulation`, `GameControlDriver` and a `Car`.