## Sphere Position and Radius

The sphere position and radius is specified by the first four floating-point numbers specified in the input file. The goal of this program is render a scene defined in 3D space onto an image, which is a 2D space. Thus, we use these first three numbers to define the x, y, and z-coordinates of this sphere in space, the fourth one being how much volume our sphere will occupy in this space. 

## RGB Values

The following three numbers, the fifth through seventh floating-point numbers, specify the color value of the sphere. The RGB values are on a scale from 0.0 to 1.0, which is a linear mapping of its traditional value of 0 to 255. We will convert these values to a 0 to 255 value when we actually output the image, but for all calculation purposes, we keep it on a 0 to 1 scale. 

## Finish Values

The last four numbers specify how light interacts with the sphere, specifically in how we give the illusion of a 3D object being represented on a 2D screen.  