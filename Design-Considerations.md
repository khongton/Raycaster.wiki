According to the project specification, the program input is given in the form of 11 double-floating point numbers per line in a text file. Each of those numbers corresponds to a particular aspect of the sphere. Using these 11 numbers, we can do whatever we want to produce images of light rays being cast into the scene.

### Original Specification Design

The original prototypes for three functions are as follows:

    int find_intersection_points(struct sphere spheres[], int num_spheres,
	    struct ray r, struct sphere hit_spheres[], 
	    struct point intersection_points[]

    struct color cast_ray(struct ray r, struct sphere spheres[], int num_spheres,
       struct color ambient, struct light light, struct point eye);

    void cast_all_rays(double min_x, double max_x, double min_y, double max_y,
        int width, int height, struct point eye, struct sphere spheres[],
        int num_spheres, struct color ambient, struct light light);

These functions primarily do the main work associated what color is output to the screen by checking for ray-sphere collisions and printing the appropriate color. As is, the code is rather difficult to read. The repeated of use `struct` everywhere is fairly tough on the eyes and doesn't allow the code to be easily read by humans. 


### My Design

After taking several more programming classes, I was taught to have a big emphasis on writing and maintaining readability in code. So, this was something I strove for while doing this project to the best of ability. So, I decided to `typedef` all of my `struct` types to something more readable. Additionally, I personally don't like having underscores in my function names and variables, so I decide to make away with those. I noticed that some variables would go well together, so I put the related ones together in a new `struct` type when I felt like it would sense. 

So, with my design considerations in mind , the new function prototypes and structure declarations look as so:

     typedef struct {
        Sphere *hitSpheres; /* Pointer to array of spheres hit */ 
        Point *hitPoints;   /* Pointer to array of points hit */ 
     } Intersected;`

     typedef struct {
        double minWidth;
        double maxWidth;
        double minHeight;
        double maxHeight;
        int picWidth;
        int picHeight;
     } Canvas;

    int FindIntersectionPoints(Sphere *slist, Ray r, int num, Intersected *list)

    Color castRay(int numHits, Ray r, Intersected *i, Color ambient, Light light, 
          Sphere *spheres, Point eye, int numSpheres)

    void castAllRays(Canvas *pic, Point eye, Sphere *s, Color ambient, Light light, int numSpheres)

### Other Considerations

I think that having added new `struct` type for various types of data made the code the little more intuitive and easier to digest. For example, in `castAllRays`, it's clear why the parameters are needed by the function. If we're casting some rays into a scene, we need a Canvas to cast scenes on. We can't see without a Point that "sees" the canvas. The ambient color and light will definitely affect how our scene will look, and of course, we need to know how many spheres will be passed into the scene as well. 

There was some difficulty in determining what variables could go together and justifying why they should go together. I think this stems from the amount of independent variables that originally needed to be passed from function to function. I'd like to reconsider my usage of `struct` types to package data, and probably look into having one that holds other `struct`s in order to wrap the data in something more intuitively understandable. 