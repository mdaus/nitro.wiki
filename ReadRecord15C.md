<div class="page">
<!--start GeSHi-->
<div class="code" style="font-family: monospace;"><span class="kw4">int</span> main<span class="br0">&#40;</span><span class="kw4">int</span> argc, <span class="kw4">char</span> **argv<span class="br0">&#41;</span><br />
<span class="br0">&#123;</span><br />
&nbsp; &nbsp; nitf_Error error;<br />
&nbsp; &nbsp; nitf_Reader *reader = <span class="kw2">null</span>;<br />
&nbsp; &nbsp; nitf_Record *record = <span class="kw2">null</span>;<br />
&nbsp; &nbsp; nitf_IOHandle io = NITF_INVALID_HANDLE_VALUE;<br />
&nbsp; &nbsp; <br />
&nbsp; &nbsp; <span class="kw1">if</span> <span class="br0">&#40;</span>argc != <span class="nu0">2</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; <span class="br0">&#123;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; <a href="http://www.opengroup.org/onlinepubs/009695399/functions/printf.html"><span class="kw3">printf</span></a><span class="br0">&#40;</span><span class="st0">&quot;Usage: %s &lt;nitf-file&gt;<span class="es0">\n</span>&quot;</span>, argv<span class="br0">&#91;</span><span class="nu0">0</span><span class="br0">&#93;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="kw1">goto</span> CATCH_ERROR;<br />
&nbsp; &nbsp; <span class="br0">&#125;</span><br />
&nbsp; &nbsp; <br />
&nbsp; &nbsp; <span class="coMULTI">/* first, let's check if its even a NITF/NSIF file */</span><br />
&nbsp; &nbsp; <span class="kw1">if</span> <span class="br0">&#40;</span>nitf_Reader_getNITFVersion<span class="br0">&#40;</span>argv<span class="br0">&#91;</span><span class="nu0">1</span><span class="br0">&#93;</span><span class="br0">&#41;</span> == NITF_VER_UNKNOWN<span class="br0">&#41;</span><br />
&nbsp; &nbsp; <span class="br0">&#123;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; <a href="http://www.opengroup.org/onlinepubs/009695399/functions/printf.html"><span class="kw3">printf</span></a><span class="br0">&#40;</span><span class="st0">&quot;File: %s is not a NITF<span class="es0">\n</span>&quot;</span>, argv<span class="br0">&#91;</span><span class="nu0">1</span><span class="br0">&#93;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="kw1">goto</span> CATCH_ERROR;<br />
&nbsp; &nbsp; <span class="br0">&#125;</span><br />
<br />
&nbsp; &nbsp; io = nitf_IOHandle_create<span class="br0">&#40;</span>fileName, NITF_ACCESS_READONLY,<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; NITF_OPEN_EXISTING, &amp;error<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <br />
&nbsp; &nbsp; <span class="coMULTI">/* make sure the handle is valid */</span><br />
&nbsp; &nbsp; <span class="kw1">if</span> <span class="br0">&#40;</span>NITF_INVALID_HANDLE<span class="br0">&#40;</span>io<span class="br0">&#41;</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="kw1">goto</span> CATCH_ERROR;<br />
&nbsp; &nbsp; <br />
&nbsp; &nbsp; reader = nitf_Reader_construct<span class="br0">&#40;</span>&amp;error<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="kw1">if</span> <span class="br0">&#40;</span>!reader<span class="br0">&#41;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="kw1">goto</span> CATCH_ERROR;<br />
&nbsp; &nbsp; <br />
&nbsp; &nbsp; record = nitf_Reader_read<span class="br0">&#40;</span>reader, io, &amp;error<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="kw1">if</span> <span class="br0">&#40;</span>!record<span class="br0">&#41;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="kw1">goto</span> CATCH_ERROR;<br />
&nbsp; &nbsp; <br />
&nbsp; &nbsp; <span class="coMULTI">/* do something with the record now! */</span><br />
&nbsp; &nbsp; <br />
&nbsp; &nbsp; <span class="coMULTI">/* cleanup */</span><br />
&nbsp; &nbsp; nitf_IOHandle_close<span class="br0">&#40;</span>io<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; nitf_Record_destruct<span class="br0">&#40;</span>&amp;record<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; nitf_Reader_destruct<span class="br0">&#40;</span>&amp;reader<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <br />
&nbsp; &nbsp; <span class="kw1">return</span> <span class="nu0">0</span>;<br />
<br />
CATCH_ERROR:<br />
&nbsp; &nbsp; nitf_Error_print<span class="br0">&#40;</span>&amp;error, stdout, <span class="st0">&quot;Exiting...&quot;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="kw1">if</span> <span class="br0">&#40;</span>!NITF_INVALID_HANDLE<span class="br0">&#40;</span>io<span class="br0">&#41;</span><span class="br0">&#41;</span> nitf_IOHandle_close<span class="br0">&#40;</span>io<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="kw1">if</span> <span class="br0">&#40;</span>record<span class="br0">&#41;</span> nitf_Record_destruct<span class="br0">&#40;</span>&amp;record<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="kw1">if</span> <span class="br0">&#40;</span>reader<span class="br0">&#41;</span> nitf_Reader_destruct<span class="br0">&#40;</span>&amp;reader<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="kw1">return</span> EXIT_FAILURE;<br />
<span class="br0">&#125;</span></div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=ReadRecord15C/grabcode" method="post" id="form_61092f4ded">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="ReadRecord15C" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="int+main%28int+argc%2C+char+%2A%2Aargv%29%0A%7B%0A%09nitf_Error+error%3B%0A%09nitf_Reader+%2Areader+%3D+null%3B%0A%09nitf_Record+%2Arecord+%3D+null%3B%0A%09nitf_IOHandle+io+%3D+NITF_INVALID_HANDLE_VALUE%3B%0A%09%0A%09if+%28argc+%21%3D+2%29%0A%09%7B%0A%09%09printf%28%22Usage%3A+%25s+%3Cnitf-file%3E%5Cn%22%2C+argv%5B0%5D%29%3B%0A%09%09goto+CATCH_ERROR%3B%0A%09%7D%0A%09%0A%09%2F%2A+first%2C+let%27s+check+if+its+even+a+NITF%2FNSIF+file+%2A%2F%0A%09if+%28nitf_Reader_getNITFVersion%28argv%5B1%5D%29+%3D%3D+NITF_VER_UNKNOWN%29%0A%09%7B%0A%09%09printf%28%22File%3A+%25s+is+not+a+NITF%5Cn%22%2C+argv%5B1%5D%29%3B%0A%09%09goto+CATCH_ERROR%3B%0A%09%7D%0A%0A%09io+%3D+nitf_IOHandle_create%28fileName%2C+NITF_ACCESS_READONLY%2C%0A%09%09%09%09%09%09%09++NITF_OPEN_EXISTING%2C+%26error%29%3B%0A%09%0A%09%2F%2A+make+sure+the+handle+is+valid+%2A%2F%0A%09if+%28NITF_INVALID_HANDLE%28io%29%29%0A%09%09goto+CATCH_ERROR%3B%0A%09%0A%09reader+%3D+nitf_Reader_construct%28%26error%29%3B%0A%09if+%28%21reader%29%0A%09%09goto+CATCH_ERROR%3B%0A%09%0A%09record+%3D+nitf_Reader_read%28reader%2C+io%2C+%26error%29%3B%0A%09if+%28%21record%29%0A%09%09goto+CATCH_ERROR%3B%0A%09%0A%09%2F%2A+do+something+with+the+record+now%21+%2A%2F%0A%09%0A%09%2F%2A+cleanup+%2A%2F%0A%09nitf_IOHandle_close%28io%29%3B%0A%09nitf_Record_destruct%28%26record%29%3B%0A%09nitf_Reader_destruct%28%26reader%29%3B%0A%09%0A%09return+0%3B%0A%0ACATCH_ERROR%3A%0A%09nitf_Error_print%28%26error%2C+stdout%2C+%22Exiting...%22%29%3B%0A%09if+%28%21NITF_INVALID_HANDLE%28io%29%29+nitf_IOHandle_close%28io%29%3B%0A%09if+%28record%29+nitf_Record_destruct%28%26record%29%3B%0A%09if+%28reader%29+nitf_Reader_destruct%28%26reader%29%3B%0A%09return+EXIT_FAILURE%3B%0A%7D" /></form>
</div>
