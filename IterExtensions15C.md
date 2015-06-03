<div class="page">
Removing a TRE without using an iterator:<br />
<br />
<!--start GeSHi-->
<div class="code" style="font-family: monospace;"><span class="kw1">if</span> <span class="br0">&#40;</span> nitf_Extensions_exists<span class="br0">&#40;</span> ext, TRE_NAME <span class="br0">&#41;</span> <span class="br0">&#41;</span><br />
<span class="br0">&#123;</span><br />
&nbsp; &nbsp; nitf_Extensions_removeTREsByName<span class="br0">&#40;</span>ext, TRE_NAME<span class="br0">&#41;</span>;<br />
<span class="br0">&#125;</span></div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=IterExtensions15C/grabcode" method="post" id="form_61092f4ded">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="IterExtensions15C" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="if+%28+nitf_Extensions_exists%28+ext%2C+TRE_NAME+%29+%29%0A%7B%0A%09nitf_Extensions_removeTREsByName%28ext%2C+TRE_NAME%29%3B%0A%7D" /></form>
<br />
<br />
Walking through an Extensions segment and removing (and re-inserting a TRE)<br />
<br />
<!--start GeSHi-->
<div class="code" style="font-family: monospace;">extIter = nitf_Extensions_begin<span class="br0">&#40;</span>ext<span class="br0">&#41;</span>;<br />
endIter = nitf_Extensions_end<span class="br0">&#40;</span>ext<span class="br0">&#41;</span>;<br />
<br />
<span class="kw1">while</span> <span class="br0">&#40;</span>nitf_ExtensionsIterator_notEqualTo<span class="br0">&#40;</span>&amp;extIter, &amp;endIter<span class="br0">&#41;</span> <span class="br0">&#41;</span><br />
<span class="br0">&#123;</span><br />
&nbsp; &nbsp; nitf_TRE* tre = nitf_ExtensionsIterator_get<span class="br0">&#40;</span>&amp;extIter<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="kw1">if</span> <span class="br0">&#40;</span> strcmp<span class="br0">&#40;</span> tre-&gt;tag, TRE_NAME<span class="br0">&#41;</span> == <span class="nu0">0</span> <span class="br0">&#41;</span><br />
&nbsp; &nbsp; <span class="br0">&#123;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<span class="kw1">if</span> <span class="br0">&#40;</span> <span class="br0">&#40;</span>tre = nitf_Extensions_remove<span class="br0">&#40;</span>ext, &amp;extIter, &amp;lerror<span class="br0">&#41;</span><span class="br0">&#41;</span> == <span class="kw2">NULL</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<span class="br0">&#123;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; nitf_Error_print<span class="br0">&#40;</span>&amp;lerror, stdout, <span class="st0">&quot;Couldnt blow away %s!<span class="es0">\n</span>&quot;</span>, tre-&gt;tag<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="kw1">goto</span> CATCH_ERROR;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<span class="br0">&#125;</span><br />
<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<span class="kw1">if</span> <span class="br0">&#40;</span>! nitf_Extensions_insert<span class="br0">&#40;</span>ext, &amp;extIter, tre, &amp;lerror<span class="br0">&#41;</span> <span class="br0">&#41;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<span class="br0">&#123;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; nitf_Error_print<span class="br0">&#40;</span>&amp;lerror, stdout, <span class="st0">&quot;Couldnt insert %s<span class="es0">\n</span>&quot;</span>, tre-&gt;tag<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="kw1">goto</span> CATCH_ERROR; &nbsp;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<span class="br0">&#125;</span><br />
<br />
&nbsp; &nbsp; <span class="br0">&#125;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <br />
&nbsp; &nbsp; nitf_ExtensionsIterator_increment<span class="br0">&#40;</span>&amp;extIter<span class="br0">&#41;</span>;<br />
<span class="br0">&#125;</span></div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=IterExtensions15C/grabcode" method="post" id="form_61092f4ded_1">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="IterExtensions15C" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="extIter+%3D+nitf_Extensions_begin%28ext%29%3B%0AendIter+%3D+nitf_Extensions_end%28ext%29%3B%0A%0Awhile+%28nitf_ExtensionsIterator_notEqualTo%28%26extIter%2C+%26endIter%29+%29%0A%7B%0A%09nitf_TRE%2A+tre+%3D+nitf_ExtensionsIterator_get%28%26extIter%29%3B%0A%09if+%28+strcmp%28+tre-%3Etag%2C+TRE_NAME%29+%3D%3D+0+%29%0A%09%7B%0A%09%09+if+%28+%28tre+%3D+nitf_Extensions_remove%28ext%2C+%26extIter%2C+%26lerror%29%29+%3D%3D+NULL%29%0A%09%09+%7B%0A%09%09%09++nitf_Error_print%28%26lerror%2C+stdout%2C+%22Couldnt+blow+away+%25s%21%5Cn%22%2C+tre-%3Etag%29%3B%0A%09%09%09++goto+CATCH_ERROR%3B%0A%09%09+%7D%0A%0A%09%09+if+%28%21+nitf_Extensions_insert%28ext%2C+%26extIter%2C+tre%2C+%26lerror%29+%29%0A%09%09+%7B%0A%09%09%09++nitf_Error_print%28%26lerror%2C+stdout%2C+%22Couldnt+insert+%25s%5Cn%22%2C+tre-%3Etag%29%3B%0A%09%09%09++goto+CATCH_ERROR%3B++%0A%09%09%09++%0A%09%09+%7D%0A%0A%09%7D%0A%09%09%09%09%0A%09nitf_ExtensionsIterator_increment%28%26extIter%29%3B%0A%7D" /></form>
<br />

</div>
