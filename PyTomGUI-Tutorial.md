<a name="TOC"></a>
## Table of Contents
1. [Introduction](#intro)

2. [Data](#data)

3. [Initialization](#init)

4. [Stage: Data transfer](#stage1)

    4.1 [Starting a new project](#stage1-newproject)
    
    4.2 [Collecting data](#stage1-collect)

    4.3 [Motion correction](#stage1-motioncorr)

5. [Stage: Tomographic reconstruction](#stage2)

    5.1 [Selecting tilt-series](#stage2-select)

    5.2 [Creating a markerfile](#stage2-markerfile)

    5.3 [Aligning tilt-series](#stage2-align)

    5.4 [CTF correction](#stage2-ctfcorr)

    5.5 [Reconstructing tomograms](#stage2-recon)

6. [Stage: Particle picking](#stage3)

    6.1 [Template matching](#stage3-template)

    6.2 [Removing wrongly assigned particles](#stage3-removal)

7. [Stage: Subtomogram analysis](#stage4)

    7.1 [Reconstructing subtomograms](#stage4-recon)

    7.2 [Aligning subtomograms](#stage4-align)

    7.3 [Classifying subtomograms](#stage4-class)

    7.4 [Re-aligning after classification](#stage4-realign)

    7.5 [Improving resolution by limiting tilt angles](#stage4-limit-tilt)

    7.6 [Tight mask for determining resolution](#stage4-masking)

8. [Conclusion](#conclusion)


<a name="intro"></a>
## 1. Introduction 
<a href="#TOC">(Back to top)</a>

The aim of this tutorial is to introduce you to the computational workflow in cryo-electron tomography (Cryo-ET). Cryo-ET is an imaging technique used to obtain high-resolution three-dimensional images of biological objects such as macromolecules and cells in their near native environment. Samples are tilted as they are imaged, resulting is a set of 2D images (tilt series), that can be combined to form a three-dimensional (3D) reconstruction ([figure](#figure-schematic-ET)). In Cryo-ET samples are immobilized in non-crystalline ice (imaged at temperatures below -150°C) allowing them to be imaged without dehydration or chemical fixation, processes which could disrupt or distort biological structures.

<a name="figure-schematic-ET"></a>
<p align="center">
  <img src="./files/gui-em-setup.jpg" width="600" />
</p>

*Figure: schematic of the electron tomography setup. The sample is tilted between -60° and +60°. The recorded Tilt-series images are combined into a tomographic reconstruction. From: <a href="https://commons.wikimedia.org/w/index.php?curid=45403034">Eikos, Own work, CC BY-SA 4.0</a>*

In the first step of the tutorial you will reconstruct several three-dimensional tomograms from measured tilt series. Using quantitative measures such as Fourier Shell Correlation (FSC) the resolution of a raw tomogram barely exceeds 50 Å – nevertheless, much higher resolution information will be present in your tomograms, but difficult to distinguish from the background – if you squint you tend to see quite some detail beyond this level. Larger macromolecular complexes can be identified visually in tomograms.

The limit on the resolution of the tomographic reconstruction is due to the maximal dose the sample tolerates. In order to extend the resolution, identical parts of the tomogram can be averaged. This is called subtomogram averaging. Resolutions beyond 4 Å have been achieved this way. In the second part of the tutorial you will select regions of interest within a reconstructed tomogram, and you will align the sub-tomograms to obtain a higher resolution structure of the object of interest. In many cases, the sub-tomograms will be structurally heterogeneous because they correspond to different states of the molecule under scrutiny. Finally, you will 'classify' the subtomograms into structurally more homogeneous bins, allowing you to analyze major structural differences in the data.

<a name="data"></a>
## 2. Data
<a href="#TOC">(Back to top)</a>

This tutorial makes use of [EMPIAR-10064](https://www.ebi.ac.uk/pdbe/emdb/empiar/entry/10064/) from the Electron Microscopy Database (EMDB). You can download the data by following the link. Specifically, we will use the four mixed tilt series which have varying defocus values. The tilt series have already been motion corrected and we will therefore skip this step in the processing pipeline. For completeness, we do give a description of how to apply it for uncorrected datasets.

<a name="init"></a>
## 3. Initialization
<a href="#TOC">(Back to top)</a>

We assume you have installed PyTomGUI (and its dependencies) at this point. For installation notes, see the [installation page](Installation).

PyTomGUI has dependencies on python3, openmpi, lib64, imod, and motioncor2. Before the GUI can run we first need to make sure they are on our path. In a cluster environment, for example, this can be done by using modules. Depending on your setup these dependencies can be initialized with the module functionality:
```
module load openmpi/2.1.1
module load python3/3.7
module load lib64/append
module load imod/4.10.25
module load motioncor2/1.2.1
module load pytom/0.980
```

<a name="stage1"></a>
## 4. Stage: Data transfer
<a href="#TOC">(Back to top)</a>

In this tutorial we will process four tilt series that are described in Khoshouei et al. (Journal of Structural Biology, 2016). The sample in the tilt series are purified mammalian 80S ribosomes. The data were recorded using SerialEM on a K2 detector in counting mode, using a VPP to improve contrast. 

The tilt series can be downloaded from the EMDB under accession code EMPIAR-10064. Make sure you only download the tilt series recorded with a Volta phase plate (VPP). The four tilt series are downloaded as mrc-stacks, which is not a default datatype of the PyTomGUI. In order for PyTomGUI to be able to incorporate the tilt series, each tilt image has to be saved as a mrc file. Furthermore, a meta file has to be generated. In the tutorial folder within PyTom you find a script named `mrcs2mrc.py` that helps you with this. Please run the script as follows on the downloaded files with mixed defocus as follows:
```
pytom /path/to/tutorial/mrcs2mrc.py -f /path/to/STACK.mrc -t /path/to/TARGET_DIR
```
Execute this for the following mrc stacks in the data you downloaded:
```
mixedCTEM_tomo1.mrc 
mixedCTEM_tomo2.mrc 
mixedCTEM_tomo3.mrc 
mixedCTEM_tomo4.mrc
```
Take into account that they need to be preceded by the path to their directory.

After executing the script you will find in the target directory a meta file (in mdoc format) and all the separate tilt images saved as mrcs. We need this directory in the next step for transferring the data to our PyTomGUI project.

<a name="stage1-newproject"></a>
### 4.1 Starting a new project
<a href="#TOC">(Back to top)</a>

Now we are ready to start PyTomGUI. Open the GUI by executing in terminal:
```
pytomGUI.py
```
Before we see the main view, we first need to create a new project (or open an existing one). 

> Go to the Project dropdown menu and click New

A popup screen will show and will ask for a project name as well as were to save it. Importantly, you need to select the folder first.

> Click Browse to select a place to store the project

Give the project a name (e.g. practice) by extending the path
In the popup screen you will end up with a line saying: `/path/to/projectname`

> Press Create

The GUI will now pop up ([figure](#figure-gui-main)). From this screen we will continue working. There are two panels: in the left panel—or main panel—the major processing stages are selected, in the right panel the individual actions of each stage are performed. The right panel is divided by tabs to access the actions required to complete the stage. Some actions still have different execution options.

Any time you can press Save in upper bar and close the program. Once that is done, you can continue at a later moment.

<a name="figure-gui-main"></a>
<p align="center">
  <img src="./files/gui-main-window.jpg" width="700" />
</p>

*Figure: main screen PyTomGUI.*

<a name="stage1-collect"></a>
### 4.2 Collecting data
<a href="#TOC">(Back to top)</a>

The data is already collected but needs to be imported into your own project folder to be able to process it. Therefore you first need to go to the Data Transfer stage in the left panel.

> Click on Data Transfer

The data that we are going to process contains four tilt series. We will process the tomograms as much as possible in one go. 

> Go to the Data Collection tab

> Activate Data Collection

Now we can transfer the individual tilt images (as created above) to our project. The Nanograph Folder and Mdoc folder are the same in our case. First, select the data for the Nanograph Folder.

> Change filetype from tif to mrc in the dropdown menu

> Press Browse

> Open the folder of the individual VPP tilt images

Then select the data for the Mdoc Folder and execute.

> Open the folder of the individual VPP tilt images

> Press Run

With Run the data is imported to your own project folder. This takes a few seconds. In the bottom of the screen there is a bar showing the percentage of the data that is imported. Once that is finished you can continue.

<a name="stage1-motioncorr"></a>
### 4.3 Motion correction
<a href="#TOC">(Back to top)</a>

As the data for this tutorial is already motion corrected we will not have to use the Motion Correction tab.

The input TIF files are composed of a series of frames for each tilt angle. In order to compensate for beam induced motion of the sample, a series of frames are recorded in rapid succession. The individual frames can be aligned during an initial preprocessing step called motion correction. The PyTom-GUI uses <a href="https://msg.ucsf.edu/software">Motioncor2</a> for motion correction. For motion correction one can supply additional files, like a gain reference file, which motioncor2 will use for correcting the different probabilities of pixels to record a signal. You can select if you want to align patches within the image, and whether you want to crop the images in Fourier space, i.e., to downsample the images (for example from super-resolution to normal-resolution). In the example, those options are not used.

NOTE: We will not use patches, nor binning or gain correction. If a file called gain_ref.dm4 is present in your data folder, this can be used for gain correction.

<a name="stage2"></a>
## 5. Stage: Tomographic reconstruction
<a href="#TOC">(Back to top)</a>

We have successful transferred the data into our project folder. The next step is tomographic reconstruction of the data. Therefore, we need to activate the Tomographic Reconstruction stage in the left panel.

> Click on the Enable Stage dropdown menu on top

> Select Tomographic Reconstruction

In the left panel the second button is now activated.

<a name="stage2-select"></a>
### 5.1 Selecting tilt-series
<a href="#TOC">(Back to top)</a>

During this step the tilt images will be squared. K2 images have a small difference in the x and y dimensions. Furthermore, pixels with extreme values will be corrected to the mean value and the data are copied to separate folders. The tomogram names will start from _000 on.

> Go to the Select Tomograms tab

> Press Refresh Tab

Now a table with the four tilt series will become visible. Please check all four boxes under create. You can do this by clicking all checkboxes individually, or by checking the box behind Apply to all. After checking the boxes the putative name of the tomogram is filled in automatically.

> Check the boxes for the tomograms

In the fourth column labelled by input files, one can select the folder where the tilt series is saved. As we will start from data that is already motion corrected, our data will be in Raw Nanographs instead of Motion Corrected. 

> Select Raw Nanographs for the input files column

> Press Run

It takes a few minutes before all the folders are made. In the terminal there is a message saying RuntimeWarning: Map ID string not found – not an MRC file, or file is corrupt. You can ignore this message. You can follow the progress of this step in the progress bar.

<a name="stage2-markerfile"></a>
### 5.2 Creating a markerfile
<a href="#TOC">(Back to top)</a>

The rough alignment of individual tilt images is known from the experiment, but that is not sufficiently accurate for a meaningful reconstruction. Thus, we need to correct for differences in rotation, translation, and magnification between individual tilt images. For this we have added gold particles (fiducials) to our sample. They form points of reference in each tilt image. The aim of this step is to trace their relative position in each of the tilt images.  You have to track at least five , evenly dispersed gold particles that are present in each tilt series. The goal here is to annotate these markers across each tilt series.

> Go to the Create Markerfile tab

> Click Create Markerfile

> Select a tomogram name in the Settings pop-up window

Recommended values for Binning Factor Reading and Binning Factor Finding Fiducials are 4 (or 8) and 12, respectively.

> Press Load Tilt Images

There are more parameters present in the Settings window, Angle tilt Axis (degrees), Reference Frame, Pixel Size (Å), Fiducial Size (Å). Those are filled in automatically based on the specifications in meta file. In the coming steps you will select the markers that you can use for tilt alignment. Good starting values for Accuracy level and Threshold cc_map are normal and 1.75. However, in case the markers are not selected as hoped, it can be wise to play around with these values.

Once the images are loaded you can navigate through the display of the tilt images with some hotkeys (see Figure 1).

FIGURE

The next steps consist of indexing fiducials and storing them in a markerfile. Start by automatic fiducial detection.

> Click Find Fiducials (or press F)

The Find Fiducial step influences the following steps, so it is key to have accurate detection. Depending on the Accuracy level and the Threshold cc_map more or less fiducials are found as well as false positive or false negatives. Gold beads can easily be detected by eye, and the found fiducials should match. You can cycle through the images with the hotkeys (Figure 1), to assess the fiducial selection. Play around with the threshold to see how it affects the detection. Once you have the threshold set to a decent result, you can continue with the other steps. The selection will likely not be perfect and therefore you will manually adjust it in the following part.

Continue by calculating the frame shifts based on the detected fiducials.

> Click Detect Frame Shifts (or press D)

For determining the frame shift between images, the next step will index the fiducials. This will automatically create a set of markers. Each marker should track a fiducial from the zero-degrees image through the full tilt series. The indexing step creates markers based on the zero-degrees tilt image (the reference image) and each detected fiducial in here will be numbered and tracked. Indexing can take some time (up to a few minutes). Therefore, it is advised that before you start, you remove the markers that you will not use in the reference image. 

Because the detection of fiducials throughout the tilt series is often not perfect, an indexed marker can often not be tracked through the full series. If you see at this point that a fiducial has not been detected throughout the tilt series, you should deselect it in the reference image (take into account though that at the highest tilt angles fiducials will often not be correctly detected). In addition, if a selection in the reference image is clearly not a gold bead, you should also deselect it. However, make sure one fiducial is detected at the tilt axis of the image—we need a so-called reference marker at the tilt axis. You deselect a marker by right-clicking it in the enlarged crop-out. By left-clicking in the full image the crop-out is centered on the mouse. Once you are satisfied with the selection, continue with indexing the fiducials.

> Click Index Fiducials (or press I)

When Index Fiducials is finished, colored numbers are displayed next to the markers in the reference image. Cycling through the tilt series you can assess how well the markers are annotated. Often they are not tracked fully, and in rare cases, the indexing might even jump from one marker to another. You now have two options: (1) redo the indexing or (2) fix the markers by manual intervention. The second likely needs to be done anyway and takes more time, so start with the first option: (1) badly annotated markers can be deselected in the reference frame, after which you can redo Detect Frame Shifts and Index Fiducials. Once you removed some indexes continue with (2) the manual adjustment.

> Click Manually adjust Markers (or press M)

FIGURE?

[When pressing M or selecting a marker in Adjust marker window, the hotkeys change. Pressing M again, or clicking deselect marker in the Adjust marker window, the normal hotkeys will be restored. Figure 2 shows the new hotkeys.]

Add/delete marker currently not working.

A list of the currently indexed markers will appear, showing how many annotations have been made for each marker through the full tilt series. Pressing Select Marker after clicking on a marker in the list will allow you to manually adjust the annotations of that specific marker. By pressing Next Missing Fiducial (hotkey: >) or Prev Missing Fiducial (hotkey: <) the selection will automatically take you to frames where the annotations is missing. In these frames you can add an annotation by selecting the fiducial in the crop-out. Besides these missing frames, you also need to ensure the marker is tracked through the tilt series. Once you are satisfied with the selection, you can redo Index Fiducials and the marker list will be updated. It is possible that the marker again shows a missing annotation, in that case repeat the manual adjustment and re-index, until the marker is fully annotated.

Repeat the above steps for each marker until they are all fully annotated. Once this is done you can save the markerfile.

> Press Create Markerfile

> Select all the marker and move them to the right column by pressing '>>'

The next step takes a few seconds.

> Press Recenter Markers 

> Press Save Markers


<a name="stage2-align"></a>
### 5.3 Aligning tilt-series
<a href="#TOC">(Back to top)</a>

<a name="stage2-ctfcorr"></a>
### 5.4 CTF correction
<a href="#TOC">(Back to top)</a>

All TEM images are subject to convolution with a Contrast-Transfer Function (CTF). Approximate deconvolution is ultimately required to get a faithful image of the specimen, analogous to the typical workflow in single particle analysis. Peculiar about cryo-ET is that the images have a strong defocus gradient due to the tilting of the specimen. This defocus gradient has to be considered when determining the CTF parameters (defocus, astigmatism, phase shift) and also in the CTF correction. The PyTomGUI employs CTFplotter from IMOD to determine the CTF parameters (CTF Determination) and PyTom’s own procedure for CTF Correction (phase flipping). For both, determination of CTF parameters and the actual CTF correction the tilt angle is required. Hence, CTF correction is performed after the tilt series alignment in the PyTomGUI workflow.

To start the CTF correction click the tab CTF Correction in the Tomographic Reconstruction stage. We start with the determination of the CTF parameters by CTF plotter in the CTF determination panel (Figure 6). The Folder Sorted & Aligned Tilt Images can be found in [myProject]/03_Tomographic_Reconstruction/tomogram_xxx/alignment/unweighted_unbinned_marker_x/. Enter the approximate Expected Defocus value, which is important for good starting parameters for the search.

<p align="center">
<img src="./files/gui-ctf-determination.jpg" width=700 />
</p>

*Figure 6. CTF determination. This panel sets the parameters for invoking CTFplotter (Figure 7).*

Pressing Execute command opens CTF plotter (Figure 7). If agreement between data and simulation is reasonable save the parameter table in the interface (best Fit each view separately). This procedure has to be repeated for each tilt series.

<p align="center">
<img src="./files/gui-ctf-plotter.jpg" width=700 />
</p>

*Figure 7. CTF plotter invoked by Execute Command button in CTF determination. The purple curve is the experimental radially averaged power spectrum and the green curve is the simulated one for the determined defocus value. Clicking Store in Table in the right menu and Save to File stores the determined parameters. Check Fit each view separately to get defocus of each micrograph rather than an averaged value and adjust Number of views to fit and Step view range for example to 1. Make sure the Find Astigmatism box is checked – otherwise the created fileformat will differ and create problems in the CTF correction.*

After determination of the CTF parameters the actual CTF correction can be performed, optionally in batch for a set of tomograms (Figure 8). In Fourier space phases are flipped in specific areas, whereby the image is divided into small stripes to account for the defocus gradient.

<p align="center">
<img src="./files/gui-ctf-correction.jpg" width=700 />
</p>

*Figure 8. CTF correction. In Batch Correction mode the phases of the Fourier transforms of the tilt series images are flipped according to the determined defocus values and taking into account of the defocus gradient in the images of the tilted specimen. Field size denotes the tile size for the Fourier transform and Grid spacing determines the width of stripes for the correction.*

<a name="stage2-recon"></a>
### 5.5 Reconstructing tomograms
<a href="#TOC">(Back to top)</a>

<a name="stage3"></a>
## 6. Stage: Particle picking
<a href="#TOC">(Back to top)</a>

<a name="stage3-template"></a>
### 6.1 Template matching
<a href="#TOC">(Back to top)</a>

<a name="stage3-removal"></a>
### 6.2 Removing wrongly assigned particles
<a href="#TOC">(Back to top)</a>

<a name="stage4"></a>
## 7. Stage: Subtomogram analysis
<a href="#TOC">(Back to top)</a>

<a name="stage4-recon"></a>
### 7.1 Reconstructing subtomograms
<a href="#TOC">(Back to top)</a>

<a name="stage4-align"></a>
### 7.2 Aligning subtomograms
<a href="#TOC">(Back to top)</a>

<a name="stage4-class"></a>
### 7.3 Classifying subtomograms
<a href="#TOC">(Back to top)</a>

<a name="stage4-realign"></a>
### 7.4 Re-aligning after classification
<a href="#TOC">(Back to top)</a>

<a name="stage4-limit-tilt"></a>
### 7.5 Improving resolution by limiting tilt angles
<a href="#TOC">(Back to top)</a>

<a name="stage4-masking"></a>
### 7.6 Tight mask for determining resolution
<a href="#TOC">(Back to top)</a>

<a name="conclusion"></a>
## 8. Conclusion
<a href="#TOC">(Back to top)</a>


<details><summary><strong>Data collection</strong></summary>
In the GUI you will see a "Stage Selection" panel on the left, with one active button Data Transfer. Click this button.<br/>
<br/> 
In the connected frame on the right you see two tabs (Figure 2). "Individual Assessment", and "Batch Mode". We will use Batch Mode to copy data to our project folder.<br/>
<br/>
The data we want to collect is stored <a href="https://cryo-em-nas1.bio.uu.nl:5016/sharing/kOdHSM7N8">here</a> (access code is: PyTomData). These data are four tiltseries that contributed to (Braunger, Pfeffer et al, Science 2018); the sample was crude cell membrane extract from HEK293 cells, which primarily contain free ribosomes and Endoplasmic Reticulum (ER) derived (ribosome-studded) vesicles. The data were recorded using SerialEM on a K2 detector in counting mode as frames. The folder contains the recorded frames for each tilt stored as tif files and a parameter file (from SerialEM data acquisition) stored as an mdoc-file. Make sure you tick the box for the mdoc collection as well. This file is not strictly required as long as the tilt angle, and unique prefix to the tilt series, are part of the filename. (Please do not use hyphens in your filename, and use "_" to delimit experimental parameters such a date, time, and angle.)<br/>
<br/>
<img src="./files/gui-data-collection.jpg" width=700 />
<br/>
Figure 2. Data collection and Motion Correction. The left panel is the Stage, where Data Transfer is active. In the main panel Batch mode for transferring and preprocessing a series of tomograms is chosen. After importing the data using Collect Data, the frames can be motion corrected by checking the Do Motion Correction box.
</details>

<details><summary><strong>Motion Correction</strong></summary>
The input TIF files are composed of a series of frames for each tilt angle. In order to compensate for beam induced motion of the sample, a series of frames are recorded in rapid succession. The individual frames can be aligned during an initial preprocessing step called motion correction. The PyTom-GUI uses <a href="https://msg.ucsf.edu/software">Motioncor2</a> for motion correction. For motion correction one can supply additional files, like a gain reference file, which motioncor2 will use for correcting the different probabilities of pixels to record a signal. You can select if you want to align patches within the image, and whether you want to crop the images in Fourier space, i.e., to downsample the images (for example from super-resolution to normal-resolution). In the example, those options are not used.<br/>
NOTE: We will not use patches, nor binning or gain correction. If a file called gain_ref.dm4 is present in your data folder, this can be used for gain correction.
</details>

<details><summary><strong>Tomographic Reconstruction: Tomogram alignment</strong></summary>
After successful data collection and motion correction, we are ready for the next step: Tomographic reconstruction. First you need to enable the Tomographic Reconstruction stage in the top menu, which then displays the Tomographic Reconstruction icon on the left panel in color (Figure 3).<br/>
<br/>
Click on the second button in the stage selection. Choose Select Tomograms and click on Refresh Tab to update the table of prospect tomogram folders, in which the tilt images names will be numbered with respect to their tilt angle. As we have downloaded three tilt series, we only see three options. Select the four options and press Run. Now, tilt images will be squared (for K2 images x and y dimensions differ slightly), extreme pixels will be corrected to the mean value and the data are copied to separate folders named tomogram_000–tomogram_003.<br/>
<br/>
<img src="./files/gui-tomograms.jpg" width=700 />
<br/>
Figure 3. Start organizing your project. In the Select Tomograms menu you invoke a file structure, which facilitates organizing your data.<br/>
<br/>
After this step we can go to the Create Markerfile tab (Figure 4). The rough alignment of individual tilt images is known from the experiment, but that is not sufficiently accurate for a meaningful reconstruction. Thus, we need to correct for differences in rotation, translation, and magnification between individual tilt images. For this we have added gold particles (fiducials) to our sample. They form points of reference in each tilt image. The aim of this step is to trace their relative position in each of the tilt images. You have to track at least five gold particles that are present in each tilt image. The GUI will aid you in this process.<br/>
<br/>
<img src="./files/gui-fiducial-selection.jpg" width=700 />
<br/>
Figure 4. Fiducial selection windows. From the main menu, you choose the Tomographic Reconstruction stage and the Create Markerfile tab therein. In there, Create Markerfile invokes the Settings menu. If you Load Tilt Images the display window (here image sorted_30.mrc is displayed) opens. Clicking Manually Adjust Markers opens the Select and Save Marker Sets (this name will be changed in the future to Edit Markers) window. The Create Markerfile button of the display menu opens Select and Save Marker Sets windows (which indeed does what its name says).<br/>
<br/>
Select a tomogram name, set the binning factors and press Load Tilt Images. After this you can select the accuracy of finding fiducials. Now press Find Fiducials. Consecutively press Detect Frameshift to account for the frame shift between images. Press Index Fiducials to create sets of fiducials automatically.<br/>
<br/>
Upon clicking an empty display window and a Settings window will open. In the Settings window you specify your tomogram (in Tomogram Name) as well as a number of parameters, which are wherever possible filled out automatically (e.g., pixelsize from specification in mdoc file). Recommended parameters for Binning Factor Reading and Finding Fiducials are 4 and 8 or 12, respectively. Accuracy level normal and Threshold cc_map 1.75 are good starting values. When you click Load Tilt Images the images are read into memory and eventually displayed.<br/>
<br/>
It is handy to navigate through the display of the tilt images with hotkeys. Some hotkeys that make it easier to navigate through tilt series: 1,2,3 display min, reference (typically 0 degrees) and max tilt angles, respectively. You can shift between frames using the left and right arrow.<br/>
<br/>
The marker detection and assignment bases on a semi-automated procedure. If you click Find Fiducials candidates for gold beads are detected in the images. The found candidates should correspond with beads you identify by eye, but it will inevitably also contain false positives and false negatives. Testing different values for the Threshold_cc_map may enable detecting more candidates (=lower threshold) or eliminating false positives (=higher threshold).<br/>
<br/>
Based on the found markers the images can be brought into approximate register by clicking Detect Frame Shifts.<br/>
<br/>
Good approximations of the shifts from one projection to another are the basis for the next step: Index Fiducials. Here, an algorithm seeks to assign indexes to markers throughout the tiltseries. If there are many candidates, this step can take really long – so it is advisable to limit the candidates in the reference projection (use hotkey ‘2’ in display window). You select Manually adjust Markers, then you can focus on areas in the overview image with the left mouse button and remove markers in the focus image with the right button (or add with left, if required). If you are done adjusting your markers in the reference projection press Index Fiducials.<br/>
<br/>
When the indexing is finalized, colored numbers are displayed next to those markers that could be indexed with confidence. Typically, for a number of markers this indexing will not succeed for all tilt angles. In some rare cases, the indexing might even jump from one marker to another. Both can be fixed by manual intervention. In the display window, the <(,) and >(.) buttons allow you to navigate to previous / next image. After some preliminary adjustment (e.g., adding/removing some markers in the reference projection using the Manually adjust Markers menu) you can press Index Fiducials again to help with indexing – however, do not be surprised if index numbers get changed. Occasionally, displaying the images as a loop using the 'l' button can be useful.<br/>
<br/>
Finally, you save the markers using the Create Markerfile menu. Choose those markers you want to use for the tilt series alignment and Save Markers. The markers will be saved in a file markerfile.em in the sorted folder of the respective tomogram. The coordinates have only been determined coarsely in the binned images. You can refine these positions in the unbinned images using a simple iterative algorithm by clicking Recenter Markers and finally saving them again.<br/>
<br/>
Note: If you do not want to use the fiducial localization from PyTomGUI you do not have to. In principle, everything required for the PyTom workflow is a file that contains the (indexed) marker coordinates. The underlying PyTom alignment functions also accept IMOD-generated wimp files instead of the pytom-generic markerfile.em format. You can also load these marker coordinates into the PyTomGUI when you load a WIMP markerfile in the Create Markerfile menu – PyTom also supports this format in addition to its native markerfile.em format. Alternatively, you can also use matlab function av3_wimp2em.m for conversion.<br/>
</details>

<details><summary><strong>Alignment</strong></summary>
After the creation of a markerfile, one can apply the image transformations to the tilt images. For the eventual high-resolution reconstructions, it is handy to generate the unbinned, aligned tilt images, which are created in this step. To this end we activate the Alignment panel and choose Batch Alignment to process all tomograms from the project. Clicking Refresh Tab should show all available tomograms. Select the folder where your sorted tilt images are ([PROJECTDIR]/03_Tomographic_Reconstruction/tomogram_???/sorted/), together with the respective metafile (located in the same folder). Make sure the binning factor is set to 1, as we will later use the unbinned aligned tiltseries. Check the sbatch box to submit the job to the queue or Run locally.<br/>
<br/>
<img src="./files/gui-alignment-parameters.jpg" width=700 />
<br/>
Figure 5. Transform alignment parameters to tilt series and write to disk.
</details>

<details><summary><strong>CTF Correction</strong></summary>
All TEM images are subject to convolution with a Contrast-Transfer Function (CTF). Approximate deconvolution is ultimately required to get a faithful image of the specimen, analogous to the typical workflow in single particle analysis. Peculiar about cryo-ET is that the images have a strong defocus gradient due to the tilting of the specimen. This defocus gradient has to be considered when determining the CTF parameters (defocus, astigmatism, phase shift) and also in the CTF correction. The PyTomGUI employs CTFplotter from IMOD to determine the CTF parameters (CTF Determination) and PyTom’s own procedure for CTF Correction (phase flipping). For both, determination of CTF parameters and the actual CTF correction the tilt angle is required. Hence, CTF correction is performed after the tilt series alignment in the PyTomGUI workflow.<br/>
<br/>
To start the CTF correction click the tab CTF Correction in the Tomographic Reconstruction stage. We start with the determination of the CTF parameters by CTF plotter in the CTF determination panel (Figure 6). The Folder Sorted & Aligned Tilt Images can be found in [myProject]/03_Tomographic_Reconstruction/tomogram_xxx/alignment/unweighted_unbinned_marker_x/. Enter the approximate Expected Defocus value, which is important for good starting parameters for the search.<br/>
<br/>
<img src="./files/gui-ctf-determination.jpg" width=700 />
<br/>
Figure 6. CTF determination. This panel sets the parameters for invoking CTFplotter (Figure 7).<br/>
<br/>
Pressing Execute command opens CTF plotter (Figure 7). If agreement between data and simulation is reasonable save the parameter table in the interface (best Fit each view separately). This procedure has to be repeated for each tilt series.<br/>
<br/>
<img src="./files/gui-ctf-plotter.jpg" width=700 />
<br/>
Figure 7. CTF plotter invoked by Execute Command button in CTF determination. The purple curve is the experimental radially averaged power spectrum and the green curve is the simulated one for the determined defocus value. Clicking Store in Table in the right menu and Save to File stores the determined parameters. Check Fit each view separately to get defocus of each micrograph rather than an averaged value and adjust Number of views to fit and Step view range for example to 1. Make sure the Find Astigmatism box is checked – otherwise the created fileformat will differ and create problems in the CTF correction.<br/>
<br/>
After determination of the CTF parameters the actual CTF correction can be performed, optionally in batch for a set of tomograms (Figure 8). In Fourier space phases are flipped in specific areas, whereby the image is divided into small stripes to account for the defocus gradient.<br/>
<br/>
<img src="./files/gui-ctf-correction.jpg" width=700 />
<br/>
Figure 8. CTF correction. In Batch Correction mode the phases of the Fourier transforms of the tilt series images are flipped according to the determined defocus values and taking into account of the defocus gradient in the images of the tilted specimen. Field size denotes the tile size for the Fourier transform and Grid spacing determines the width of stripes for the correction.
</details>

<details><summary><strong>Reconstruction</strong></summary>
After creation of the markerfile we compute overview reconstructions. PyTom supports two types of 3D reconstruction: weighted backprojection (WBP) and Iterative Nonuniform Fourier Reconstruction (INFR). WBP comes with two different weighting schemes: r*-weighting, which linearly enhances weights with increasing frequency, and a scheme which accounts for the precise angular sampling (going back to Harausz and van Heel). The former typically results in over-amplification of high-frequency noise, which is reduced with the alternative weighting scheme. The iterative INFR can achieve more accurate weighting and reconstruction at the expense of computation time.<br/>
<br/>
Under the Reconstruction tab you can choose Batch Reconstruction to reconstruct an entire set of tomograms using specified parameters (Figure 9). This mode support WBP (precise angular sampling) and INFR. The choice of the reference marker determines the coordinate system for the final reconstruction, as also the case for tilt series alignment. We typically use a Bin Factor of 8 for overview reconstructions. If sbatch is checked, the reconstruction will be submitted to the slurm queue.<br/>
<br/>
<img src="./files/gui-reconstruction.jpg" width=700 />
<br/>
Figure 9. Reconstruction of tomograms. Make sure that Ref. Marker is the same as for the unbinned aligned images created previously (in this case marker 0).
</details>

