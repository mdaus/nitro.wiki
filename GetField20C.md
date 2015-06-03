<!--starting page content-->
<div class="page">
<strong>This API is subject to change</strong><br />
<br />
<h4>Getting and manipulating fields in C (2.0) </h4>

<br />
Getting a field as a string:<br />
<br />
<!--start GeSHi-->
<div class="code" style="font-family: monospace;"><span class="coMULTI">/* Get the FHDR (NITF|NSIF)*/</span><br />
<span class="kw4">char</span> fhdr<span class="br0">&#91;</span>NITF_FHDR_SZ + <span class="nu0">1</span><span class="br0">&#93;</span>; <span class="coMULTI">/* Fields are not null-terminated, so add a byte to our array */</span><br />
<br />
<span class="coMULTI">/* Retrieve the data as a string with a null-byte on the end */</span><br />
<span class="kw1">if</span> <span class="br0">&#40;</span>!nitf_Field_get<span class="br0">&#40;</span>fhdr, fhdr_str, NITF_CONV_STRING, NITF_FHDR_SZ + <span class="nu0">1</span>, &amp;error<span class="br0">&#41;</span><span class="br0">&#41;</span><br />
<span class="br0">&#123;</span><br />
&nbsp; &nbsp; nitf_Error_print<span class="br0">&#40;</span>&amp;error, stdout, <span class="st0">&quot;Error occured!&quot;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; exit<span class="br0">&#40;</span>EXIT_FAILURE<span class="br0">&#41;</span>;<br />
<span class="br0">&#125;</span></div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=GetField20C/grabcode" method="post" id="form_61092f4ded">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="GetField20C" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="%2F%2A+Get+the+FHDR+%28NITF%7CNSIF%29%2A%2F%0Achar+fhdr%5BNITF_FHDR_SZ+%2B+1%5D%3B+%2F%2A+Fields+are+not+null-terminated%2C+so+add+a+byte+to+our+array+%2A%2F%0A%0A%2F%2A+Retrieve+the+data+as+a+string+with+a+null-byte+on+the+end+%2A%2F%0Aif+%28%21nitf_Field_get%28fhdr%2C+fhdr_str%2C+NITF_CONV_STRING%2C+NITF_FHDR_SZ+%2B+1%2C+%26error%29%29%0A%7B%0A%09nitf_Error_print%28%26error%2C+stdout%2C+%22Error+occured%21%22%29%3B%0A%09exit%28EXIT_FAILURE%29%3B%0A%7D" /></form>
<br />
<br />
Getting a field as an int:<br />
<br />
<!--start GeSHi-->
<div class="code" style="font-family: monospace;">nitf_Int32 int32;<br />
<br />
<span class="coMULTI">/* Get the header length out as an integer */</span><br />
<span class="kw1">if</span> <span class="br0">&#40;</span>!nitf_Field_get<span class="br0">&#40;</span>hl, &amp;int32, NITF_CONV_INT, <span class="nu0">4</span>, &amp;error<span class="br0">&#41;</span><span class="br0">&#41;</span><br />
<span class="br0">&#123;</span><br />
&nbsp; &nbsp; nitf_Error_print<span class="br0">&#40;</span>&amp;error, stdout, <span class="st0">&quot;Error occured!&quot;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; exit<span class="br0">&#40;</span>EXIT_FAILURE<span class="br0">&#41;</span>;<br />
<span class="br0">&#125;</span></div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=GetField20C/grabcode" method="post" id="form_61092f4ded_1">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="GetField20C" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="nitf_Int32+int32%3B%0A%0A%2F%2A+Get+the+header+length+out+as+an+integer+%2A%2F%0Aif+%28%21nitf_Field_get%28hl%2C+%26int32%2C+NITF_CONV_INT%2C+4%2C+%26error%29%29%0A%7B%0A%09nitf_Error_print%28%26error%2C+stdout%2C+%22Error+occured%21%22%29%3B%0A%09exit%28EXIT_FAILURE%29%3B%0A%7D" /></form>
<br />
<br />
Getting a field as a real:<br />
<br />
<!--start GeSHi-->
<div class="code" style="font-family: monospace;"><span class="coMULTI">/* Get this field as a double */</span><br />
<span class="kw1">if</span> <span class="br0">&#40;</span>!nitf_Field_get<span class="br0">&#40;</span>realField, &amp;doubleData, NITF_CONV_REAL, <span class="kw4">sizeof</span><span class="br0">&#40;</span><span class="kw4">double</span><span class="br0">&#41;</span>, &amp;error<span class="br0">&#41;</span><span class="br0">&#41;</span><br />
<span class="br0">&#123;</span><br />
&nbsp; &nbsp; nitf_Error_print<span class="br0">&#40;</span>&amp;error, stdout, <span class="st0">&quot;Error occured!&quot;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; exit<span class="br0">&#40;</span>EXIT_FAILURE<span class="br0">&#41;</span>;<br />
<span class="br0">&#125;</span><br />
<br />
<span class="coMULTI">/* Now get the same data as a float */</span><br />
<span class="kw1">if</span> <span class="br0">&#40;</span>!nitf_Field_get<span class="br0">&#40;</span>realField, &amp;floatData, NITF_CONV_REAL, <span class="kw4">sizeof</span><span class="br0">&#40;</span><span class="kw4">float</span><span class="br0">&#41;</span>, &amp;error<span class="br0">&#41;</span><span class="br0">&#41;</span><br />
<span class="br0">&#123;</span><br />
&nbsp; &nbsp; nitf_Error_print<span class="br0">&#40;</span>&amp;error, stdout, <span class="st0">&quot;Error occured!&quot;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; exit<span class="br0">&#40;</span>EXIT_FAILURE<span class="br0">&#41;</span>;<br />
<span class="br0">&#125;</span></div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=GetField20C/grabcode" method="post" id="form_61092f4ded_2">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="GetField20C" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="%2F%2A+Get+this+field+as+a+double+%2A%2F%0Aif+%28%21nitf_Field_get%28realField%2C+%26doubleData%2C+NITF_CONV_REAL%2C+sizeof%28double%29%2C+%26error%29%29%0A%7B%0A%09nitf_Error_print%28%26error%2C+stdout%2C+%22Error+occured%21%22%29%3B%0A%09exit%28EXIT_FAILURE%29%3B%0A%7D%0A%0A%2F%2A+Now+get+the+same+data+as+a+float+%2A%2F%0Aif+%28%21nitf_Field_get%28realField%2C+%26floatData%2C+NITF_CONV_REAL%2C+sizeof%28float%29%2C+%26error%29%29%0A%7B%0A%09nitf_Error_print%28%26error%2C+stdout%2C+%22Error+occured%21%22%29%3B%0A%09exit%28EXIT_FAILURE%29%3B%0A%7D" /></form>
<br />
<br />
<strong>Finding a field in a TRE</strong><br />
<br />
<em>You can see a full example of finding a TRE in test_find_field.c in the test cases</em><br />
<br />
The API in 2.0 prefers that you find your values in the TRE, rather than pulling them out of the model directly (you can still use the hash to get fields by name, as in the <a href="http://nitro-nitf.sourceforge.net/wikka.php?wakka=GetField15C">1.5 snippet</a>, though).<br />
<br />
Finding is especially useful when using XML, since you should<br />
be able to use XPath expressions as arguments to this function.  If you are using legacy TREs, you may be able to get away with direct hash access<br />
<br />
<!--start GeSHi-->
<div class="code" style="font-family: monospace;">nitf_Pair* pair;<br />
nitf_Field* field;<br />
<span class="kw4">int</span> value;<br />
nitf_List* found = nitf_TRE_find<span class="br0">&#40;</span>tre, <span class="st0">&quot;NUMPTS[0]&quot;</span>, &amp;error<span class="br0">&#41;</span>;<br />
<span class="kw1">if</span> <span class="br0">&#40;</span>!found<span class="br0">&#41;</span><br />
<span class="br0">&#123;</span><br />
&nbsp; &nbsp; <span class="coMULTI">/*... Handle not found case... */</span><br />
<span class="br0">&#125;</span><br />
<br />
<span class="kw1">if</span> <span class="br0">&#40;</span>nitf_List_size<span class="br0">&#40;</span>found<span class="br0">&#41;</span> != <span class="nu0">1</span><span class="br0">&#41;</span><br />
<span class="br0">&#123;</span><br />
&nbsp; &nbsp; <span class="coMULTI">/*... Handle unexpected size case... */</span><br />
<span class="br0">&#125;</span><br />
inst = nitf_List_begin<span class="br0">&#40;</span>found<span class="br0">&#41;</span>;<br />
pair = nitf_ListIterator_get<span class="br0">&#40;</span>&amp;inst<span class="br0">&#41;</span>; &nbsp; &nbsp; &nbsp; &nbsp;<br />
field = <span class="br0">&#40;</span>nitf_Field*<span class="br0">&#41;</span>pair-&gt;data;<br />
<br />
<span class="coMULTI">/* Get the header length out as an integer */</span><br />
<span class="kw1">if</span> <span class="br0">&#40;</span>!nitf_Field_get<span class="br0">&#40;</span>field, &amp;value, NITF_CONV_INT, <span class="kw4">sizeof</span><span class="br0">&#40;</span><span class="kw4">int</span><span class="br0">&#41;</span>, &amp;error<span class="br0">&#41;</span><span class="br0">&#41;</span><br />
<span class="br0">&#123;</span><br />
&nbsp; &nbsp; <span class="coMULTI">/* Handle retrieval error */</span><br />
<span class="br0">&#125;</span></div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=GetField20C/grabcode" method="post" id="form_61092f4ded_3">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="GetField20C" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="nitf_Pair%2A+pair%3B%0Anitf_Field%2A+field%3B%0Aint+value%3B%0Anitf_List%2A+found+%3D+nitf_TRE_find%28tre%2C+%22NUMPTS%5B0%5D%22%2C+%26error%29%3B%0Aif+%28%21found%29%0A%7B%0A%09%2F%2A...+Handle+not+found+case...+%2A%2F%0A%7D%0A%0Aif+%28nitf_List_size%28found%29+%21%3D+1%29%0A%7B%0A%09%2F%2A...+Handle+unexpected+size+case...+%2A%2F%0A%7D%0Ainst+%3D+nitf_List_begin%28found%29%3B%0Apair+%3D+nitf_ListIterator_get%28%26inst%29%3B++++++++%0Afield+%3D+%28nitf_Field%2A%29pair-%3Edata%3B%0A%0A%2F%2A+Get+the+header+length+out+as+an+integer+%2A%2F%0Aif+%28%21nitf_Field_get%28field%2C+%26value%2C+NITF_CONV_INT%2C+sizeof%28int%29%2C+%26error%29%29%0A%7B%0A%09%2F%2A+Handle+retrieval+error+%2A%2F%0A%7D" /></form>

</div>
