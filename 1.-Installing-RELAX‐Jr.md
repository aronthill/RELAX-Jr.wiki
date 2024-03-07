### Downloading RELAX-Jr
RELAX-Jr can be installed by downloading the .zip file from the GitHub release, then unzipping this file into your EEGLAB plugins folder. Alternatively, RELAX-Jr can be installed directly from the EEGLAB _manage extensions_ menu (File > Manage EEGLAB extensions > search for RELAX).

### Installing Dependencies
You will also need to install several dependencies to allow RELAX-Jr to work:

1. [EEGLAB](https://sccn.ucsd.edu/eeglab/index.php) - RELAX-Jr runs within this toolbox.

2. [PREP Pipeline](http://vislab.github.io/EEG-Clean-Tools/). Unzip into your EEGLAB plugins folder, or install via the EEGLAB extension menu.

3. [Fieldtrip Toolbox](https://www.fieldtriptoolbox.org/). Unzip into your EEGLAB plugins folder, or install via the EEGLAB extension menu.

4. [PICARD](https://github.com/pierreablin/picard/tree/master/matlab_octave) (Preconditioned ICA for Real Data). This can be installed directly from the EEGLAB_manage_extensions_menu (File > Manage EEGLAB extensions > search for PICARD) 

5. [Adjusted ADJUST](https://github.com/ChildDevLab/MADE-EEG-preprocessing-pipeline/tree/master/adjusted_adjust_scripts). Unzip into the EEGLAB plugins folder.  

6. The MATLAB _Wavelet Toolbox_ and _Signal Processing Toolbox_. These can be installed from within MATLAB by clicking the "Add-ons" button in the toolbar at the top of the window, and searching for "wavelet toolbox" and "signal processing toolbox" in the search bar of the Add-On explorer window that pops up. To check if these are already installed on your version of MATLAB type 'ver' (without the quotation marks) into the MATLAB command window. We also recommend that the _Image Processing Toolbox_ is also installed. 


### Optional Dependencies 
By default, RELAX-Jr uses the PICARD algorithm for ICA decomposition. However, if you would like to use other options, such as FastICA, AMICA, or cudaICA, these will need to be installed. FastICA can be downloaded [here](http://research.ics.aalto.fi/ica/fastica/code/dlcode.shtml) (must unzip into EEGLAB plugins folder). AMICA can be installed from the EEGLAB extensions menu. cudaICA is a very fast version of the extended infomax ICA algorithm. We found it to be the best performer out of the ICA algorithms, but it can be difficult to install and requires an NVidia graphics card. Instructions for installing it can be found [here](https://sccn.ucsd.edu/wiki/Makoto%27s_useful_EEGLAB_code).

