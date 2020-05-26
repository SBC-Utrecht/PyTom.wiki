<h2>Particle Picking</h2>
<h3>Overview</h3>
* [[Template Matching]]
* [[Manual Picking]]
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