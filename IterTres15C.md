<div class="code" style="font-family: monospace;">nitf_HashTableIterator it = nitf_HashTable_begin<span class="br0">&#40;</span>tre-&gt;hash<span class="br0">&#41;</span>;<br />
nitf_HashTableIterator end = nitf_HashTable_end<span class="br0">&#40;</span>tre-&gt;hash<span class="br0">&#41;</span>;<br />
<br />
<span class="kw1">while</span> <span class="br0">&#40;</span>nitf_HashTableIterator_notEqualTo<span class="br0">&#40;</span>&amp;it, &amp;end<span class="br0">&#41;</span><span class="br0">&#41;</span><br />
<span class="br0">&#123;</span><br />
&nbsp; &nbsp; nitf_Pair* pair = nitf_HashTableIterator_get<span class="br0">&#40;</span>&amp;it<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; nitf_Field* f = <span class="br0">&#40;</span>nitf_Field*<span class="br0">&#41;</span>pair-&gt;data;<br />
&nbsp; &nbsp; nitf_Field_print<span class="br0">&#40;</span>f<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; nitf_HashTableIterator_increment<span class="br0">&#40;</span>&amp;it<span class="br0">&#41;</span>;<br />
<span class="br0">&#125;</span></div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=IterTres15C/grabcode" method="post" id="form_61092f4ded">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="IterTres15C" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="nitf_HashTableIterator+it+%3D+nitf_HashTable_begin%28tre-%3Ehash%29%3B%0Anitf_HashTableIterator+end+%3D+nitf_HashTable_end%28tre-%3Ehash%29%3B%0A%0Awhile+%28nitf_HashTableIterator_notEqualTo%28%26it%2C+%26end%29%29%0A%7B%0A%09nitf_Pair%2A+pair+%3D+nitf_HashTableIterator_get%28%26it%29%3B%0A%09nitf_Field%2A+f+%3D+%28nitf_Field%2A%29pair-%3Edata%3B%0A%09nitf_Field_print%28f%29%3B%0A%09nitf_HashTableIterator_increment%28%26it%29%3B%0A%7D" /></form>
<br />
<br />
The second method of TRE traversal is to use the foreach() function:<br />
<br />
<!--start GeSHi-->
<div class="code" style="font-family: monospace;"><span class="coMULTI">/*<br />
int doSomething(nitf_HashTable* ht, nitf_Pair* pair, NITF_DATA* userData, nitf_Error* error)<br />
{<br />
&nbsp; &nbsp; nitf_Field* f = (nitf_Field*)pair-&gt;data;<br />
&nbsp; &nbsp; nitf_Field_print(f);<br />
}<br />
*/</span><br />
...<br />
<span class="me1">nitf_HashTable_foreach</span><span class="br0">&#40;</span>tre-&gt;hash, <span class="br0">&#40;</span>NITF_HASH_FUNCTOR<span class="br0">&#41;</span>doSomething, <span class="kw2">NULL</span>, &amp;error<span class="br0">&#41;</span>;</div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=IterTres15C/grabcode" method="post" id="form_61092f4ded_1">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="IterTres15C" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="%2F%2A%0Aint+doSomething%28nitf_HashTable%2A+ht%2C+nitf_Pair%2A+pair%2C+NITF_DATA%2A+userData%2C+nitf_Error%2A+error%29%0A%7B%0A%09nitf_Field%2A+f+%3D+%28nitf_Field%2A%29pair-%3Edata%3B%0A%09nitf_Field_print%28f%29%3B%0A%7D%0A%2A%2F%0A...%0Anitf_HashTable_foreach%28tre-%3Ehash%2C+%28NITF_HASH_FUNCTOR%29doSomething%2C+NULL%2C+%26error%29%3B" /></form>
<br />
<br />
The third, most intrusive method, does return the TRE fields in order.  It is very different from the <a href="http://nitro-nitf.sourceforge.net/wikka.php?wakka=IterTres20C">2.0 API</a>.  <em>You should never attempt to use this API when using version 2.0 of the library!</em><br />
<br />
<!--start GeSHi-->
<div class="code" style="font-family: monospace;">nitf_Pair* pair;<br />
nitf_TRECursor cursor;<br />
<span class="kw4">int</span> status = NITF_SUCCESS;<br />
cursor = nitf_TRE_begin<span class="br0">&#40;</span>tre<span class="br0">&#41;</span>;<br />
<br />
<span class="kw1">while</span> <span class="br0">&#40;</span>!nitf_TRE_isDone<span class="br0">&#40;</span>&amp;cursor, error<span class="br0">&#41;</span> &amp;&amp; <span class="br0">&#40;</span>status == NITF_SUCCESS<span class="br0">&#41;</span><span class="br0">&#41;</span><br />
<span class="br0">&#123;</span><br />
&nbsp; &nbsp; <span class="kw1">if</span> <span class="br0">&#40;</span><span class="br0">&#40;</span>status = nitf_TRE_iterate<span class="br0">&#40;</span>&amp;cursor, error<span class="br0">&#41;</span><span class="br0">&#41;</span> == NITF_SUCCESS<span class="br0">&#41;</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; <span class="br0">&#123;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; pair = nitf_HashTable_find<span class="br0">&#40;</span>tre-&gt;hash, cursor.<span class="me1">tag_str</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="kw1">if</span> <span class="br0">&#40;</span>!pair<span class="br0">&#41;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="br0">&#123;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="coMULTI">/* Handle no field found */</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="br0">&#125;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="kw1">else</span> <br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="br0">&#123;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;nitf_Field* f = <span class="br0">&#40;</span>nitf_Field*<span class="br0">&#41;</span>pair-&gt;data;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;nitf_Field_print<span class="br0">&#40;</span>f<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="br0">&#125;</span><br />
&nbsp; &nbsp; <span class="br0">&#125;</span><br />
<br />
<span class="br0">&#125;</span></div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=IterTres15C/grabcode" method="post" id="form_61092f4ded_2">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="IterTres15C" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="nitf_Pair%2A+pair%3B%0Anitf_TRECursor+cursor%3B%0Aint+status+%3D+NITF_SUCCESS%3B%0Acursor+%3D+nitf_TRE_begin%28tre%29%3B%0A%0Awhile+%28%21nitf_TRE_isDone%28%26cursor%2C+error%29+%26%26+%28status+%3D%3D+NITF_SUCCESS%29%29%0A%7B%0A%09if+%28%28status+%3D+nitf_TRE_iterate%28%26cursor%2C+error%29%29+%3D%3D+NITF_SUCCESS%29%29%0A%09%7B%0A%09%09pair+%3D+nitf_HashTable_find%28tre-%3Ehash%2C+cursor.tag_str%29%3B%0A%09%09if+%28%21pair%29%0A%09%09%7B%0A%09%09%09%2F%2A+Handle+no+field+found+%2A%2F%0A%09%09%7D%0A%09%09else+%0A%09%09%7B%0A%09%09%09+nitf_Field%2A+f+%3D+%28nitf_Field%2A%29pair-%3Edata%3B%0A%09%09%09+nitf_Field_print%28f%29%3B%0A%09%09%7D%0A%09%7D%0A%0A%7D" /></form>
<br />
<br />
If you just want to dump the contents of the TRE, you can use the print() method:<br />
<br />
<br />
<!--start GeSHi-->
<div class="code" style="font-family: monospace;"> <span class="kw1">if</span> <span class="br0">&#40;</span>!nitf_TRE_print<span class="br0">&#40;</span>tre, &amp;error<span class="br0">&#41;</span><span class="br0">&#41;</span><br />
<span class="br0">&#123;</span><br />
&nbsp; &nbsp; <span class="coMULTI">/* Handle error */</span><br />
<span class="br0">&#125;</span></div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=IterTres15C/grabcode" method="post" id="form_61092f4ded_3">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="IterTres15C" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="+if+%28%21nitf_TRE_print%28tre%2C+%26error%29%29%0A%7B%0A%09%2F%2A+Handle+error+%2A%2F%0A%7D" /></form>
</div>
