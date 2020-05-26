<h2>Overview</h2>
Pytom supports the complete workflow of tomography, ranging from alignment of tilt series to reconstruction. For tilt series alignment, Pytom currently supports the alignment of projections by fiducials. Reconstruction by weighted backprojection and Iterative Nonuniform Fourier Reconstruction (INFR).

<h2>Theory and Implementation</h2>
<details><summary><strong>Theory and Implementation </strong></summary>
<h3>Alignment of tilt series</h3>
Prior to a 3D reconstruction projections must be aligned to a common coordinate system because despite the best efforts to keep the feature of interest in the center during acquisition movement is inevitable. Moreover, the electron optical lens system causes image rotations and even subtle focus-dependent magnification changes, which need to be compensated for.

Currently, PyTom only supports alignment by fiducials (gold beads). The positions of markers in the projection images need to be provided in the form of a text file (result of interactive marker localisation in the PyTomGUI) or in an EM-file (This file can be obtained by interactive marker localization in the [AV3/TOM ](https://bitbucket.org/FridoF/av3/src/master/) or EM packages). There is also a function in AV3 to convert IMOD marker files to an EM file (av3_wimp2em.m) and a direct import function into PyTom.

The PyTom alignment function simply minimizes the residual error of the coordinates projected from a 3D model (i.e., each marker has 3 coordinates assigned) and the observed coordinates in the projections. In more detail, 3D coordinates of the marker model, the projection shifts, and the image rotation are first computed using an analytical approach, in which a constant rotation (=tilt axis) and magnification is assumed (TiltAlignment.computeCoarseAlignment). This function determines a tilt axis (to x-axis) between 0 and 180 degrees; by definition for a tilt axis x there is a second solution, x+180 deg, that would satisfy the marker equations equally well. You need prior knowledge to decide, which tilt axis is correct - assuming the wrong tilt axis will yield reconstructions with the inverted handedness. In the alignment it can be specified if the solution 180<x<360 deg is supposed to be correct rather than the default solution 0<x<180 (handflip=True).

To determine the 3D coordinate system of the markers the coordinates of one marker point need to be defined. Thus, a reference marker needs to be chosen (irefmark). Reference coordinates (r) can be assigned to this reference marker or default values can be chosen. The default value is r=(x_iref-center,y_iref-center,0). x_iref and y_iref are the coordinates of the marker in a reference projection iref. The choice of the coordinates will determine the determined shifts of projections. In other words: different choices of the coordinates of the reference marker will result in shifted 3D reconstructions!

After approximate determination of the image rotations, translations, and 3D coordinates of the markers an optimization algorithm (TiltAlignment.alignFromFiducials) determines the tilt-angle specific image rotation, tilt-angle specific magnification, and again translations and 3D coordinates. For the reference projection iref the magnification is defined as 1.

The projections are aligned by inverse application of the determined translations, rotations, and magnifications to each projection. The transformation is carried out as a single interpolation in real space (default interpolation method: 3rd order spline).
<h3>Weighted Backprojection</strong></h3>
If a tomogram were reconstructed from the unprocessed projections the low-frequency information would be artificially enhanced as illustrated in Fig.1. To obtain a truthful 3D image the information below the so-called Crowther frequency need to be attenuated. This is accomplished by weighting the projections in Fourier space proportional to its frequency perpendicular to the tilt axis. This can be approximated as a 'ramp' function (analytical weighting). A more accurate weighting scheme would be to explicitly compute the overlapping information in Fourier space (exact weighting, not yet implemented in PyTom). In many cases it makes sense to furthermore apply a low-pass filter to the data to eliminate noise, which is dominant in the higher frequencies.

![Crowther criterion and sampling](http://strubi.chem.uu.nl/pytom/doc/images/crowther.jpg)
**Fig. 1**Sampling of Fourier space by projections in 2D. The Fourier transform of each projection samples a slice of Fourier space (black lines); its normal is determined by the tilt angle. The signal ‘leak’ of each sample point into the neighboring area is reciprocally proportional to the diameter D of the object. For reconstruction, the Fourier coefficients on the 3D grid (intersected lines) need to be approximated from the sampling points of the projections by an appropriate algorithm. In principle, the 3D signal can be reconstructed without any gaps to a resolution ''k_C'' if the entire tilt range of +/-90 deg was accessible. Restricting the tilting to +/-90 deg gives rise to a ‘missing wedge’.
</details>

***

<h2>3D Reconstruction of tomogram</h2>
[[Reconstruction using weighted backprojection]]

[[Reconstruction using INFR]]

<details><summary><strong>Import Marker coordinates from <em>IMOD</em></strong></summary>
<h3>overview</h3>
<a href="http://bio3d.colorado.edu/imod/" target="_blank">IMOD</a> is a common
program for reconstruction of electron tomograms. In particular, it has handy
functionality for tracking fiducial markers and features. The coordinates of
these features can be used for alignment in pytom, as described in the
following. From the files automatically generated during alignment with
<em>etomo</em> the marker coordinates for later use in PyTom can be obtained.

<h3><a id="wimp">Creating a <em>WIMP</em> file containing the marker coordinates</a></h3>
You will need one file from IMOD for reconstruction containing the coordinates
of the markers in the un-transformed tiltseries: the <em>WIMP</em> file. IMOD
itself by default makes use of a pre-transformed tiltseries according to
a crude pre-alignment of the tiltseries (see also: <a
href="http://bio3d.colorado.edu/imod/doc/man/tiltalign.html#TOP" target="_blank">
tiltalign documentation</a>). Thus, in order to get the raw
marker coordimates you need to transform them back, either in PyTom or the built-in
IMOD functions. IMOD will internally store the marker coordinates in a
<code>.fid</code> file and the pre-transformation in a
<code>.prexg</code> file. Moreover, the marker coordinates are stored in a coordinate system that is pre-shifted compared to the original files. The pre-shift binning value is somewhat hidden in the advanced options of the preprocessing tab in IMOD.

If you transform the marker coordinates in PyTom everything is straightforward. You obtain the WIMP files using <code>3dmod</code>:
<ol>
        <li>Start 3dmod by typing <code>3dmod</code> in the command line.
        </li>
        <li>Select the model file (<code>myTiltSeries.fid</code>), which is generated by the <code>etomo</code>
            workflow.
        </li>
        <li>Press 'OK'.
        </li>
        <li>A viewer for the tilt series and the small 3dmod window opens.
        </li>
        <li>Save WIMP file in the 3dmod window using menu: File -> Write Model As -> Wimp.
        </li>
</ol>

Alternatively you can convert the coordinates using imod tools, which is mentioned for the sake of completeness here: To convert the pre-transformed marker coordinates back to their original values the following IMOD programs can be used from the command line (see also: <a href="http://bio3d.colorado.edu/imod/doc/man/xfmodel.html#TOP"
target="_blank">xfmodel</a>):

<div class="codeFragment">
  <code>
xfmodel -back -prealign myTiltSeries.prexg -input myTiltSeries.fid -o myTiltSeries_raw.fid
  </code>
</div>

For tiltseries <code>myTiltSeries</code>, this command will generate a <code>.fid</code> file with back-transformed marker coordinates (=<code>myTiltSeries_raw.fid</code>). In case you worked with binned
images in the IMOD alignment you will also need to revert the binning. For example, the command would be the following for selection scale=1/8 (1/binimod):

<div class="codeFragment">
  <code>
xfmodel -back -scale 0.1250 -prealign myTiltSeries.prexg -input myTiltSeries.fid -o myTiltSeries_raw.fid
  </code>
</div>

The <code>_raw.fid</code> file can now be converted into an <em>WIMP</em> file in <code>3dmod</code> from the IMOD package:
<ol>
  <li>Start 3dmod by typing <code>3dmod</code> in the command line.
  </li>
  <li>Select the raw model file (the <code>myTiltSeries_raw.fid</code>, which was just generated). If you need to
      revert binning make sure you select model and also tilt series- otherwise the magnification is somehow not
      taken into account - weird ...
  </li>
  <li>Press 'OK'.
  </li>
  <li>A viewer for the tilt series and the small 3dmod window opens.
  </li>
  <li>Save WIMP file in the 3dmod window using menu: File -> Write Model As -> Wimp.
  </li>
</ol>

<a id="recwimp"><h3>Tomogram Alignment from WIMP file</h3></a>
The <a href="#rec3d">reconstruction script</a> now supports alignment from WIMP files. Just specify the WIMP file as the markerfile instead of an EM markerfile and there you go. Additionally, you may often need to specify the tilt angles in the form of a tlt file because they are typically not stored anywhere in the header.
</details>

</details>

