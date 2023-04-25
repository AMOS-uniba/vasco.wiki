Currently vasco work in interactive GUI mode.

## Preparing the data

### Load the catalogue
First of all vasco needs the set of reference points in the sky. Use `Ctrl+Shift+I` to load a catalogue in `tsv` format, for instance the provided `HYG30` which contains 5068 brightest stars.

### Load the sighting file
Next a sighting file from the Kvant software should be imported (`Ctrl+I`).

_One common pitfall is that frame numbers `fno` must not begin with `0`, otherwise they are interpreted as octal numbers._

## Finding a rough estimate of the solution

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
Once most of the stars are identified, it is beneficial to remove all stars that are in the catalogue but were not observed, whether due to being too faint, obstructed by the horizon or an object, covered by clouds or misidentified by the detection software.

