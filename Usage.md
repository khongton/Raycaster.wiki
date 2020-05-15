# Usage

This raycaster was written and compiled using a Unix server. As such, the usage instructions will be for Unix based compilation. The compiler used was gcc. The flags (in no particular order) were: -std=c99 -Wall -Werror -pedantic. C99 was used because I was mostly comfortable writing in it. The reason I didn't like C89/ANSI C is because it didn't allow for variable declarations to be within loop declarations.

Once you've cloned the source files and compiled using gcc, please supply a text file as input, with each line of text specifying 11 double-floating point numbers, like so:

`1.0 1.0 0.0 2.0 1.0 0.0 1.0 0.2 0.4 0.5 0.05`

`8.0 -10.0 110.0 100.0 0.2 0.2 0.6 0.4 0.8 0.0 0.05`

Each of the numbers corresponds some aspect of the sphere. If we split up the line into segments, we can see what each set of numbers corresponds. Using the first line as an example, we have the numbers split into their corresponding categories:

`1.0 1.0 0.0` - (x,y,z) position of the sphere.

`2.0` - radius of the sphere.

`1.0 0.0 1.0` - RGB value of the sphere, from a scale of 0.0 - 1.0

`0.2 0.4 0.5 0.05` - The finish value of the sphere. In order, they are ambient, diffuse, specular, and roughness.

More information in these categories can be found in the "Sphere Attributes" page.

Once you've compiled the program, execute it using ./a.out. It currently does not print to a file, so you'll have to redirect the output to another file. 