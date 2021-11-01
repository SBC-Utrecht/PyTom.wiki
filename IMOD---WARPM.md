<h2>Interfacing PyTom and IMOD/WARPM</h2>
<h3 id="Interfacing">Creating Tomograms</h3>
In order to use PyTom and IMOD results interchangeably one has to be able to import/export the alignment parameters and the assiociated files that are used by either algorithm.

In order to import IMOD alignment results into pytom we need to combine two IMOD results files.
1. taSolution.log
2. align.xf

By using the following command PyTom can generate an alignmentResults.txt file, based on the results of IMOD. This file can be used during (sub)tomogram reconstruction. It is very important that this file is stored into the folder where your sorted tilt images are stored, or if you want to use it for subtomogram reconstruction, it has to be in the alignment results folder.

<code>
<pre>
convert.py -f [taSolutions.log] -t [FOLDER_WITH_SORTED_TILTIMAGES] -o txt --imod_shifts [align.xf]
</pre>
</code>

The GUI can also help you in this conversion.
