# TDA Issues for Observers

## Preplanning 
OOPGUI is the preplanning tool for OSIRIS. It saves observing plans e.g. integration time, dithering pattern, and instrument configurations in xml files. TDA observers ideally will use the offline GUI to plan their observations, and upload the xmls to Keck. The OAs or observers will run the saved xmls to execute OSIRIS observations. If need be the xmls can be modified on the fly.

## Calibrations 
OSIRIS calibrations are forgiving, observers can obtain darks an flats few days later if they didn't manage to do so on the same day. 
### Darks
Observers can take OSIRIS darks at any time.
### Rectification Matrices for Spectroscopy
OSIRIS rectification matrices account for wavelength calibrations and pixel-to-pixel variations. The matrices for all filters and lenslet scales are taken after each thermal cycle. End of night script will check the filters and scales used for science and copy the correct matrices to the data directory. Alternatively observers can download the rectification matrices from the OSIRIS webpage.
### Dome Flats for Imaging
There is no script to take dome flats, so observers need to familiarize themselves with the procedures, which are documented on the OSIRIS webpage. For ToO programs, observers should coordinate with the classical observers and the OAs to take dome flats. 

# TDA Issues for Observatory Operations
The issues will be on the AO operations, see AO TDA readiness. OSIRIS itself is always ready, unless it is offline for service works. 

