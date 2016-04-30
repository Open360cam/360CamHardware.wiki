# April 23rd 2016

## First spherical panoramas:
* This was created using 2 images captured with a 180 degree rotation (I only have 1 of the 220 degree lenses currently)
* Created with the free version of [PTGui](https://www.ptgui.com)
* Can be viewed using PTview, google street view app or other 360 spherical viewers
* Taken with the [LS-40180](http://www.uctronics.com/ls-40180-fish-eye-lens-105mm-focal-length-for-raspberry-pi-camera-board-p-2074l.html) fisheye (lower quality, but has an IR filter so color is correct)
![](http://i.imgur.com/TNTswUM.jpg)

[View on Google Stree View](https://www.google.com/maps/@43.8062169,-70.2512689,3a,90y,332.7h,82.47t/data=!3m7!1e1!3m5!1s-5MO35BMW5HE%2FVyUo9E1VHvI%2FAAAAAAAAHNw%2FE2HV6cnC8mYH1FQPFqYaJbeJtALE0PSlgCLIB!2e4!3e12!7i2172!8i1086)      or download full image here: http://imgur.com/TNTswUM


* Taken with the 1.17mm 220 degree lens DS13F117M12 from Day Optics
* Camera white balance is off due to no IR filte on lens

![](http://i.imgur.com/FxKGasV.jpg)
Download full size image here: http://imgur.com/FxKGasV

Raw input images

![](http://i.imgur.com/qB722AIm.jpg)

![](http://i.imgur.com/sTKMDFem.jpg)


# April 17th 2016

![](http://i.imgur.com/9lv8rzXm.jpg)
![](http://i.imgur.com/pooocH9m.jpg)

**This was the first field test of the V0.2 prototype. First, 2 camera images where captured using the 180 degree stock lens. Then one was replaced with the 220 DS13F117M12 from DayOptics for comparison.**

* Images captured at full resolution (2592x1944)
* Focus not optimized (plan to makes some code for focusing in the field) 
* Images captured using this [this code](https://github.com/Open360cam/360CamCode/blob/master/FullSizeSnapShot.py)

When viewed at full resolution, you can make out the limitations of this lens:
* Quite a lot of flair
* Marginal edge performance

### Camera 0

![Cam0_Stock180degLens](http://i.imgur.com/ZwVLw75m.jpg)

[Full size image](http://imgur.com/ZwVLw75)

### Camera 1

![](http://i.imgur.com/HDBUnVHm.jpg)

[Full size image](http://imgur.com/HDBUnVH)

### Camera 1 using 220 degree 1.17mm fl lens PN: DS13F117M12 from DayOptics

This lens does not have an IR filter, the white balance on the chip was not adjusted and thus the image color is wrong. This lens also has some lens flair, may be worse when the sun is right at the edge of the field of view.

![Cam1 220 degree 1.17mm fl lens](http://i.imgur.com/JRHatRrm.jpg)

[Full size image](http://imgur.com/JRHatRr)