<details>
<summary><strong>3D reconstruction of subtomograms from aligned projections</strong></summary>
[[Subtomogram reconstruction]]
<h3 id="General">Overview</h3>
This section deals with the reconstruction of subtomograms
according to the positions stored in a particle list, which can be the
result of template matching (see <a href="localization.html">Localization 
Tutorial</a>) or of interactive localization using a tool like EMAN2 or UCSF Chimera.
The reconstruction is performed by weighted backprojection with different
reconstruction centers (= centers of particles).
<h3 id="recSubTomos">Things you should know to avoid desaster</h3>
Take care during the reconstruction process for three things:
<ul>
<li>
<strong>Coordinate system of projections</strong>: Projections are aligned based on a
coordinate system that is assigned to the gold markers (or any
other reference system). Thus, if the coordinate system that is used for
alignment of the weighted projections and that used for reconstructing
the volume for picking the particles you will end up in a mess, i.e.,
your subvolumes likely will not include particles.
</li>
<li>
<strong>Reconstruction center</strong>: During reconstruction of the picking
volume you might have provided a reconstruction center of your tomogram that
deviates from the default value. Another possibility is that you might have
cropped your volume after reconstruction because part of it was simply devoid
of any interesting stuff. Both, a specific reconstruction center and cropping of
the volume lead to a shift of the coordinates in the particle list compared
to the coordinates that would result from backprojection of the aligned projections.
Thus, offset must be specified or you will end up in Nirvana.
</li>
<li>
<strong>Binning factor of particle list and projections</strong>: Moreover, you must
make sure that you interpret weighted projections and the particle list
with the correct binning factor: typically, particles will be picked
in a downsampled volume and the subtomograms will be reconstructed
from full-sized projections to get the subtomogram at its maximum
magnification. The correct binning factor interrelating the two must
be provided, otherwise you might also end up in nowhere land.
</li>
<li>
Make sure that your particle list is not a mix of particles stemming from multiple tomograms.
You should be able to tell by checking the <code>Origin</code> attribute in the particle list XML file.
</li>
</ul>
<h3 id="practical">Reconstruct subtomograms using <em>reconstructWB.py</em> </h3>
Using the <code>bin/reconstructWB.py</code> script, you can reconstruct
a set of subtomograms (or a single tomogram) from weighted and aligned projections by
backprojection. As explained above you
need to specify the correct parameters to ensure that the coordinates
of your particle list and the projections correspond.

The script <code>reconstructWB.py</code> takes the following parameters:
<ul>
<li><strong>--projectionDirectory</strong>: Directory containing weighted projections
</li>
<li><strong>--particleList</strong>: XML particle list
</li>
<li><strong>--size</strong>: size of resulting tomogram. The volumes are always
cubic.
</li>
<li><strong>--coordinateBinning</strong>: optional: the particle list is typically obtained from
a binned tomogram. For reconstruction of unbinned subtomograms the binning needs to
be inverted - otherwise the reconstructions would be performed at the wrong
coordinates.
</li>
<li><strong>--applyWeighting</strong>: optional: apply weighting before reconstruction
(if projections are not weighted already)
</li>
<li><strong>--recOffset</strong>: Volume that is used for particle
localization might have been reconstructed with a coordinate offset or it
may be cropped (often in z) to remove 'empty' parts. Since the projection
coordinate system is still un-altered the information about discarded volume in x,y,z must
be provided to perform reconstructions at the correct coordinates.<br />
</li>
</ul>
Here is an example: 
<code>
<pre>
reconstructWB.py -p pl.xml --projectionDirectory ../reconstructTomo/alignedProjections/ -s 25 -b 1 -o 0,0,192
</pre>
</code>
Here, we reconstruct the subtomograms specified in the partcilelist <code>pl.xml</code>.
All particles will be reconstructed into the <code>../particles</code> folder. Their cube size will be <code>25</code> pixels in each dimension.
In the previous tomogram reconstruction <a href="reconstructTomograms.html">step</a>, the tomogram was reconstructed to a size of <code>512,512,128</code> pixels.
The projections stored in <code>../reconstructTomo/alignedProjections</code> have a size of <code>512,512</code>, hence the <code>coordinateBinning</code> parameter is set to <code>1</code>.
However, the only really complicated parameter here is the reconstruction offset determined to <code>-o 0,0,192</code>.
</details>

***

<details>
<summary><strong>Create an average</strong></summary>
<h3>Average using <em>average.py</em></h3>
After reconstructing the subtomogram it may be handy to average them, in particular if they are aligned to some extent. To this end you can use the following command:
<div class="codeFragment">
<code>
pytom PathToPyTom/bin/average.py -p yourParticleListXML -a pathOfAverage.em
</code>
</div>
This will generate an average of <code>yourParticleListXML</code> called <code>pathOfAverage.em</code>. Here are the possible parameters:
<code>
<pre>
NAME
    average.py
DESCRIPTION
    Avergae a particle. Documentation is available at
        http://www.pytom.org/doc/pytom/average.html
OPTIONS
    -p, --particleList    XML particle list to be averaged. (Is optional: No; Requires arguments: Yes)
    -a, --average         Resulting average filename. (Is optional: No; Requires arguments: Yes)
    --startIndex          Resulting average filename. (Is optional: Yes; Requires arguments: Yes)
    --endIndex            Resulting average filename. (Is optional: Yes; Requires arguments: Yes)
    --infoVolumes         Generate info volumes like wedge volume. (Is optional: Yes; Requires arguments: No)
    --progressbarOff      Display a progressbar. On by default (Is optional: Yes; Requires arguments: No)
    --fromAlignmentList   Average from alignment list XML instead from particleListXML. Optional, off by default. (Is optional: Yes; Requires arguments: Yes)
    --help                Print this help. (Is optional: Yes; Requires arguments: No)
AUTHORS
    Thomas Hrabe
</pre>
</code>
</details>