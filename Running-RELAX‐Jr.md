Once RELAX-Jr has been added to the EEGLAB plugins folder, you should be able to access the RELAX-Jr functions from the EEGLAB menu as per the image below. If you are interested in using the code directly rather than the GUI, the parameters to run RELAX can be set from the "RELAXJr_SET_PARAMETERS_AND_RUN.m" script, which implements the "RELAXJr_Wrapper.m" function (where each of the cleaning functions that RELAX utilises are called - this function can be explored if users are interested in understanding how RELAX-Jr works "under the hood").


![RELAXJr_stuff](https://github.com/aronthill/RELAX-Jr/assets/31600263/09c405c7-2089-4b63-9773-ef2a4104f559)


There are two main functions in the RELAX-Jr toolbox:

### Preprocess EEG data
This cleans EEG data files of artifacts, using an extreme artifact rejection step, then Multiple Wiener Filters and wavelet enhanced Independent Component Analysis.

### Epoch Data, Reject Bad Epochs and BL Correct EEG Data
Once the data have been cleaned, this step provides options to segment the data into epochs, to reject EEG epochs that seem to still contain artifacts, or unusual data even after cleaning, and to baseline correct the EEG epochs to remove any remaining influence of voltage drift.  If users are interested in running this step from code rather than the GUI, the script to open is: "RELAXJr_EPOCH_CLEAN_DATA_FOR_ANALYSIS.m".

