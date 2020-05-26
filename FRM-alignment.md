## Fast Rotational Matching alignment
<h3 id="General">Overview</h3>
This approach achieves basically the same task as stated <a href="alignment.html">here</a>, but much faster and more accurate. Some other functionalities are also included, such as resolution determination according to gold-standard FSC and CTF correction using Wiener filter.

This is by no means a comprehensive document about the mathematical details. For that, please refer to the paper: <a href="http://www.sciencedirect.com/science/article/pii/S1047847713000737">Fast and accurate reference-free alignment of subtomograms, Y. Chen et al., JSB 2013.</a>

If you are a advanced user and for some reason you want to integrate this fast algorithm into your own software, it is also possible and quite straight forward. Check out the underlying library <strong>SH Alignment</strong> <a href="http://bitbucket.org/kkhust/sh_alignment">here</a> (written in C and Python) and follow the instruction described <a href="#Library">below</a>.

<h3>Script description</h3>
Here we assume you already have the subtomograms to be aligned, either by template matching or any other means. What matters here is the subtomograms on disk and the corresponding particle list file describing all the relevant information (please check <a href="genParticleList.html">here</a> if you already have the subtomograms and want to generate the particle list).

Depending on the purpose, there are four scripts that could be used for the alignment, which are all contained in the module <code>pytom.frm</code>. They can be classified into two <a href="#Table">categories</a>: with-/without gold standard, with-/without Wiener filtering. You should choose one that fits to your problem. The ways to use all these scripts are similar and they are described below.
<table border="1">
        <tr>
            <th></th>
            <th>Non gold standard</th>
            <th>Gold standard</th>
        </tr>
        <tr>
            <th>Non Wiener filter</th>
            <td>FRMAlignment.py</td>
            <td>GFRMAlignment.py</td>
        </tr>
        <tr>
            <th>Wiener filter</th>
            <td>WienerFilterAlignment.py</td>
            <td>GWienerFilterAlignment.py</td>
        </tr>
        <a name="Table"><caption>Script names and functionalities</caption></a>
</table>

