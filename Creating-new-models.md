Creating new models
===================

New models for lenses and sources can be added to lensed by creating a new file with the model name and extensions `.cl` in the `kernel` folder.

The file has to contain a number of fixed elements. Consider the following example implementation of a lens.

```c
// file: kernel/sis.cl

// the type of object
OBJECT(sis) = LENS;

// the model parameters
PARAMS(sis) = {
    { "x" },
    { "y" },
    { "r" }
};

// the object data: must be called struct <name>
struct sis
{
    float2 x; // lens position
    float r;  // Einstein radius
};

// the object function: for a lens, this is a function with
// signature static float2 <name>(constant struct <name>*, float2)
static float2 sis(constant struct sis* data, float2 x)
{
    // SIS deflection
    return data->r*normalize(x - data->x);
}

static void set_sis(global struct sis* data, float x1, float x2, float r)
{
    // lens position
    data->x = (float2)(x1, x2);
    
    // Einstein radius
    data->r = r;
}
```