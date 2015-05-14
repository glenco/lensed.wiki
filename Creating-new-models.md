New models for lenses and sources can be added to Lensed by creating a new file with the model name and extensions `.cl` in the `kernel` folder.

The file has to contain a number of fixed elements. Consider the following example implementation of a singular isothermal sphere lens.

```c
// file: kernel/sis.cl

// the type of object
OBJECT(sis) = LENS;

// the object parameters
PARAMETERS(sis)
{
    { "x" },
    { "y" },
    { "r" }
};

// the object data
// the same rules as for a regular struct apply
DATA(sis)
{
    float2 x; // lens position
    float r;  // Einstein radius
};

// a deflection function, since this is a lens
// the second argument is the image plane position
// the source plane position should be returned
DEFLECTION(sis, float2 x)
{
    // deflection for SIS
    // the object data is accessed via `sis->`
    return sis->r*normalize(x - sis->x);   
};

// setter function for updated parameters
// arguments are float values of the parameters
// the order is the same as in the definition
SET(sis, float x, float y, float r)
{
    // lens position
    // this is stored into the object data
    sis->x = (float2)(x, y);
    
    // Einstein radius
    sis->r = r;
};

```
