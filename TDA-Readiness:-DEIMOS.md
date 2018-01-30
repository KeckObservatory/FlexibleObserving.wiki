# TDA Issues for Observers

## Preplanning

ToO observers should specify their desired configuration:

* Observing mode: Direct imaging or spectroscopy.
* Slit width, if requested observing mode is spectroscopy.
* Grating, if requested observing mode is spectroscopy.
* Central wavelength, if requested observing mode is spectroscopy.
* Blocking filter (spectroscopy) or broad-band filter (direct imaging).

ToO observers should also consider if they will need to observe a standard star with their requested optical configuration.

## Daytime Calibrations

Even though the following calibrations are typically taken during the instrument afternoon checkout, they are taken using internal calibration lamps. Therefore, they can be taken at any time, even at night when other instrument is being used on sky.

* DEIMOS instrument focus. The set of images required to determine the DEIMOS internal focus can be taken at any time after the ToO is triggered using the internal calibration lamps.
* FCS reference frames. FCS reference frames should be taken for every combination of grating, central wavelength, blocking filter and focus used for the ToO observation. FCS reference frames are not needed in direct imaging mode.
* Arcs and spectroscopic flats. These are all internal, so they can be taken at any time during the day or night.
* Direct imaging dome flats. We may not be able to take these if the telescope is not configured for DEIMOS during the afternoon.
* Bias can be taken at any time after the ToO is triggered.

If the ToO is triggered when DEIMOS is one of the classically scheduled instruments, the internal focus and the bias taken by the classically scheduled observing team can also be used for the ToO observations. A separate set oF FCS reference frames, arcs and flats will generally be required for the ToO program, even when DEIMOS is one of the classically scheduled instruments on the day the ToO is triggered.

## Nighttime Calibrations

MIRA will be required in the following cases for ToO observations:

* If DEIMOS is not classically scheduled.
* If DEIMOS is classically scheduled in spectroscopy mode, but the ToO observations require direct imaging mode.
* If DEIMOS is classically scheduled in direct imaging mode, but the ToO observations require spectroscopy mode.

# TDA Issues for Observing Operations

* ToO observers will need to have some means to find out what is the configuration loaded in DEIMOS when the desire to trigger the ToO.
* DEIMOS configuration changes when a ToO is triggered might not be possible. For instance, if the ToO observers want to use the 600ZD grating, but the 900ZD and 1200G gratings are loaded in DEIMOS when the ToO is triggered, we may not be able to load the 600ZD grating in DEIMOS. We can consider changes in configuration, but only on a best effort basis, depending on what time of the day the ToO is triggered and the workload at the summit.
* We may not be able to support ToO observations in multi-slit mode.
