# CubeShift

A 3D obstacle runner I built in **Unity 6** with **C#**. The cube accelerates on its own. Your only controls are **A** and **D**, and each correction gets harder as the obstacles come faster.

![CubeShift illustration with a top-down map of the 28 obstacles in Level 01](course.svg)

*The illustration shows the game concept. The strip along the bottom maps the obstacle positions in Level 01, from the red start marker to the finish on the right.*

## How it works

I used Rigidbody forces for forward motion and steering. A follow camera keeps the cube in view, and the score shows how far it has traveled down the track.

The course uses 28 instances of one obstacle prefab. Some sit side by side to narrow the gap. Hitting a block or falling off the track triggers a delayed restart. Crossing the finish activates the level-complete screen.

## About this repository

This is a visual showcase. The Unity project, source code and playable builds are private.

**Asad Ullah Khan** · Game development
