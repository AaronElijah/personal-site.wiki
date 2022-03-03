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

v = a + b<bold>i</bold> + c<bold>j</bold> + d<bold>k</bold>

Two reasons:
 
1. Avoid Gimbal Lock

Quaternions have real number coefficients of a, b, c, d. Each of these coefficients, other than a, is applied to 3-dimensional imaginary axes called i, j, k. Rather than a coordinate system that describes the rotation of one set of axes from a fixed axis frame (Euler angles), quaternions describe the orientation around the 3-dimensional axes. This works out meaning that the path between two orientations can be easily calculated without the risk of Gimbal lock causing the rotation to have a longer path than is needed.

One might wonder why rotation matrices aren't used. Rotation matrices also represent rotation as an orientation around 3-dimensional axes. However, it is computationally more efficient to do rotation transformations on quaternions and hence that is why they are used in computer graphics and by extension, ThreeJS.

## Visualising Quaternions

Quaternions are 4-d coordinates so visualizing them is very hard. However, it is possible to get close.

I suggest watching [3Blue1Brown's video](https://www.youtube.com/watch?v=d4EgbgTm0Bg) as background on this.

Imagine how we'd explain 2-dimensional rotational to a 1-d creature. The 1-d creature only can perceive a number line going. A 2-d rotation in the Argand plan involves going from 1, i, -1, -i then back to 1 (if you're multiplying your vector by i (90 degrees anticlockwise) each turn. If you map 1 as the centre of the 1-d number line and -1 at infinity and i, -i an equal but opposite distance from the center (1), then you can project rotation going from 1, i, -1, i as a point going on a line starting in the centre, approaching infinity from one side then looping back and approaching the center from the other direction.

This is called a stereographic projection.

Now imagine the same for a 3-d coordinate system and explaining that to a 2-d flatlander. 

Here is an image of the stereographic projection of Earth from Antarctica's perspective.

![image](https://user-images.githubusercontent.com/30408192/156662908-2e575afa-981d-45e0-a0d8-c4882e4443dc.png)

Before we took a certain 'pole' of a rotation (for 2-d that was 1 and -1) and placed those poles at the centre or infinity of the 1-d projection. Now we've done the same but for a 3-d sphere onto a 3-d map by setting the Arctic at infinity and Antarctic in the centre. Play around with [This interactive stereographic projection](https://eater.net/quaternions/video/stereo3d).

I want you to bear this in mind when you watch the video for quaternions. I think the video does a far better job of explaining the scenario for quaternions than I will so I recommend you watch it. Also, check out [this interactive tool](https://eater.net/quaternions/video/stereo4d) for visualisation of the stereographic projection of a unit hypersphere (the points represent quaternions)




