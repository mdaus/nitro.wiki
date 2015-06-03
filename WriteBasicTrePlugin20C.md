<div class="page">
<strong>This API is subject to change</strong><br />
<h4>Writing a basic TRE</h4>

<br />
<em>For 2.0, we have simplified the parsing description structures, making it easier to create a TRE plug-in</em><br />
TRE parsing, in the NITRO library, is done using plug-ins.  This allows us the same extensibility provided to the NITF specification itself.  When we have a plug-in that can read a TRE, we use it.  When we can't we use a special <a class="missingpage" href="http://nitro-nitf.sourceforge.net/wikka.php?wakka=DefaultTREDef/edit" title="Create this page">default handler</a>.<br />
 <br />
Our library was designed to support all types of TREs, but to make it especially easy to handle typical, straight-forward TREs.  In most cases, plug-in writers don't have to write any actually "code" -- they can get away with simply declaring a parsing description as an array of TREDescription objects, followed by a special macro that declares that this code is a plug-in (the macro does a whole lot of work for us).  First, we need to have a plug-in in a separate C file:<br />
<br />
<!--start GeSHi-->
<div class="code" style="font-family: monospace;"><span class="coMULTI">/*<br />
&nbsp;* &nbsp;MYTREA.c - demonstrate creation of a TRE handler for a made up TRE.<br />
&nbsp;*/</span><br />
<span class="co2">#include &lt;import/nitf.h&gt;</span><br />
<br />
<span class="kw4">static</span> nitf_TREDescription description<span class="br0">&#91;</span><span class="br0">&#93;</span> = <span class="br0">&#123;</span><br />
&nbsp; &nbsp; <span class="br0">&#123;</span> NITF_BCS_A, <span class="nu0">32</span>, <span class="st0">&quot;Creator Name&quot;</span>, <span class="st0">&quot;CREATOR&quot;</span> <span class="br0">&#125;</span>,<br />
&nbsp; &nbsp; <span class="br0">&#123;</span> NITF_BCS_N, <span class="nu0">4</span>, <span class="st0">&quot;Num Contributors&quot;</span>, <span class="st0">&quot;NCONTRIB&quot;</span> <span class="br0">&#125;</span>,<br />
&nbsp; &nbsp; <span class="br0">&#123;</span> NITF_LOOP, <span class="nu0">0</span>, <span class="kw2">NULL</span>, <span class="st0">&quot;NCONTRIB&quot;</span> <span class="br0">&#125;</span>, <span class="coMULTI">/* Want to loop NCONTRIB times */</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="br0">&#123;</span> NITF_BCS_A, <span class="nu0">32</span>, <span class="st0">&quot;Contributor Name&quot;</span>, <span class="st0">&quot;CONTRIBUTOR&quot;</span> <span class="br0">&#125;</span>,<br />
&nbsp; &nbsp; <span class="br0">&#123;</span> NITF_ENDLOOP, <span class="nu0">0</span>, <span class="kw2">NULL</span>, <span class="kw2">NULL</span><span class="br0">&#125;</span>,<br />
&nbsp; &nbsp; <span class="br0">&#123;</span>NITF_END, <span class="nu0">0</span>, <span class="kw2">NULL</span>, <span class="kw2">NULL</span><span class="br0">&#125;</span><br />
<span class="br0">&#125;</span><br />
<br />
<span class="coMULTI">/*<br />
&nbsp;* When we want to retrieve this data from our application, we need to get the TREs field named<br />
&nbsp;* CONTRIBUTOR[0], CONTRIBUTOR[1], ..., CONTRIBUTOR[ncontrib-1]<br />
&nbsp;*/</span><br />
<br />
<span class="coMULTI">/* Expose this plugin */</span><br />
NITF_DECLARE_SINGLE_PLUGIN<span class="br0">&#40;</span>MYTREA, description<span class="br0">&#41;</span></div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=WriteBasicTrePlugin20C/grabcode" method="post" id="form_61092f4ded">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="WriteBasicTrePlugin20C" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="%2F%2A%0A+%2A++MYTREA.c+-+demonstrate+creation+of+a+TRE+handler+for+a+made+up+TRE.%0A+%2A%2F%0A%23include+%3Cimport%2Fnitf.h%3E%0A%0Astatic+nitf_TREDescription+description%5B%5D+%3D+%7B%0A%09%7B+NITF_BCS_A%2C+32%2C+%22Creator+Name%22%2C+%22CREATOR%22+%7D%2C%0A%09%7B+NITF_BCS_N%2C+4%2C+%22Num+Contributors%22%2C+%22NCONTRIB%22+%7D%2C%0A%09%7B+NITF_LOOP%2C+0%2C+NULL%2C+%22NCONTRIB%22+%7D%2C+%2F%2A+Want+to+loop+NCONTRIB+times+%2A%2F%0A%09%09%7B+NITF_BCS_A%2C+32%2C+%22Contributor+Name%22%2C+%22CONTRIBUTOR%22+%7D%2C%0A%09%7B+NITF_ENDLOOP%2C+0%2C+NULL%2C+NULL%7D%2C%0A%09%7BNITF_END%2C+0%2C+NULL%2C+NULL%7D%0A%7D%0A%0A%2F%2A%0A+%2A+When+we+want+to+retrieve+this+data+from+our+application%2C+we+need+to+get+the+TREs+field+named%0A+%2A+CONTRIBUTOR%5B0%5D%2C+CONTRIBUTOR%5B1%5D%2C+...%2C+CONTRIBUTOR%5Bncontrib-1%5D%0A+%2A%2F%0A%0A%2F%2A+Expose+this+plugin+%2A%2F%0ANITF_DECLARE_SINGLE_PLUGIN%28MYTREA%2C+description%29" /></form>
<br />
<br />
The 2.0 release can support much more complicated plug-ins than the 1.5 version, since it was re-abstracted to use a TRE interface table.  The 1.5 methodologies are still supported (as seen above), but custom plug-ins can be written to support just about anything.  For more information on advanced TRE processing for 2.0, check out our <a href="http://nitro-nitf.sourceforge.net/wikka.php?wakka=WriteAdvTrePlugin20C">advanced TRE snippet</a>.<br />
<br />
For more examples of simpple plug-ins, check out the shared section of our library.  There are many examples that illustrate the syntax allowed in the TREDescription structures.<br />

</div>
