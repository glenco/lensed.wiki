New models for lenses and sources can be added to Lensed by creating a new file with the model name and extension `.cl` in the `objects` folder.

The file has to contain a number of fixed elements. Consider the following example implementation of a singular isothermal sphere lens.

```c
// file: objects/sis.cl

// the type of object: LENS, SOURCE
type = LENS;

// the object parameters
params
{
    { "x" }, // x position
    { "y" }, // y position
    { "r" }  // Einstein radius
};

// the object data
// the same rules as for a regular struct apply
data
{
    float2 x; // lens position
    float r;  // Einstein radius
};

// a deflection function, since this is a lens
// the first argument is the object data
// the second argument is the image plane position
// the source plane position should be returned
static float2 deflection(constant data* this, float2 x)
{
    // deflection for SIS
    return this->r*normalize(x - this->x);   
};

// update object data for new parameters
// first argument is the object data
// further arguments are float values of the parameters
// the order is the same as in the definition
static void set(global data* this, float x, float y, float r)
{
    // lens position
    this->x = (float2)(x, y);
    
    // Einstein radius
    this->r = r;
};

```