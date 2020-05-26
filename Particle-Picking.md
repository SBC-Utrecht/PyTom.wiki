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
This is a sample XML file specifying the localization job:


</details>