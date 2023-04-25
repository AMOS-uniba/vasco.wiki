Currently vasco works in interactive GUI mode.

## Preparing the data

### Load the catalogue
First of all vasco needs the set of reference points in the sky. Use `Ctrl+Shift+I` to load a catalogue in `tsv` format, for instance the provided `HYG30` which contains 5068 brightest stars.

### Load the sighting file
Next a sighting file from the Kvant software should be imported (`Ctrl+I`). A sighting files should contain a set of observed stars (herein referred to as _dots_) and a set of meteor positions as recorded in various frames.

_One common pitfall is that frame numbers `fno` must not begin with `0`, otherwise they are interpreted as octal numbers._

## Finding a rough estimate of the solution
At first, vasco works in **unpaired mode**, where the distance from each dot to all stars is measured and the nearest one is assumed to be the true source of the light. Multiple dots may be matched to the same star during the process, although this should not be the case with the final solution.

### Load the projection parameters
If available, use `Ctrl+L` to load the projection parameters from a YAML file. Usually they should not vary much between observations.

### Find a solution manually
Once you are sure that the position and time of the observation are correct, you may vary the parameters of the projection. Find a well visible asterism, for instance Orion, Taurus or Cassiopeia, and try to find the corresponding stars from the observation. The most important parameters here are

- $x_0$, the horizontal coordinate of the centre of the field of view. A good starting point is $w/2$ where $w$ is the width of the sensor in pixels.
- $y_0$, the vertical coordinate of the centre of the field of view. A sensible starting point is $h/2$ where $h$ is the height of the sensor in pixels.
- $a_0$, the rotation of the camera around the optical axis. 0° (north) is commonly aligned to the bottom of the image, but this may vary.
- $V$, the linear coefficient of the projection. Typical values are on the order of $0.002$ rad/pixel.

The recommended order is $a_0$ → $V$ → $x_0$ → $y_0$ → $a_0$ → $...$. The dots that are within $0.5°$ of a catalogue star will change their colour to yellow. Changing the constants slightly should produce large swaths of yellow dots.

## Refining the solution
Once most of the dots are identified, it is beneficial to remove all stars that are in the catalogue but were not observed, whether due to being too faint, obstructed by the horizon or an object, covered by clouds or misidentified by the detection software. It is possible to mask stars that are too far from any dot or too faint (constant threshold). Conversely, sometimes it is necessary to remove dots that were detected by the software but do not match any stars -- these might be planets, airplanes or other (almost) stationary light sources.

### Pairing dots to the catalogue stars
Now is the time to link each dot to a star. Use `Ctrl+P` to assign each dot to its nearest star. From now on vasco works in **paired mode** -- each star is linked to its image, even after changing the parameters of the projection or the time. This might not be the nearest star anymore. Masking and dot culling are still available if further refinement is required.

### Automatic optimization
The `optimize` button runs a number of iterations of the Nelder-Mead algorithm, trying to find a better match. Since the parameter space has many dimensions a good initial guess is required. Once about half of the dots are identified it should be able to align the rest automatically to some extent. 

## Kernel smoothing
In the paired mode the correction tabs are enabled. Vasco uses kernel smoothing to estimate the continuous vector field that describes the discrepancy between the catalogue and the observation. With correct projection constants all low-order effects (shift, rotation, hyperbolic projection) should already be eliminated and only higher-order effects should be visible.

The size of the kernel is determined by the `bandwidth` parameter of the smoother. A wider bandwidth produces a higher degree of smoothing. Setting a too narrow bandwidth gives too much weight to near stars and can result in artifacts. Reasonable values of the bandwidth are in the range of about $0.05$ -- $0.15$ rad. You are more than welcome to experiment. Note that dots that are very far from the meteor do not contribute to the estimate much and can be masked without care. It is vital that the nearest stars are aligned well.

The same bandwidth is applied to magnitudes: the brightness of each object should roughly correspond to the brightness of the object in the catalogue. This automatically captures the effect or dimming near the horizon (large air mass). Of course, magnitude data and the associated correction field are scalar.

The `optimize` button remains avilable too and it is much faster: since the assigment is already known, only the distance between the pairs needs ot be computed instead of the full Cartesian product.

## Exporting the dataset
Once you are happy with the alignment the correction can be applied to the meteor and exported to an XML file using `Ctrl+E`.