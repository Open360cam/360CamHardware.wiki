One of the key design parameters in a two camera, **full 360** degree design is the lens FOV and image circle diameter. 

The FOV of the fisheye lens must be at least 190 degrees, preferably 220 degrees in order to achieve adequate overlap at the edges of the field of view.

* Most fisheye lenses have FOVs in the rang 170-190 degrees
* Most fisheye lenses have focal lengths of 1mm or greater, and thus image circles of 3.4 - 4 mm
* A majority of low cost 2MP and above image sensors are in a 1/4" format [OV5647](http://www.ovt.com/uploads/parts/OV5647.pdf) for example. This format has a 2.7mm vertical array height, and is thus requires a custom lens design in order to achieve a full 360 spherical field of view.

Our design utilizes a 1/3" 5MP chip (5.7x4.28mm). A full 360 spherical field of view is achieved using a high quality, 220 degree _(optical measurements show it is in the range 206-212 degrees)_, 1.17mm focal length with a 3.2mm image circle. 

![](https://docs.google.com/drawings/d/1qfG-w03bYuRvKSpJNDEqPN0JQ_ewQdfzTyqCp624rVs/pub?w=480&h=360)

We also list an option for a _Nearly_ 360 degree field of view utilizing the 1.56mm stock lens of the ELP-USB500W05G-L180 USB camera. This lens will not provide full 360 panoramic images.

![](https://docs.google.com/drawings/d/1Y7bsweQgcvMa-xUnCi001ipqLVIXz2fOsW-fbs8W32I/pub?w=480&h=360)