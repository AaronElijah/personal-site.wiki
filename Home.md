# Welcome to the personal-site wiki!

This was built by me, Aaron Elijah, as a demo of threejs and nuxtjs.

# Summary
The project uses [nuxtjs](https://nuxtjs.org/) 2.x as the web framework with [threejs](https://threejs.org/), a JavaScript library that enables cross-browser 3D modelling using WebGL as the renderer. 

# Key concepts in ThreeJS
## Quaternions
TLDR: quaternions are a type of coordinate system in 4-dimensional space consisting of 3 imaginary axes (i,j,k), all of which are orthogonal to each other and a 4th real axis which is orthogonal to all the other imaginary axis. Naturally, we as 3d beings cannot perceive 4d objects so we use stereographic projections of a 4d unit (magnitude of 1) hypersphere to 3d axes to visualise them. The reason they are used to describe rotations of objects in scenes in threejs is that it is computationally easier to calculate than rotation matrices and they avoid Gimbel Lock