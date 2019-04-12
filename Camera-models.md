# Camera models

This page list the camera models supported / unsupported by PkTriggerCord. It also tries to describe the limitations or bugs of specific camera models. 

_this page is under development_

## DSLR *ist series

* ***ist D** :question:

    Never tried. It's probably not working.

* ***ist DS** :x:

    It's not working.

* ***ist DS2** :question:

    Never tried. It's probably not working.

* ***ist DL2** :question:

    Never tried. It is basically the same as the Samsung GX-1L, so it's probably not working.

* **Samsung GX-1L** :x:

    It is possible to connect to the camera and read status info, but it's not possible to take pictures. Read more info here: [Issue 36](https://github.com/asalamon74/pktriggercord/issues/36)

## DSLR K series

* **K10D** :heavy_check_mark: 

    Support is quite good, this model was also supported by the official Pentax Remote Assistant. It requires firmware 1.20 or newer (see details: [Issue 23](https://github.com/asalamon74/pktriggercord/issues/23)).

    This was the first supported camera model by [PK-Remote](http://pkremote.sourceforge.net/) the predecessor of PkTriggerCord.

* **Samsung GX-10** :heavy_check_mark:

    It's a renamed version of K10D, support level is the same.

* **K20D** :heavy_check_mark: 
 
    Support is quite good, this model was also supported by the official Pentax Remote Assistant.

    This was the second supported camera model by [PK-Remote](http://pkremote.sourceforge.net/) the predecessor of PkTriggerCord.

* **Samsung GX-20** :heavy_check_mark:

    It's a renamed version of K20D, support level is the same.

  

* **K-7** :heavy_check_mark: 

    This model is very similar to K-x, quite good support, see the details there.

* **K-x** :heavy_check_mark: 

    Probably one of the best supported camera model with a few bugs:
    * There are image artifacts during timelapse videos if firmware 1.02 or 1.03 is used. It's better to use firmware 1.01    
    * Changing shutter speed to 1/6000 is not working. It changes to 1/8 instead. 
    * Cannot change ISO in M mode.

* **K-r** :heavy_check_mark: 

    This model is very similar to K-x, quite good support, see the details there.

* **K-S2**: :x:

    The downloaded image has several artifacts (pink color, bad pixels) which makes it quite useless.

## MILC K-mount

## MILC Q-mount

* **Q-10** :x: 

    Not working at all, the camera does not answer to the commands.

* **Q**, **Q-7**, **Q-S1** :question: 

    Never tried, most likely not working. 
