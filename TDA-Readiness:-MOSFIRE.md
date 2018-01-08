# TDA Issues for Observers

For short notice time domain observations the observers will presumably be using long slit or imaging modes on MOSFIRE.  MOS masks are possible due to the CSU and some observers may want that ability, but for now, I will only consider long slit or imaging.

## Imaging

Observers need to have basic familiarity with the operation of the instrument.  If they have used MOSFIRE imaging before, there should be minimal barriers to use for TDA.  They simply need to come in knowing what filters, exposure times, and dither patterns they want to use and how to obtain calibration data for those science data.

## Long Slit Spectroscopy

Observers need to have basic familiarity with the operation of the instrument.  They should have planned out the process of target acquisition and their observing sequence (filters, exposure times, and nod patterns).

Observers also need to have considered whether they will use a traditional long slit, or whether they wish to use one of the long2pos or long3pos modes.

Target Acquisition for bright targets (J < 12) with long slit observations are usually aligned on the slit using the "bright long" process in the Slitmask Alignment Tool (SAT).  For fainter targets, observers can simply use the normal “fine align” tab of the SAT with the alignment version of the long slit mask (or a long2pos or long3pos variant).

For imaging or long slit observations, observers can use the MOSFIRE GUI to select their observing sequence (e.g. slit nod or ABBA pattern).  If observers are using the long slit mode, they should be advised to use a larger nod distance to make sure the target does not overlap any pixels which might be suffering from the latent image that may have been left during the alignment process.

For long2pos or long3pos, observers will use the scripts prepared for those observations.  If observers are already familiar with MOSFIRE observations, this should be easy.

## Calibrations

Calibrations for MOSFIRE are quite forgiving, so the observers can obtain their flats and arcs several days later or from the archive if a standard slit is used.

# TDA Issues for Observatory Operations

If MOSFIRE is to be ready to use at any time, we will need to perform the MOSFIRE pre-run checkout when it first goes on the telescope.  This requires about half an hour of SA time.

Since it is likely MOSFIRE will sit on the telescope for periods longer than a few nights, we should initialize the CSU bars roughly once per week.  This will require some scheduling to make sure it is done at a safe rotator angle.  

To streamline the above processes, we should create an instrument checkout script (replacing the manual procedure on the instrument web page).  This will need rotator position knowledge (and control) to make it safe for the instrument.

## Questions

What are the implications of controlling (or even just reading) the rotator for a non-active instrument?  i.e. Can I command MOSFIRE to a new physical drive angle while someone else is observing with a Naysmith instrument?
