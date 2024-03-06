### RELAX-Jr Parameter Options

When "Preprocess EEG data" is selected, RELAX-Jr provides a window to set a number of parameters for use while cleaning the data.

The default parameters were rigorously tested in our study of RELAX-Jr performance in a large neurodevelopmental dataset. We therefore recommend the use of these defaults for most purposes. 

<img width="1336" alt="RELAX_Param_Window" src="https://github.com/aronthill/RELAX-Jr/assets/31600263/e87580a4-a56b-4974-aa11-787ffb48f65e">

Also note that you can set these parameters and run RELAX-Jr from within a MATLAB script, rather than via the GUI, by opening the template "RELAX_SET_PARAMETERS_AND_RUN.m" (recommended for more advanced users only).

### Raw Data Folder
Here you should specify the folder where the raw data you want to clean is located. RELAX-Jr will clean the files within this folder (as long as they are EEGLAB formatted files - .set). Note that if you need to recode stimuli or response triggers (for example, changing the trigger to specify whether the response was correct or not), you should perform this recoding before cleaning the data with RELAX-Jr (RELAX-Jr removes extreme outlying periods from the data, so recoding the triggers after cleaning with RELAX may lead to inaccuracies).

### File to Clean
If you would like to clean only one file, specify the file name (including the .set) here. Otherwise, RELAX will clean multiple files.

### Cap Location File
Here you should specify the file that contains the EEG coordinates that match your EEG cap. If the correct electrode locations are already in your EEG files, you can leave this blank.

### Electrodes to Exclude
EEG data are commonly recorded with extra electrodes (for example EOG electrodes, mastoid electrodes, ECG electrodes). Here you should list the electrodes that you do not want to include in the cleaning. Note that RELAX was not designed to include EOG (eye) electrodes or ECG electrodes, so these should be removed. Mastoid / earlobe electrodes were also not included when RELAX was designed. We note that ICLabel was not trained on data that included mastoid / earlobe electrodes, so while we suspect RELAX would cope with these electrodes, it may reduce performance, and we recommend removing all but scalp electrodes unless absolutely necessary.

### Bandpass Filter
RELAX uses Butterworth filtering (by default) to remove very low and very high frequency voltage shifts. Here you should specify the cutoff frequencies, such that only frequencies between these values are passed through the filter (and frequencies below the lower cutoff and above the upper cutoff are removed). Note that if you are studying event-related potentials (ERPs), it is better to have the high pass cutoff at 0.25Hz or lower (as ERPs are influenced by slow wave oscillations below 1Hz). Alternatively, if you are not examining ERPs or oscillations near 1Hz, it is better to have the high pass cutoff at 1Hz, as we found that Multiple Wiener Filtering is better at cleaning artifacts with this setting, and previous research has demonstrated that independent component analysis (ICA) performs better when data is high pass filtered at 1Hz.

### Line Noise Frequency
Specify the frequency at which your power mains oscillates, so this frequency can be filtered out of the data. For example, in Australia the power grid alternates at 50Hz, which often adds an artifact to the data at this frequency, so 50Hz should be specified for removal. In the USA, the power grid alternates at 60Hz, so this frequency should be specified for removal.

### Max Proportion of Electrodes that can be deleted as bad
RELAX removes electrodes if they contain extreme outlying artifacts for more than a certain proportion of the data. However, if you remove too many electrodes from the data, your analysis will be adversely affected. We set a default of removing at most 20% of the total electrodes. However, you can alter this value here.

**Extreme noise proportion electrode deletion threshold**
RELAX uses multiple methods to detect extreme artifacts (which suggest that even with cleaning, the neural activity would not be analyzable). These are explained in detail in our publication (and a description of each method and the setting of their thresholds is described shortly). This setting allows the user to specify what proportion of the total data from each electrode should be marked as an extreme outlier (cumulative across all outlier detection methods) before an electrode is deleted.

**Muscle noise proportion electrode deletion threshold**
After the step where electrodes are deleted if they contain too many extreme artifacts, you can also mark electrodes for deletion if more than a certain proportion of the data are contaminated by muscle activity. This can help the Multiple Wiener Filtering (MWF) performance, as MWF performs best if clean periods of the data can be identified (and sometimes with multiple electrodes showing extended periods of muscle activity, clean periods can be difficult to find). Note that if your data is commonly contaminated by muscle activity, then you may want to increase the muscle exclusion threshold. This will make the MWF and wICA cleaning steps have to do more of the "work" of muscle artifact cleaning, but may be preferable to losing a large number of electrodes for every participant.

