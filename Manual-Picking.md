<h2>Particle picking and deselection in 3D</h2>

PyTomGUI has a particle picking viewer that can be opened from the **Particle Picking** stage. After opening a tomogram, you can either start manual picking on the volume directly or open a particle list obtained by template matching. The latter is often used to clean template matching results. For detailed instructions on the viewer see the PyTomGUI tutorial on the wiki.

Go to: `Particle Picking` -> `Manual Picking` -> Select a tomogram.

After it opens, press the load button and save buttons (on top) to open and save particle lists. After loading a particle list you might need to adjust the `Size Selection` to get a good view of the subtomograms.

The viewer provides some options to assist in cleaning template matching results:
- You can set a score threshold to remove particles with low correlation scores. There are some methods for automated estimation of the thresholds (see the [[Template matching]] page). You can also use the subtomogram window opened by the viewer. When you click a subtomogram, the correlation score is shown in the window title. You can try to find a threshold where the results become visibly worse. This can then be entered as the minimal score.
- You can apply a mask to the full tomogram to remove template matching results. For example, the mask can have the shape of a cell/organelle in the tomogram. This way you can filter out particles that are not inside the cell/organelle. The mask should have higher values on the places of interest than elsewhere. Ideally, provide a binary mask, but if its not yet binary PyTomGUI will attempt to convert it. The mask should have the exact same dimensions as the tomogram. More information in the [[Vesicle/organelle masking]] page.

**NOTE ON FILTERING** When applying a mask or score threshold, PyTomGUI will reload the particle list and apply the filter to the original list. So, to not waste your precious energy only start manually deselecting particles after applying the filters!

When doing manual picking from scratch, PyTomGUI will save a coordinates.txt file (similar to EMAN2). This can be converted from the GUI ('Create Particle List' - tab in Tomographic Reconstruction) or from the command line (see below).

<h3>EMAN2 picking</h3>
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
The script `coords2PL.py` conveniently converts the coordinates
stored in the EMAN2 boxer tool into a PyTom particle list (XML file). In this
script you can also specify the future names of the to-be-generated subtomograms
as well as the respective missing wedges.
<div class="codeFragment">
  <code>
    coords2PL.py -p "particleList" -c "CoordinateFile" -s "MySubtomogramNames" -w "MyWedge"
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

<h3>Particle Picking in Chimera</h3>
In UCSF Chimera positions can be marked in 3D. These coordinates can be stored in a CMM file (effectively an xml file containing coordinates. There is a little conversion script to create a particle list from such a cmm file in av3/tom: <a href="https://bitbucket.org/FridoF/av3/src/master/utils/av3_cmm2particleList.m" av3_cmm2particlelist.m>av3_cmm2particlelist.m</a>.