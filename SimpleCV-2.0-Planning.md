This is a scratch pad for SimpleCV 2.0 plans.  It will probably eventually be rolled into a roadmap as we don't have one at the moment.


## Overview
The main changes for SimpleCV 2.0 is to make it a true modular framework.  The way the system works now is that everything is getting merged into the main core and although makes things simpler it's also very big and most people don't need everything that is built into simplecv.  The idea is to have a core system that people write extensions, plugins, modules or whatever taxonomy you want to use.  Then SimpleCV.org will list various modules that are hosted on github.  This will make SimpleCV much more streamlined, unit test will live with the individual module, simplecv's core will be very stripped down.  Things will be much easier to parallellize and you will only get the features you need.  Come release time there will be bundled releases of SimpleCV, where as the SimpleCV organization will bundle simplecv core with many of the modules they think should be included by default.  That way the bundled releases function similar to how the SimpleCV 1.x version works.


## The plugin system:
I envision the plugin system working similiar to how the flask web framework functions (ref: https://github.com/mitsuhiko/flask/blob/master/flask/exthook.py).  That exact code could probably be borrowed.  When SimpleCV loads it will use the same convention that flask uses with python system installed module with prefix "simplecv_".  These module files will be functions that will at as hooks into the simplecv core functions.  For example, the keypoint matching stuff would live in a module, each function would 'hook' into the core functionality like image by prefixing the function name with "image_". So the module would look something like:

```
def image_findKeypoints(*args, **kwargs):
   # find keypoint code here
```

The module system would then know to monkey patch this onto the Image class, and when you had the module installed it would automatically append to the Image object.

For example:

```
> # Without keypoint module enabled
> img = Image('simplecv')
> img.findKeypoints()
> error: function doesn't exist
> # With keypoint module enabled
> img = Image('simplecv')
> img.findKeypoints()
> FeatureSet: 10 keypoints found
```


SimpleCV Core could also use a configuration file to determine what plugins it should enable or disable. There could always be a shell command to read / write this file to ensure file is correct syntax (whether it be yaml, ini file, etc).

```
> simplecv module list
Available modules on system:
Enabled | Name
----------------------------------
        | Keypoints
   x    | image operations

visit simplecv.org/modules to find more
> simplecv module enable Keypoints
> simplecv: keypoint module enabled
```




