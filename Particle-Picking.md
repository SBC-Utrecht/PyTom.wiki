<details>
<summary><strong>Template Matching</strong>
</summary>
<h3>Overview</h3>
Features in a tomogram that resemble a structural 'template' can be localized in an automated fashion using 'template matching'. In this approach a 3D template is correlated with a given tomogram. In this procedure the different possible rotations and translations are sampled exhaustively using the algorithm described in <i>F&ouml;rster et al, Meth. Enzymol. 483:215-43 (2010)</I>.

<h3>Computing the correlation function</h3>
The script <code>bin/localization.py</code> allows computing the constrained local correlation of a tomogram and a reference in a local area described by a mask. The script supports MPI, which allows running the script on large computer clusters. Here is a call of the script:

<code>
mpirun --hostfile "pathToYourHostfile" -c "numberOfCPUs" pytom localization.py job.xml 2 2 2
</code>

The last <code>2 2 2</code> specify that the tomogram will be split into <code>2</code> parts along <code>x,y,z</code> dimension. => <code>8</code> subcubes are distributed during localization and merged when finished. This splitting of the volume does not change the results. However, please keep in mind that splitting a tomogram along either one dimension resulting in a volume size smaller than the reference size will fail! All parameters that influence the result are specified in the XML file <code>job.xml</code>. In detail, the XML file specifies:
<ul>
 <li><strong>Volume</strong>: Tomogram in <code>EM</code>, <code>MRC</code>
                        or <code>CCP4</code> format (<code>tomogram.em</code>)</li>
 <li><strong>Reference</strong>: A reference (<code>EM</code>, <code>MRC</code>
                        or <code>CCP4</code> format) (<code>reference.em</code>). The
                        reference is general of much smaller dimension than the tomogram.
                        We only support cubic volumes.</li>
 <li><strong>Mask</strong>: A mask for the reference (<code>EM</code>,
                        <code>MRC</code> or <code>CCP4</code> format) (<code>mask.em</code>).
                        The mask cube size must match the reference cube size. The mask
                        will typically be binary, but it does not have to. Follow <a
                        href="genMask.html">these instructions</a> to generate a spherical
                        mask with PyTom. However, mask do not need to be spherical - any
                        geometry is fine. Make sure that the mask does not "touch" the
                        edges of the volume but is fully contained in the cube. You will
                        then detect wrong objects such as gold-markers as your first hits.<br />
                        <center>
                                <img src="http://strubi.chem.uu.nl/pytom/doc/images/goodMask.png" border=3 bordercolor=#AAAAAA />A
                                good mask. <img src="http://strubi.chem.uu.nl/pytom/doc/images/badMask.png" border=3
                                        bordercolor=#AAAAAA /> A bad mask.
                        </center>
 </li>
 <li><strong>WedgeInfo</strong>: Information about the tilt
                        geometry (tilt range). In PyTom the missing wedge is specified by
                        the angle counter and clock-wise. Thus, a tilt range of -65-60
                        degrees would correspond to angles of 25 and 30 degrees. The wedge
                        can also be rotated in 3D space if y does not correspond to the
                        tilt axis.
 </li>
 <li><strong>Angles</strong>: A list of angles that specifies
                        the rotational sampling of the reference (and mask if
                        non-spherical).
 </li>
 <li><strong>Destination</strong>: directory where result files
                        are stored (correlation volume and corresponding orientations).
 </li>
 <li><strong>Score</strong>: The scoring function for template
                        matching is always the fast local correlation function (FLCFScore).
 </li>
</ul>

<h3>The job file - input for localization</h3>
This is a sample XML file specifying the localization job:
<code>
<pre>
&lt;JobDescription Destination=&quot;./results/&quot;&gt;
  &lt;Volume Filename=&quot;./tomogram.em&quot;/&gt;
  &lt;Reference Weighting=&quot;&quot; File=&quot;./reference.em&quot;/&gt;
  &lt;Mask Filename=&quot;./mask.em&quot; Binning=&quot;1&quot; isSphere=&quot;True&quot;/&gt;
  &lt;WedgeInfo Angle1=&quot;30&quot; Angle2=&quot;30&quot; CutoffRadius=&quot;0.0&quot; TiltAxis=&quot;custom&quot;&gt;
    &lt;Rotation Z1=&quot;0.0&quot; Z2=&quot;0.0&quot; X=&quot;0.0&quot;/&gt;
  &lt;/WedgeInfo&gt;
  &lt;Angles Type=&quot;FromEMFile&quot; File=&quot;angles_12.85_7112.em&quot;&gt;
    &lt;RefinementParameters Shells=&quot;6.0&quot; Increment=&quot;10.0&quot;/&gt;
    &lt;OldRotations/&gt;
  &lt;/Angles&gt;
  &lt;Score Type=&quot;FLCFScore&quot; Value=&quot;-100000000&quot;&gt;
    &lt;DistanceFunction Deviation=&quot;0.0&quot; Mean=&quot;0.0&quot; Filename=&quot;&quot;/&gt;
  &lt;/Score&gt;
&lt;/JobDescription&gt;
</pre>
</code>

<h3>Creating a job file using the localizationJob.py script</h3>
The <code>localizationJob.py</code> script allows you to create the xml file by prompting to fill in the appropriate parameters. Just run <code>./bin/localizationJob.py</code> with appropriate flags:

<code>
<pre>
    -v, --volume                Volume : the big volume (Is optional: No; Requires arguments: Yes)
    -r, --reference             Reference : the molecule searched (Is optional: No; Requires arguments: Yes)
    -m, --mask                  Mask : a mask  (Is optional: No; Requires arguments: Yes)
    --wedge1                    Wedge : first tilt angle. Must be 90-tilt! (Is optional: No; Requires arguments: Yes)
    --wedge2                    Wedge : second tilt angle.  Must be 90-tilt! (Is optional: No; Requires arguments: Yes)
    -a, --angles                Angles : name of angle list. Either :
                                    angles_50_100.em
                                    angles_38.53_256.em
                                    angles_35.76_320.em
                                    angles_25.25_980.em
                                    angles_19.95_1944.em
                                    angles_18_3040.em
                                    angles_12.85_7112.em
                                    angles_11_15192.em
                                    angles_07_45123.em
                                    angles_3_553680.em
                                     (Is optional: No; Requires arguments: Yes)
    -d, --destination   Destination : destination directory (Is optional: No; Requires arguments: Yes)
    -b, --band                  Lowpass filter : band - in pixels (Is optional: No; Requires arguments: Yes)
    --splitX                    Into how many parts do you want to split volume (X dimension) (Is optional: No; Requires arguments: Yes)
    --splitY                    Into how many parts do you want to split volume (Y dimension) (Is optional: No; Requires arguments: Yes)
    --splitZ                    Into how many parts do you want to split volume (Z dimension) (Is optional: No; Requires arguments: Yes)
    -j, --jobName               Specify job.xml filename (Is optional: No; Requires arguments: Yes)
    -h, --help                  Help. (Is optional: Yes; Requires arguments: No)
</pre>
</code>
The result of this script will be a <code>job.xml</code> and a <code>job.sh</code> file. The latter would be suitable for job submission on a CPU cluster (SGE queuing system).

<h3>Creating a job file in matlab</h3>
The av3 toolbox also has a function to create a xml job file. <a href="https://bitbucket.org/FridoF/av3/src/master/utils/av3_createFRMjobfile.m" createFRMjobfile>av3_createFRMjobfile.m</a>

<h3>Extracting positions and orientations of candidates using <em>extractCandidates.py</em></h3>
The correlation volume and corresponding orientations generated above need to be interpreted. The script <code>bin/extractCandidates.py</code> simply determines the peaks of the correlation volume and the corresponding orientations that are all stored in a particle list (xml file).

<code> 
<pre>
pytom &quot;PathToPyTom&quot;/bin/extractCandidates.py -j job.xml -n 100 -s 6 -r scores.em -o angles.em -p pl.xml -m -t pathToNewParticles
</pre>
 </code>
For usage, you need to specify the correlation (score) volume, where peaks are located <code>-r score.em </code>, and volume with best angle indexes <code>-o angles.em</code>. That will generate a particle list <code>-p pl.xml</code> (and a MOTL <code>pl.xml_MOTL.em</code> if -m is specified) in the current directory. The particle list will contain <code>-n 100</code> particles. The cut out radius around each peak is <code>-s 6</code>. In the resulting particle list, all particles will have a prefix determined by the <code>-t</code> option. Please note that you can include the complete (absolute) path to the particles, here, too. <code>-g</code> indicates the minimum distance from the edges, which will not be considered as potential candidates.

<h3 id="Estimate">Estimate the number of particles in tomogram by fit to Gaussian distribution</h3>
In order to estimate the approximate number of molecules in the tomogram statistically, run <code> plotGaussianFit.py</code>. A Gaussian will be fitted into the histogram of the score-values. Everything lower than 1 sigma from the fitted mean should be regarded as not significant hits.
<div class="codeFragment">
<code>
<pre>
NAME
plotGaussianFit.py
DESCRIPTION
    Do the Gaussian fitting on the found particle list.
OPTIONS
    -f, --file            Particle list after extracting candidates. (Is optional: No; Requires arguments: Yes)
    -n, --numberBins      Number of bins of histogram. Default is 10. (Is optional: Yes; Requires arguments: Yes)
    -p, --gaussianPeak    The correspondent index of the Gaussian peak. (Is optional: No; Requires arguments: Yes)
    -c, --nuberParticles  Number of particles up to CCC value. (Is optional: No; Requires arguments: Yes)
    -h, --help            Help. (Is optional: Yes; Requires arguments: No)
AUTHORS
    Yuxiang Chen
</pre>
</code>
</div>

<center>
        <figure>
                <img src='http://strubi.chem.uu.nl/pytom/doc/pytom/estimationCurve.png' height='50%' width='50%'/></center><br/>
                <figcaption>
                        The above plot showcases a fitted Gaussian (dashed green line) in the histogram (solid red line) of all scores determined during localization.
                </figcaption>
        </figure>
    </center>
    <br/>
To adjust your particle list to the determined score value, simply erase all particles with a value lower than the estimate. You can achieve that by either manually deleting all particles with a score lower than the estimate from the XML file using an text editor, or in the <code>ipytom</code> terminal with the following commands (in this example for 252 particles):
<div class="codeFragment">
<code>
<pre>
from pytom.basic.structures import ParticleList
pl = ParticleList()
newPl = pl[0:252]
newPL.toXMLFile('pl_first252.xml')
</pre>
</code>
</div>

</details>
<details>
<summary><strong>Localize Macromolecules interactively</strong></summary>
<h3 id="General">Overview</h3>
In many applications you may have no idea of the actual structure of your
molecule of interest or you may want to deliberately not use any information
that might be available. On these cases you will localize putatively
identical particles interactively using an appropriate graphical tool,
store the respective coordinates, and reconstruct the respective subvolumes.

Instead of reconstructing subvolumes using the coordinates you might also
box them out from the tomogram used for particle picking directly - however,
in PyTom we typically work with volumes of reduced resolution (binned) for
all overview purposes and avoid reconstructing the un-binned tomogram
because that would unnnecessarily block disk space. Moreover, CTF correction
requires seperate reconstruction of subtomograms anyway and hence we strongly
encourage following this route.

<details>
<summary><strong>PyTomGUI picking</strong></summary>
TODO.
</details>

<details>
<summary><strong>EMAN2 picking</strong></summary>
<h3>EMAN2 Boxer</h3>
The EMAN2 package provides a neat interface for interactive particle picking or 'boxing'. Hence, we support importing coordinates of subtomograms localized in EMAN2. This coordinate list is then transferred to the native PyTom format for dealing with subtomograms (particle list).

For a detailed tutorial on the usage of <code>e2spt_boxer.py</code> we refer to:
<a href="http://blake.bcm.edu/emanwiki/SPT/Spt?action=AttachFile&do=get&target=e2spt_users_guide_06_2012.pdf"
EMAN tutorial>EMAN2 single particle tomography tutorial</a>. 

Here, how we use it:

<div class="codeFragment">
  <code>
    e2spt_boxer.py "MyTomogram.em" -­-­inmemory
  </code>
</div>
There is also a argument <code>--yshort</code>, which you must <em>not</em> use
(this option applies to somewhat weird coordinate systems like the one from
IMOD).

In the <code>e2spt_boxer.py</code> you can conveniently mark the centers of
the particles of your interest. Before leaving the GUI you save the coordinates
in a file, which is then converted for usage in PyTom, e.g., for reference-free
subtomogram alignment and averaging.

<h3 id="practical2">Convert particle coordinates to particle list using <em>
bin/coords2PL.py</em></h3>
The script <code>bin/coords2PL.py</code> conveniently converts the coordinates
stored in the EMAN2 boxer tool into a PyTom particle list (XML file). In this
script you can also specify the future names of the to-be-generated subtomograms
as well as the respective missing wedges.
<div class="codeFragment">
  <code>
    pytom "MyPyTomPath"/bin/coords2PL.py -p "particleList" -c "CoordinateFile" -s "MySubtomogramNames" -w "MyWedge"
  </code>
</div>
In detail, the parameters are:
<ul>
  <li>
    <strong>particleList</strong>: file-name for the XML file that is generated.
  </li>
  <li>
    <strong>CoordinateFile</strong>: name of the ascii file containing the
    coordinates (i.e., the EMAN2 file).
  </li>
  <li>
    <strong>MySubtomogramNames</strong>: Root for subtomogram files. Could be something like
    <em>My/Subtomo/Directory/particle_</em> which would result in files named
    <code>particle_1</code>, <code>particle_2</code>, ... in the directory
    <code>My/Subtomo/Directory/</code>.
  </li>
  <li>
    <strong>MyWedge</strong>: Missing wedge. Can be specified by one angle (symmetrical
    missing wedge) or by two numbers seperated by a comma, e.g. <code>30</code> or
    <code>30,35.3<code>.
  </li>
</ul>
With the resulting particleList you can proceed to subtomogram reconstruction and analysis.
</details>
<details>
<summary>
<strong>
Particle Picking in Chimera
</strong>
</summary>
In UCSF Chimera positions can be marked in 3D. These coordinates can be stored in a CMM file (effectively an xml file containing coordinates. There is a little conversion script to create a particle list from such a cmm file in av3/tom: <a href="https://bitbucket.org/FridoF/av3/src/master/utils/av3_cmm2particleList.m" av3_cmm2particlelist.m>av3_cmm2particlelist.m</a>.
</details>

</details>