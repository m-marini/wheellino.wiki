## Halt command

```
ha
```
Halt the robot

## Move proximity sensor command

```
sc <DEG>
```

Moves the proximity sensor to a specified direction
The direction is expressed in degrees to the right side of robot relative the frontal direction.

E.g.

```
sc -90
```
Moves the proximity sensor to left side

```
sc 90
```
Moves the proximity sensor to right side


```
sc 0
```
Moves the proximity to the ahead

## Move robot command

```
mv <DEG> <PPS>
```

Moves the robot to a specific direction with a specific speed

The direction is expressed in degree to the right side relative to the offset direction (the initial direction of robot).
The speed is expressed in pulse per seconds of speed sensors, limited up to the maximum of 20 pps.

A positive speed moves the robot forward in the specified direction.

A negative speed moves the robot backwards from the specified direction.

A zero speed rotates the robot in the specified direction.

E.g.

```
mv 0 10
```
Moves the robot forward to 0 DEG at 10 pps

```
mv 90 0
```
Rotates the robot to 0 DEG.

```
mv -180 -5
```
Moves the robot backward the -180 DEG direction at 5 pps

## Reset the robot

```
rs
```

Reset the robot setting the offset direction to the current robot direction

