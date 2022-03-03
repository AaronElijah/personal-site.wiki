# Welcome! 👋

This was built by me, Aaron Elijah, as a demo of threejs and nuxtjs.

# Summary ☀️
The project uses [nuxtjs](https://nuxtjs.org/) 2.x as the web framework with [threejs](https://threejs.org/), a JavaScript library that enables cross-browser 3D modelling using WebGL as the renderer. 

# Key concepts in ThreeJS 🪐
## Quaternions
TLDR: quaternions are a type of coordinate system in 4-dimensional space consisting of 3 imaginary axes (i,j,k), all of which are orthogonal to each other and a 4th real axis which is orthogonal to all the other imaginary axis. Naturally, we as 3d beings cannot perceive 4d objects so we use stereographic projections of a 4d unit (magnitude of 1) hypersphere to 3d axes to visualise them. The reason they are used to describe rotations of objects in scenes in threejs is that it is computationally easier to calculate than rotation matrices and they avoid [Gimbal Lock](https://en.wikipedia.org/wiki/Gimbal_lock).

## Gimbal Lock

Watch this explainer YouTube [video](https://www.youtube.com/watch?v=zc8b2Jo7mno).

The idea is that when you represent rotation as a set of angles from a fixed coordinate system, Euler angles, then it is possible to achieve Gimbal lock. This is where one axis aligns alongside another and so loses a degree of freedom when rotating.

For example, it is typical in rotations using Euler angles that you start rotating each axis independently first. For example, you might want to rotate a camera around the z-axis, y-axis and then x-axis. No problems occur when rotating about the z-axis but if the y-axis is rotated at the point where the x-axis becomes aligned with the z-axis after the z-axis has been rotated, then rotating the x-axis has the same result as rotating the z-axis. This is a loss of a degree of freedom. 

This is typically not an issue as you can just rotate all axes again to get out of it. However, this leads to inefficient rotations. This is one of the reasons why Euler angles are not used in ThreeJS to describe the rotation of a mesh/object in a scene.

![Euler angles](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a1/Eulerangles.svg/1024px-Eulerangles.svg.png)

## How do quaternions help rotation?

h<sub>&theta;</sub>(x) = &theta;<sub>o</sub> x + &theta;<sub>1</sub>x

Two reasons:
 

1. Avoid Gimbal Lock

Quaternions represent essentially the orientation of a 


