<ol>
  <li> [[Subtomogram reconstruction]] </li>
  <li> [[Average subtomograms]]</li>
</ol>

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