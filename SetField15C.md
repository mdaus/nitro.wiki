<div class="page">
<h4>Setting fields using the C API (1.5) </h4>

<br />
You can set a field as raw data, or as a specialized type.<br />
<br />
<strong>Raw Data</strong><br />
<br />
<!--start GeSHi-->
<div class="code" style="font-family: monospace;">nitf_Int32 int32 = <span class="nu0">16801</span>;<br />
<br />
<span class="coMULTI">/* Setting the BCS-A file header as raw data */</span><br />
<span class="coMULTI">/* If the size is greater than the field width, truncation occurs */</span><br />
nitf_Field_setRawData<span class="br0">&#40;</span>fhdr, <span class="st0">&quot;NITF&quot;</span>, <span class="nu0">4</span>, &amp;error<span class="br0">&#41;</span>;<br />
<br />
<span class="coMULTI">/* Setting a BCS-BINARY field with size 4 */</span><br />
nitf_Field_setRawData<span class="br0">&#40;</span>ubin, &amp;int32, <span class="nu0">4</span>, &amp;error<span class="br0">&#41;</span>;</div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=SetField15C/grabcode" method="post" id="form_61092f4ded">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="SetField15C" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="nitf_Int32+int32+%3D+16801%3B%0A%0A%2F%2A+Setting+the+BCS-A+file+header+as+raw+data+%2A%2F%0A%2F%2A+If+the+size+is+greater+than+the+field+width%2C+truncation+occurs+%2A%2F%0Anitf_Field_setRawData%28fhdr%2C+%22NITF%22%2C+4%2C+%26error%29%3B%0A%0A%2F%2A+Setting+a+BCS-BINARY+field+with+size+4+%2A%2F%0Anitf_Field_setRawData%28ubin%2C+%26int32%2C+4%2C+%26error%29%3B" /></form>
<br />
<br />
<strong>Set as integer</strong><br />
<br />
<!--start GeSHi-->
<div class="code" style="font-family: monospace;"><span class="coMULTI">/* Int field is BCS-N, and will pad with zeroes on the left to the total width */</span><br />
<span class="coMULTI">/* If it was BCS-A, it would pad with empty spaces on the right */</span><br />
nitf_Field_setInt32<span class="br0">&#40;</span>intField, <span class="nu0">142</span>, &amp;error<span class="br0">&#41;</span>;</div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=SetField15C/grabcode" method="post" id="form_61092f4ded_1">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="SetField15C" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="%2F%2A+Int+field+is+BCS-N%2C+and+will+pad+with+zeroes+on+the+left+to+the+total+width+%2A%2F%0A%2F%2A+If+it+was+BCS-A%2C+it+would+pad+with+empty+spaces+on+the+right+%2A%2F%0Anitf_Field_setInt32%28intField%2C+142%2C+%26error%29%3B" /></form>
<br />
<br />
<strong>Set as real</strong><br />
<br />
<!--start GeSHi-->
<div class="code" style="font-family: monospace;"><span class="coMULTI">/* realField is BCS-A or BCS-N */</span><br />
nitf_Field_setReal<span class="br0">&#40;</span>realField, <span class="st0">&quot;f&quot;</span>, <span class="nu0">1</span>, <span class="nu0">142.56</span>, &amp;error<span class="br0">&#41;</span>;</div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=SetField15C/grabcode" method="post" id="form_61092f4ded_2">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="SetField15C" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="%2F%2A+realField+is+BCS-A+or+BCS-N+%2A%2F%0Anitf_Field_setReal%28realField%2C+%22f%22%2C+1%2C+142.56%2C+%26error%29%3B" /></form>
<br />
<br />
<strong>Setting a Field in a TRE</strong><br />
<br />
When you are manipulating TREs, you should use the nitf_TRE_setValue function to set a field's value.  It works for 1.5 to retrieve a field from the hash, but the setValue() model from you.  Future versions will expect that TREs fields are set using only TRE API functions:<br />
<br />
<!--start GeSHi-->
<div class="code" style="font-family: monospace;">&nbsp; &nbsp; <span class="coMULTI">/* construct a tre */</span><br />
&nbsp; &nbsp; tre = nitf_TRE_construct<span class="br0">&#40;</span><span class="st0">&quot;JITCID&quot;</span>, <span class="kw2">NULL</span>, NITF_TRE_DEFAULT_LENGTH, &amp;error<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="kw1">if</span> <span class="br0">&#40;</span>!tre<span class="br0">&#41;</span><br />
&nbsp; &nbsp; <span class="br0">&#123;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; nitf_Error_print<span class="br0">&#40;</span>&amp;error, stdout, <span class="st0">&quot;Exiting...&quot;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; exit<span class="br0">&#40;</span>EXIT_FAILURE<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="br0">&#125;</span><br />
&nbsp; &nbsp; ...<br />
&nbsp; &nbsp; <span class="me1">exists</span> = nitf_TRE_setValue<span class="br0">&#40;</span>tre, <span class="st0">&quot;FILCMT&quot;</span>, <span class="st0">&quot;fyi&quot;</span>, <span class="nu0">3</span>, &amp;error<span class="br0">&#41;</span>;</div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=SetField15C/grabcode" method="post" id="form_61092f4ded_3">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="SetField15C" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="%09%2F%2A+construct+a+tre+%2A%2F%0A%09tre+%3D+nitf_TRE_construct%28%22JITCID%22%2C+NULL%2C+NITF_TRE_DEFAULT_LENGTH%2C+%26error%29%3B%0A%09if+%28%21tre%29%0A%09%7B%0A%09%09nitf_Error_print%28%26error%2C+stdout%2C+%22Exiting...%22%29%3B%0A%09%09exit%28EXIT_FAILURE%29%3B%0A%09%7D%0A%09...%0A%09exists+%3D+nitf_TRE_setValue%28tre%2C+%22FILCMT%22%2C+%22fyi%22%2C+3%2C+%26error%29%3B" /></form>
</div>
