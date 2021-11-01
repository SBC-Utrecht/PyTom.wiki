<h2>Interfacing PyTom and Relion</h2>
<h3 id="General">Converting particle lists</h3>
PyTom's stores the information of the orientation, shift and pick-position of subtomograms in xml-based files called particle lists. Particle lists can easily be converted to relion star files using one of the following commands.

1) if you have a folder with xml files:
<code>
<pre>
convert.py -d [/PATH/TO/FOLDER] --outname [OUTNAME.star] -o star --pixelSize [PIXELSIZE] --binPyTom [BINNING_FACTOR_PYTOM_SUBTOMOS] --binWarpM [BINNING_FACTOR_WARPM]
</pre>
</code>
 
2) if you have a single file:
<code>
<pre>
convert.py -f [PATH/TO/PARTICLE_LIST.XML] --outname [OUTNAME.star] -o star --pixelSize [PIXELSIZE] --binPyTom [BINNING_FACTOR_PYTOM_SUBTOMOS] --binWarpM [BINNING_FACTOR_WARPM]
</pre>
</code>

If you would want to convert relion star files to PyTom particle lists:

<code>
<pre>
convert.py -f [PATH/TO/STARFILE] --outname [OUTNAME.XML] -o xml --pixelSize [PIXELSIZE] --binPyTom [BINNING_FACTOR_PYTOM_SUBTOMOS] --binWarpM [BINNING_FACTOR_WARPM]
</pre>
</code>

