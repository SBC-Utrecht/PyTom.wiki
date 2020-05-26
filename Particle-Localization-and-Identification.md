PyTom: Localize Macromolecules by template
                matching
        <h2 id="General">
                Overview
        </h2>
        <p align="justify">Features in a tomogram that resemble a
                structural 'template' can be localized in an automated fashion using
                'template matching'. In this approach a 3D template is correlated
                with a given tomogram. In this procedure the different possible
                rotations and translations are sampled exhaustively using the
                algorithm described in <i>F&ouml;rster et al, Meth. Enzymol. 483:215-43 (2010)</i>.
</p>

<h2 id="General">
                Tutorial files
</h2>
        <p align="justify">
        You will find sample localization scripts in the tutorial repository in the <code>RibosFromLysate/localization</code> directory.
        It contains symbolic file-links to the <code>tomogram</code>, <code>reference</code> and <code>mask</code> + a <code>submit</code> example.
        The referenced tomogram must be <a href='reconstructTomograms.html'>reconstructed<a/> first because it is too big for download!
        Please note that the submit file starting the localization is specifically designed for our cluster. 
        You will find a more generic <code>openmpi</code> command in the following paragraphs. 
        Scripts for determining potential macromolecules (<code>extract.sh</code>) and to fit a Gaussian 
        into the score histogram get an estimate of the number of macromolecules (<code>plotFit.sh</code>) are available,too. 
        Do not hesitate to modify the scripts after you processed them at least once. 
        You can always fall back to the original script by typing 
        <div class="codeFragment">
                <code>
        git checkout -- TheFileYouChanged
        </code>
    </div>
    </p>
<h2 id="practical">
                Detect putative particles using
                <code>localization.py</code>
        </h2>
        <p align="justify">
                The script
                <code>bin/localization.py</code>
                allows computing the constrained local correlation of a tomogram and
                a reference in a local area described by a mask. The script supports
                MPI, which allows running the script on large computer clusters.
                Here is a call of the script:
        </p>
        <div class="codeFragment">
                <code>
                        mpirun --hostfile "pathToYourHostfile" -c "numberOfCPUs" pytom localization.py job.xml 2 2 2
                </code>
        </div>
        <p align="justify">
                The last 2 2 2 specify that the tomogram will be split into
                <code>2</code>
                parts along
                <code>x,y,z</code>
                dimension. =>
                <code>8</code>
                subcubes are distributed during localization and merged when
                finished.This splitting of the volume does not change the
                results. However, please keep in mind that splitting a tomogram along either one dimension resulting in a volume size smaller than the reference size will fail! All parameters that influence the result are specified in the XML file
                <code>job.xml</code>
                . In detail, the XML file specifies:
        </p>
