### Options

Options can be given in three places: as command line arguments, at the
top of the configuration file, or later in a group called `[options]`.

The following options are known to Lensed:

| Option     | Type          | Description                           | Default |
|------------|---------------|---------------------------------------|--------:|
| `gpu`      | `bool`        | Enable computations on GPU.           |  `true` |
| `output`   | `bool`        | Output results.                       |  `true` |
| `root`     | `string`      | Root element for all output paths.    |         |
| `image`    | `path`        | Input image, FITS file in counts/sec. |         |
| `gain`     | `int`, `path` | Conversion factor to counts.          |         |
| `offset`   | `real`        | Subtracted flat-field offset.         |     `0` |
| `weight`   | `path`        | Weight map in 1/(counts/sec)^2.       |  `none` |
| `mask`     | `path`        | Input mask, FITS file.                |  `none` |
| `psf`      | `path`        | Point-spread function, FITS file.     |  `none` |
| `nlive`    | `int`         | Number of live points.                |   `300` |
| `ins`      | `bool`        | Use importance nested sampling.       |  `true` |
| `mmodal`   | `bool`        | Mode separation (if ins = false).     |  `true` |
| `ceff`     | `bool`        | Constant efficiency mode.             |  `true` |
| `acc`      | `real`        | Target acceptance rate.               |  `0.05` |
| `tol`      | `real`        | Tolerance in log-evidence.            |   `0.1` |
| `shf`      | `real`        | Shrinking factor.                     |   `0.8` |
| `maxmodes` | `int`         | Maximum number of expected modes.     |   `100` |
| `updint`   | `int`         | Update interval for output.           |  `1000` |
| `seed`     | `int`         | Random number seed for sampling.      |    `-1` |
| `resume`   | `bool`        | Resume from last checkpoint.          | `false` |
| `maxiter`  | `int`         | Maximum number of iterations.         |     `0` |

The list of known options can be shown for any particular version of Lensed
using the command `lensed --help`.


### Objects

Objects are the individual components that create the physical model for the
reconstruction. Each object corresponds to a definition in the `kernel` folder
that lists its parameters and physical properties.

The model used for reconstruction is created by listing one or more objects in
the `[objects]` section of the configuration file, together with a unique name
for identification.

**Important:** The order of the objects in the configuration file determines the
physical layout of the system. If a source is meant to be placed before/behind a
lens, it must appear in the list of objects above/below that lens.

Example:

```ini
[objects]
lens   = sis
source = sersic
```

This describes a model that contains a SIS lens called `lens` and a Sérsic source
called `source`. The source appears behind the lens and will thus be deflected by
it.

```ini
[objects]
host   = sersic
lens   = sis
source = sersic
```

Same as above, but including a foreground Sérsic source hosted on the lens plane.
As the `host` object appears before the lens, it will not be deflected.


### Priors

Priors for parameters are specified in the `[priors]` section of a configuration
file. They are given in the format

```ini
[priors]
obj.param = <prior> <arg0> <arg1> ...
```

An exception is the pseudo-prior that fixes the value of a parameter, which is
given simply as `<value>` without any name.

The following priors are known:

-   `<value>` -- pseudo-prior that fixes the parameter to the given `<value>`
    (i.e. a delta function)
-   `unif <a> <b>` -- uniform prior on the interval [*a*, *b*]
-   `norm <m> <s>` -- normal prior with mean *m* and standard deviation *s*

Example:

```ini
[priors]

; parameter "x" of object "lens" is fixed to be 100
lens.x = 100

; uniform probability for parameter "x" of object "lens" to be in [80, 120]
lens.y = unif 80 120
```


### Labels

It is possible to attach labels to parameters for post-processing e.g. with
getdist. These labels are given in the `[labels]` section of a configuration
file. The format is

```ini
[labels]
obj.param = <label>
```

Example:

```ini
[labels]

; label parameter "x" of object "lens"
lens.x = x_L
```
