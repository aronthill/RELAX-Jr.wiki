## RELAX-Jr Parameter Options

When "Preprocess EEG data" is selected, RELAX-Jr provides a window to set a number of parameters for use while cleaning the data.

The default parameters were rigorously tested in our study of RELAX-Jr performance in a neurodevelopmental dataset. We therefore recommend the use of these defaults for most purposes. 

<img width="1336" alt="RELAX_Param_Window" src="https://github.com/aronthill/RELAX-Jr/assets/31600263/e87580a4-a56b-4974-aa11-787ffb48f65e">

Also note that you can set these parameters and run RELAX-Jr from within a MATLAB script, rather than via the GUI, by opening the template "RELAX_SET_PARAMETERS_AND_RUN.m" (recommended for more advanced users only).

### Raw Data Folder
Here you should specify the folder where the raw data you want to clean is located. RELAX-Jr will clean the files within this folder (which need to be in EEGLAB '.set' format). Note that if you need to recode stimuli or response triggers (for example, changing the trigger to specify whether the response was correct or not), you should perform this recoding before cleaning the data with RELAX-Jr (RELAX-Jr removes extreme outlying periods from the data, so recoding the triggers after cleaning could potentially lead to inaccuracies).

### File to Clean
If you would like to clean only one file, specify the file name here (including the '.set' extension). Otherwise, RELAX-Jr will clean multiple files.

### Cap Location File
Here you should specify the file that contains the EEG coordinates that match your EEG cap. If the correct electrode locations are already in your EEG files, this can be left blank.

### Electrodes to Exclude
EEG data are commonly recorded with extra electrodes (for example EOG electrodes, mastoid electrodes, ECG electrodes). Here you should list the electrodes that you do not want included in the cleaning. Note that RELAX-Jr was not designed to include EOG (eye) electrodes or ECG electrodes, so these should be removed. Mastoid / earlobe electrodes were also not included when RELAX was designed. 

### Bandpass Filter
RELAX uses Butterworth filtering (by default) to remove very low and very high frequency voltage shifts. Here, you should specify the cutoff frequencies, such that only frequencies between these values are passed through the filter (and frequencies below the lower cutoff and above the upper cutoff are removed). Note that if you are studying event-related potentials (ERPs), it is better to have the high-pass cutoff at 0.25Hz or lower (as ERPs are influenced by slow wave oscillations below 1Hz). Alternatively, if you are not examining ERPs or oscillations near 1Hz, it is better to have the high pass cutoff at 1Hz, as we found that Multiple Wiener Filtering is better at cleaning artifacts with this setting, and previous research has demonstrated that independent component analysis (ICA) performs better when data is high pass filtered at 1Hz.

### Line Noise Frequency
Specify the frequency at which your power mains oscillates, so this frequency can be filtered out of the data. For example, in Australia and Europe, the power grid alternates at 50Hz, which often adds an artifact to the data at this frequency, so 50Hz should be specified for removal. In the USA, the power grid alternates at 60Hz, so this frequency should be specified for removal.

### Max Proportion of Electrodes that can be deleted as bad
RELAX-Jr removes electrodes if they contain extreme outlying artifacts for more than a certain proportion of the data. However, removal of too many electrodes can adversely affect results. We set a default of removing at most 20% of the total electrodes. However, this value can be altered here, if desired.

**Extreme noise proportion electrode deletion threshold**
RELAX-Jr uses multiple methods to detect extreme artifacts. This setting allows the user to specify what proportion of the total data from each electrode should be marked as an extreme outlier (cumulative across all outlier detection methods) before an electrode is deleted.

**Muscle noise proportion electrode deletion threshold**
After the step where electrodes are deleted if they contain too many extreme artifacts, you can also mark electrodes for deletion if more than a certain proportion of the data are contaminated by muscle activity. This can help the Multiple Wiener Filtering (MWF) performance, as MWF performs best if clean periods of the data can be identified (and sometimes with multiple electrodes showing extended periods of muscle activity, clean periods can be difficult to find). Note that if your data are commonly contaminated by muscle activity, then you may want to increase the muscle exclusion threshold. This will make the MWF and wICA cleaning steps have to do more of the "work" of muscle artifact cleaning, but may be preferable to losing a large number of electrodes for every participant.

### Extreme Outlier Detection Thresholds, applied to each 1s period:
These thresholds are set for RELAX-Jr to first check which electrodes should be deleted as bad, then which periods of the data should be rejected as bad.

_Absolute Voltage Shift_: If the maximum voltage minus the minimum voltage within a 1s period exceeds this value, the 1s period is marked as containing an extreme artifact, and is to be rejected.

_Improbable Voltage Distribution_: This checks the probability of the distribution of voltages found in the epoch (like a histogram of the frequency of each voltage). If the distribution of voltages is more standard deviations from the mean than the value set here, the 1s period is marked as containing an extreme artifact, and is to be rejected.

_Single Channel Kurtosis_: Similar to the previous metric, this checks the distribution of voltages found in the epoch (like a histogram of the frequency of each voltage), but instead of looking at the distribution, it checks the kurtosis (how sharp the peak of the bell curve is). If the kurtosis in any single channel is higher than the value set here, the 1s period is marked as containing an extreme artifact, and is to be rejected.

_All Channel Kurtosis_: Similar to the previous metric, this checks the kurtosis of voltages found in the epoch, but instead of just checking at each single electrode, this threshold checks the distribution across voltage values from all electrodes. If the kurtosis across all electrodes is higher than the value set here, the 1s period is marked as containing an extreme artifact, and is to be rejected.

_MAD from median voltage shift_: Calculates the Median and the Median Absolute Deviation (MAD) of max - min voltages for each electrode across all epochs. This threshold sets the multiplier of the MAD of the voltage shift within an epoch that an epoch has to be away from the median before being marked as bad.

_MAD from median voltage shift in blink affected epochs_: The same as above, but this threshold is applied specifically to blink affected epochs. Blinks contain large voltage shifts compared to the typical data, so RELAX does not include blink affected epochs when setting the threshold above (so as to not bias that threshold), and blink affected epochs are tested for extreme outlying data separately. As such, a smaller threshold is used, for example our default is 8. 8 MADs from the median of blink affected epochs is unlikely to be a blink, so should still be rejected as bad.

_Log frequency log power slope for detecting drift threshold_: EEG data produced by brain activity follows a 1/f distribution (so that lower frequencies produce more power than higher frequencies). Slope values of brain activity typically range from -2.5 to -0.8. A very negative value indicates very high power in the very low frequencies, and minimal power in other frequencies. In our experience, slopes < -4 reflect just voltage drift with no neural activity, so we have set these to be excluded.

### MWF Delay Period
The Multiple Wiener Filter (MWF) is a spatial and temporal filter simultaneously. To achieve this, the spatial filter for both the clean and artifact period templates is applied with a temporal delay for X number of consecutive samples, both before and after a specific timepoint. The delay period specifies how many samples (so how many timepoints in your data are taken into account when performing the MWF cleaning). When data is sampled at 1000Hz, a delay period of 8 means that 8ms ahead and 8ms behind each data point is taken into account when constructing the MWF to clean the data of artifacts. Somers et al., (2018) showed that higher delay periods led to better cleaning performance (although this plateaued when around 40ms of data was taken into account with the delay period).

### Use MWF to clean:
Sets the different types of artifacts to be cleaned with MWF. Note that RELAX-Jr was only tested using MWF to clean all three types of artifacts listed here, or with none of these artifacts cleaned (and just relying on wICA to clean the artifacts).

### Clean Artifacts with ICA?
You can set RELAX-Jr to perform no independent component analysis (ICA), to subtract artifactual ICA components detected by Adjusted-ADJUST, or to reduce the main signal in the artifact component (which is assumed to reduce the artifact part of the component, but not the neural activity mixed into the component) using wavelet enhanced ICA (wICA). Multiple ICA options are available.

### ICA Method:
Which ICA algorithm you would like to use if performing ICA. By default RELAX-Jr implements the PICARD algorithm. This algorithm shows state-of-the-art speed of convergence, while maintaining good performance. We therefore recommend this method. However, the use may also select another option, if preferred. 

### Does the data contain blinks?
Sets the likelihood that the data contain blinks. If the data are likely to contain blinks, RELAX-Jr will attempt to find and mark them so that outlier detection sections can be adjusted based on the presence of these blinks. If the data is less likely to contain blinks, RELAX-Jr will check for them, but will continue with cleaning without marking them if it cannot find them.

### Blink affected electrodes:
Specifies which electrodes will have been affected by blinks. Set frontal electrodes near the eyes here. These electrodes are averaged then voltage deviations in this average exceeding a certain threshold are marked as blinks.

_**Check your data and set the electrode labels here to match your system, otherwise RELAX may not detect the electrodes you are trying to specify. Please also note, that, by default, the electrodes listed are in 10-20 system nomenculature. However, by default, Geodesic Sensor Net caps use numbered channel names. It is therefore important to check that the sensor names you include correctly match the naming convention of your system.**_

### Left and Right sided HEOG electrodes:
Specifies horizontal eye movement affected electrodes. Specify these in order from most preferred to least preferred. Because these electrodes are also commonly affected by muscle activity, they are more often removed than other electrodes. Specifying a reasonable list of these electrodes allows RELAX-Jr to move to using the next electrode on the list if the first electrode in the list is not available. RELAX-Jr checks whether voltages at each of these electrodes shifts by X MAD from the median (set below), with voltage shifts in the opposite direction on the opposite side of the head. If this threshold is exceeded for a certain amount of time, the period is marked as containing a horizontal eye movement.


