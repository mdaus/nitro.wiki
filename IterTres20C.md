<div class="page">
<strong>This API is subject to change</strong><br />
<h4>Iterating Tagged Record Extension (2.0)</h4>

<br />
Though the model is still accessible using the <a href="https://github.com/mdaus/nitro/wiki/HashTableDef">HashTable</a> functions, the only recommended traversal mechanism is to use the <a class="missingpage" href="http://nitro-nitf.sourceforge.net/wikka.php?wakka=TREEnumeratorDef/edit" title="Create this page">TREEnumerators</a>.  These provide the data fields back in order for legacy TREs, the same as the cursor does in our <a href="http://nitro-nitf.sourceforge.net/wikka.php?wakka=IterTres15C">1.5 example</a>.  In fact it uses the cursor underneath, but it hides that from you.  This allows us to handle non-linear data such as XML where the ordering is not preserved in the hash model, but in the user data for that TRE.  <strong>The bottom line:</strong> use the <a class="missingpage" href="http://nitro-nitf.sourceforge.net/wikka.php?wakka=TREEnumeratorDef/edit" title="Create this page">TREEnumerator</a>, that's what its there for.<br />
<br />
<!--start GeSHi-->
<div class="code" style="font-family: monospace;">nitf_TREEnumerator* it;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<br />
<span class="kw1">for</span> <span class="br0">&#40;</span>it = nitf_TRE_begin<span class="br0">&#40;</span>tre, error<span class="br0">&#41;</span>; it != <span class="kw2">NULL</span>; it-&gt;next<span class="br0">&#40;</span>&amp;it, error<span class="br0">&#41;</span> <span class="br0">&#41;</span><br />
<span class="br0">&#123;</span><br />
&nbsp; &nbsp; nitf_Pair* fieldPair;<br />
&nbsp; &nbsp; fieldPair = it-&gt;get<span class="br0">&#40;</span>it, error<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <a href="http://www.opengroup.org/onlinepubs/009695399/functions/printf.html"><span class="kw3">printf</span></a><span class="br0">&#40;</span><span class="st0">&quot;%s = [&quot;</span>, fieldPair-&gt;key<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; nitf_Field_print<span class="br0">&#40;</span><span class="br0">&#40;</span>nitf_Field *<span class="br0">&#41;</span> fieldPair-&gt;data<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <a href="http://www.opengroup.org/onlinepubs/009695399/functions/printf.html"><span class="kw3">printf</span></a><span class="br0">&#40;</span><span class="st0">&quot;]<span class="es0">\n</span>&quot;</span><span class="br0">&#41;</span>;<br />
<span class="br0">&#125;</span></div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=IterTres20C/grabcode" method="post" id="form_61092f4ded">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="IterTres20C" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="nitf_TREEnumerator%2A+it%3B%0A%09%09%09%09%09%09%09+++%0Afor+%28it+%3D+nitf_TRE_begin%28tre%2C+error%29%3B+it+%21%3D+NULL%3B+it-%3Enext%28%26it%2C+error%29+%29%0A%7B%0A%09nitf_Pair%2A+fieldPair%3B%0A%09fieldPair+%3D+it-%3Eget%28it%2C+error%29%3B%0A%09printf%28%22%25s+%3D+%5B%22%2C+fieldPair-%3Ekey%29%3B%0A%09nitf_Field_print%28%28nitf_Field+%2A%29+fieldPair-%3Edata%29%3B%0A%09printf%28%22%5D%5Cn%22%29%3B%0A%7D" /></form>
<br />

</div>
