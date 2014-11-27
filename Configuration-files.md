The usual method for passing input to lensed is a configuration file. This is a file in the usual `*.ini` format. Below is a sample configuration.

```ini
; data
image   = observation.fits     ; the observed image, must be in units of counts/sec
mask    = obs_mask.fits        ; an optional mask: pixel value of 0 means excluded
gain    = 1800                 ; conversion factor from counts/sec to actual counts
offset  = 2.9633               ; flat-field offset in units of counts/sec

; options -- see `lensed -h`
ins     = true
mmodal  = true
outfile = true
;maxiter = 4000

; The following section lists all objects to be placed
; on the line of sight. The format is <id> = <name>,
; where <id> must be an unique identifier (see below),
; and <name> must correspond to an object in the kernel
; folder.
[objects]
host   = sersic
lens   = sie
source = sersic

; This section specifies the priors for each object
; defined above. The format is <id>.<param> = <prior>,
; where <id> is the object identifier from above,
; <param> must be a valid parameter for the object,
; and <prior> is a prior distribution.
[priors]
lens.x     = unif(45, 55)
lens.y     = unif(45, 55)
lens.r     = unif(12, 25)
lens.f     = unif(0, 1)
lens.pa    = unif(0, pi)
source.x   = unif(40, 60)
source.y   = unif(40, 60)
source.r   = unif(0, 10)
source.mag = unif(-5, 0)
source.n   = unif(0.5, 7.5)
source.f   = unif(0, 1)
source.pa  = unif(0, pi)

; This section assigns labels to parameters. This is
; subsequently used for output purposes only. The
; format is <id>.<param> = <label>, with the same notes
; regarding <id> and <param> as above.
[labels]
lens.x     = x_L
lens.y     = y_L
lens.r     = r_L
lens.f     = f_L
lens.pa    = \theta_L
source.x   = x_S
source.y   = y_S
source.r   = r_S
source.mag = mag_S
source.n   = n_S
source.f   = f_S
source.pa  = \theta_S
```
