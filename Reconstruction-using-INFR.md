<h3>Reconstruction using INFR</h3>
PyTom also supports a reconstruction algorithm called Iterative Nonuniform fast Fourier transform based Reconstruction method (<em>INFR</em>). For more details about this algorithm, please check:
<a href="http://www.sciencedirect.com/science/article/pii/S104784771300316X">
Iterative reconstruction of cryo-electron tomograms using nonuniform fast  Fourier transforms, Y. Chen et al., JSB 2014.</a>

The way to use it is simple:
<div class="codeFragment">
    <code>pytom PathToPytom/reconstruction/reconstruct_INFR.py</code>
</div>
It requires the following parameters:
<ul>
  <li><strong>-d</strong>: The directory name, in which all the aligned and
  unweighted projections are stored. Note that the projections should be EM
  format and the tilt angle information must be specified in the headers!
  </li>
  <li><strong>-i</strong>: Optional, the number of iterations to run. 10 by
  default.
  </li>
  <li><strong>-o</strong>: Output filename.</li>
</ul>
Note that INFR requires a lot of memory. Currently it is limited to
<em>1k x 1k</em> projections on most computers (i.e., depending on the amount
of memory you have).
</p>
To create the aligned projections you can also use PyTom. Simply use the <a href="#rec3d">script</a>
for WBP reconstruction, but omit weighting and reconstruction
(<em>--weightingType 0</em>):

<code>
<pre>
pytom PathToPytom/bin/reconstructTomogram.py --tiltSeriesPath MyTiltSeriesDir \
        --tiltSeriesPrefix NameOfTiltSeriesFiles --firstIndex 1 --lastIndex MyLastIndex \
        --referenceIndex MyReferenceProjectionIndex --markerFile MyMarkerFile \
        --referenceMarkerIndex MyReferenceMarkerIndex --projectionTargets \
        MyFileNameOfAlignedProjections --projectionBinning MyBinning --weightingType 0
</pre>
</code>
