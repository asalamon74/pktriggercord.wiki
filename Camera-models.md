# Camera models

This page list the camera models supported / unsupported by
PkTriggerCord. This page also tries to describe the limitations, firmware
requirements, or bugs of specific camera models. When possible it
links to GitHub issues where more info can be found.

:heavy_check_mark: Camera model is supported. It is
still possible that there are several smaller bugs.

:heavy_check_mark: :beetle: Camera model is supported, but there are
serious bugs.

:question: Never tried, or tried with a very old version.

:x: Not working.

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

* **K100D**: :x:

    Not working.

* **K110D**: :x:

    Not working.

* **K100D Super**: :x:

    Not working.

* **K200D** :heavy_check_mark:

    Support is quite good.

* **K20D** :heavy_check_mark:

    Support is quite good, this model was also supported by the official Pentax Remote Assistant.

    This was the second supported camera model by [PK-Remote](http://pkremote.sourceforge.net/) the predecessor of PkTriggerCord.

* **Samsung GX-20** :heavy_check_mark:

    It's a renamed version of K20D, support level is the same.

* **K-m** :heavy_check_mark:

    Support is quite good.

* **K2000** :heavy_check_mark:

    Support is quite good. US renamed version of K-m.

* **K-7** :heavy_check_mark:

    This model is very similar to K-x, quite good support, see the details there.

* **K-x** :heavy_check_mark:

    Probably one of the best supported camera model with a few bugs:
    * There are image artifacts during timelapse videos if firmware 1.02 or 1.03 is used. It's better to use firmware 1.01
    * Changing shutter speed to 1/6000 is not working. It changes to 1/8 instead.
    * Cannot change ISO in M mode.

* **K-r** :heavy_check_mark:

    This model is very similar to K-x, quite good support, see the details there.

* **K-5** :heavy_check_mark:

    Quite good support.

* **K-S1**: :question:

    Last info is from 2017, it was not working back then. The problems were
    similar to K-70, so it might be better now, or maybe it would be
    possible to fix some of the problems.

* **K-S2**: :x:

    The downloaded image has several artifacts (pink color, bad
    pixels) which makes it quite useless.

* **K-1**: :x:

    Cannot take picture (See details: [Issue 10](https://github.com/asalamon74/pktriggercord/issues/10))

* **K-70**: :heavy_check_mark: :beetle:

    Command line interface works quite good, GUI is not really usable
    (Details: [Issue 14](https://github.com/asalamon74/pktriggercord/issues/14))

* **KP**: :question:

    Under testing.

* **K-1 II**: :question:

    Need more testing, bulb might not work (See details: [Issue 34](https://github.com/asalamon74/pktriggercord/issues/34))

* **K-3 II**: :question: 

    Lens correction has to be turned off (See details: [Issue 35](https://github.com/asalamon74/pktriggercord/issues/35))


## MILC K-mount

* **K-01**: :heavy_check_mark: :beetle:

    Quite buggy, bulb is not working (See details: [Issue 24](https://github.com/asalamon74/pktriggercord/issues/24))

## MILC Q-mount

* **Q-10** :x:

    Not working at all, the camera does not answer to the commands.

* **Q**, **Q-7**, **Q-S1** :question:

    Never tried, most likely not working.
