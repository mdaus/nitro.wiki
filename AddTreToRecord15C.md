<div class="page">
In order to add a new TRE to the record, we must instantiate a TRE.  This is very simple if the TRE handler exists in the plugin path.  For example, to create an ACFTB TRE, I can just instantiate the default TRE constructor:<br />
<br />
<!--start GeSHi-->
<div class="code" style="font-family: monospace;"> &nbsp; <span class="coMULTI">/* construct a tre */</span><br />
&nbsp; &nbsp; nitf_TRE *tre = nitf_TRE_construct<span class="br0">&#40;</span><span class="st0">&quot;ACFTA&quot;</span>, <span class="kw2">NULL</span>, <span class="nu0">154</span>, &amp;error<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="kw1">if</span> <span class="br0">&#40;</span>!tre<span class="br0">&#41;</span><br />
&nbsp; &nbsp; <span class="br0">&#123;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; nitf_Error_print<span class="br0">&#40;</span>&amp;error, stdout, <span class="st0">&quot;Exiting...&quot;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; exit<span class="br0">&#40;</span>EXIT_FAILURE<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="br0">&#125;</span></div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=AddTreToRecord15C/grabcode" method="post" id="form_61092f4ded">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="AddTreToRecord15C" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="+++%2F%2A+construct+a+tre+%2A%2F%0A%09nitf_TRE+%2Atre+%3D+nitf_TRE_construct%28%22ACFTA%22%2C+NULL%2C+154%2C+%26error%29%3B%0A%09if+%28%21tre%29%0A%09%7B%0A%09%09nitf_Error_print%28%26error%2C+stdout%2C+%22Exiting...%22%29%3B%0A%09%09exit%28EXIT_FAILURE%29%3B%0A%09%7D" /></form>
<br />
<br />
I can also declare using a specific description, retrieved from function <br />
<br />
<!--start GeSHi-->
<div class="code" style="font-family: monospace;">nitf_TREDescriptionSet* set = nitf_TRE_getDescriptionSet<span class="br0">&#40;</span><span class="st0">&quot;ACFTA&quot;</span>, error<span class="br0">&#41;</span>;</div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=AddTreToRecord15C/grabcode" method="post" id="form_61092f4ded_1">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="AddTreToRecord15C" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="nitf_TREDescriptionSet%2A+set+%3D+nitf_TRE_getDescriptionSet%28%22ACFTA%22%2C+error%29%3B" /></form>
<br />
<br />
I can get the one I want and set the second argument in the constructor to that value.  <br />
<br />
However, I can also make a TRE from scratch, using my own description.    It works for anything<br />
<br />
<strong>Note:</strong> This particular XML example is not encouraged when developing with version 2.0 of the library.  In 2.0, you will have a plugin that reads and writes the XML data for you.  The methodology is also slightly different for TRE invocation in 2.0.<br />
<br />
Let's say I want to create a TRE containing some XML data.  In 1.5, we cannot just invoke our plugin to do this for us (in 2.0, we can).  So we read in some XML data into a character array, and we envelope it in our raw description.  Here is an example where I am creating a TRE I call XMLTRE, which is simply one big chunk of XML data:<br />
<br />
<!--start GeSHi-->
<div class="code" style="font-family: monospace;">&nbsp; &nbsp; io = nitf_IOHandle_create<span class="br0">&#40;</span>argv<span class="br0">&#91;</span><span class="nu0">2</span><span class="br0">&#93;</span>, NITF_ACCESS_READONLY,<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; NITF_OPEN_EXISTING, &amp;error<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="kw1">if</span> <span class="br0">&#40;</span>NITF_INVALID_HANDLE<span class="br0">&#40;</span>io<span class="br0">&#41;</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; <span class="br0">&#123;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; nitf_Error_print<span class="br0">&#40;</span>&amp;error, stdout, <span class="st0">&quot;Failed to open XML file&quot;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; exit<span class="br0">&#40;</span>EXIT_FAILURE<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="br0">&#125;</span><br />
<br />
&nbsp; &nbsp; off_t xmlSize = nitf_IOHandle_getSize<span class="br0">&#40;</span>io, &amp;error<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <br />
&nbsp; &nbsp; <a href="http://www.opengroup.org/onlinepubs/009695399/functions/printf.html"><span class="kw3">printf</span></a><span class="br0">&#40;</span><span class="st0">&quot;Size is %ld<span class="es0">\n</span>&quot;</span>, xmlSize<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="kw1">if</span> <span class="br0">&#40;</span>xmlSize &lt;= <span class="nu0">0</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; exit<span class="br0">&#40;</span>EXIT_FAILURE<span class="br0">&#41;</span>;<br />
<br />
&nbsp; &nbsp; xmlData = <span class="br0">&#40;</span><span class="kw4">char</span>*<span class="br0">&#41;</span>malloc<span class="br0">&#40;</span>xmlSize + <span class="nu0">1</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; xmlData<span class="br0">&#91;</span>xmlSize<span class="br0">&#93;</span> = <span class="nu0">0</span>;<br />
&nbsp; &nbsp; <span class="kw1">if</span> <span class="br0">&#40;</span>!nitf_IOHandle_read<span class="br0">&#40;</span>io, xmlData, xmlSize, &amp;error<span class="br0">&#41;</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; <span class="br0">&#123;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; nitf_Error_print<span class="br0">&#40;</span>&amp;error, stdout, <span class="st0">&quot;Failed to read XML file&quot;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; exit<span class="br0">&#40;</span>EXIT_FAILURE<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="br0">&#125;</span></div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=AddTreToRecord15C/grabcode" method="post" id="form_61092f4ded_2">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="AddTreToRecord15C" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="%09io+%3D+nitf_IOHandle_create%28argv%5B2%5D%2C+NITF_ACCESS_READONLY%2C%0A%09%09%09%09%09%09%09++NITF_OPEN_EXISTING%2C+%26error%29%3B%0A%09if+%28NITF_INVALID_HANDLE%28io%29%29%0A%09%7B%0A%09%09nitf_Error_print%28%26error%2C+stdout%2C+%22Failed+to+open+XML+file%22%29%3B%0A%09%09exit%28EXIT_FAILURE%29%3B%0A%09%7D%0A%0A%09off_t+xmlSize+%3D+nitf_IOHandle_getSize%28io%2C+%26error%29%3B%0A%09%0A%09printf%28%22Size+is+%25ld%5Cn%22%2C+xmlSize%29%3B%0A%09if+%28xmlSize+%3C%3D+0%29%0A%09exit%28EXIT_FAILURE%29%3B%0A%0A%09xmlData+%3D+%28char%2A%29malloc%28xmlSize+%2B+1%29%3B%0A%09xmlData%5BxmlSize%5D+%3D+0%3B%0A%09if+%28%21nitf_IOHandle_read%28io%2C+xmlData%2C+xmlSize%2C+%26error%29%29%0A%09%7B%0A%09%09nitf_Error_print%28%26error%2C+stdout%2C+%22Failed+to+read+XML+file%22%29%3B%0A%09%09exit%28EXIT_FAILURE%29%3B%0A%09%7D" /></form>
<br />
Now I can pass that data to a function like this one:<br />
<br />
<!--start GeSHi-->
<div class="code" style="font-family: monospace;">nitf_TRE* createXMLTRE<span class="br0">&#40;</span><span class="kw4">const</span> <span class="kw4">char</span>* data, <span class="kw4">const</span> <span class="kw4">int</span> length<span class="br0">&#41;</span><br />
<span class="br0">&#123;</span><br />
&nbsp; &nbsp; nitf_TRE *tre;<br />
&nbsp; &nbsp; <span class="kw4">static</span> nitf_TREDescription description<span class="br0">&#91;</span><span class="nu0">2</span><span class="br0">&#93;</span>;<br />
<br />
&nbsp; &nbsp; nitf_Error error;<br />
<br />
&nbsp; &nbsp; description<span class="br0">&#91;</span><span class="nu0">0</span><span class="br0">&#93;</span>.<span class="me1">data_type</span> = NITF_BCS_A;<br />
&nbsp; &nbsp; description<span class="br0">&#91;</span><span class="nu0">0</span><span class="br0">&#93;</span>.<span class="me1">data_count</span> = length;<br />
&nbsp; &nbsp; description<span class="br0">&#91;</span><span class="nu0">0</span><span class="br0">&#93;</span>.<span class="me1">label</span> = <span class="st0">&quot;XML Data&quot;</span>;<br />
&nbsp; &nbsp; description<span class="br0">&#91;</span><span class="nu0">0</span><span class="br0">&#93;</span>.<span class="me1">tag</span> = <span class="st0">&quot;XML&quot;</span>;<br />
&nbsp; &nbsp; description<span class="br0">&#91;</span><span class="nu0">1</span><span class="br0">&#93;</span>.<span class="me1">data_type</span> = NITF_END;<br />
&nbsp; &nbsp; description<span class="br0">&#91;</span><span class="nu0">1</span><span class="br0">&#93;</span>.<span class="me1">data_count</span> = <span class="nu0">0</span>;<br />
&nbsp; &nbsp; description<span class="br0">&#91;</span><span class="nu0">1</span><span class="br0">&#93;</span>.<span class="me1">label</span> = <span class="kw2">NULL</span>;<br />
&nbsp; &nbsp; description<span class="br0">&#91;</span><span class="nu0">1</span><span class="br0">&#93;</span>.<span class="me1">tag</span> = <span class="kw2">NULL</span>;<br />
&nbsp; &nbsp; tre = nitf_TRE_construct<span class="br0">&#40;</span><span class="st0">&quot;XMLTRE&quot;</span>, description, length, &amp;error<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="kw1">if</span> <span class="br0">&#40;</span>!tre<span class="br0">&#41;</span><br />
&nbsp; &nbsp; <span class="br0">&#123;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; nitf_Error_print<span class="br0">&#40;</span>&amp;error, stdout, <span class="st0">&quot;Exiting...&quot;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="kw1">return</span> <span class="kw2">NULL</span>;<br />
&nbsp; &nbsp; <span class="br0">&#125;</span><br />
<br />
&nbsp; &nbsp; nitf_TRE_setValue<span class="br0">&#40;</span>tre, <span class="st0">&quot;XML&quot;</span>, data, length, &amp;error<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="kw1">return</span> tre;<br />
<span class="br0">&#125;</span></div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=AddTreToRecord15C/grabcode" method="post" id="form_61092f4ded_3">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="AddTreToRecord15C" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="nitf_TRE%2A+createXMLTRE%28const+char%2A+data%2C+const+int+length%29%0A%7B%0A%09nitf_TRE+%2Atre%3B%0A%09static+nitf_TREDescription+description%5B2%5D%3B%0A%0A%09nitf_Error+error%3B%0A%0A%09description%5B0%5D.data_type+%3D+NITF_BCS_A%3B%0A%09description%5B0%5D.data_count+%3D+length%3B%0A%09description%5B0%5D.label+%3D+%22XML+Data%22%3B%0A%09description%5B0%5D.tag+%3D+%22XML%22%3B%0A%09description%5B1%5D.data_type+%3D+NITF_END%3B%0A%09description%5B1%5D.data_count+%3D+0%3B%0A%09description%5B1%5D.label+%3D+NULL%3B%0A%09description%5B1%5D.tag+%3D+NULL%3B%0A%09tre+%3D+nitf_TRE_construct%28%22XMLTRE%22%2C+description%2C+length%2C+%26error%29%3B%0A%09if+%28%21tre%29%0A%09%7B%0A%09%09nitf_Error_print%28%26error%2C+stdout%2C+%22Exiting...%22%29%3B%0A%09return+NULL%3B%0A%09%7D%0A%0A%09nitf_TRE_setValue%28tre%2C+%22XML%22%2C+data%2C+length%2C+%26error%29%3B%0A%09return+tre%3B%0A%7D" /></form>
<br />
<br />
Once I have a TRE, its easy to append it to the extensions segment:<br />
<br />
<!--start GeSHi-->
<div class="code" style="font-family: monospace;">nitf_TRE* xmlTre = createXMLTRE<span class="br0">&#40;</span>xmlData, xmlSize<span class="br0">&#41;</span>;<br />
<span class="kw1">if</span> <span class="br0">&#40;</span>!nitf_Extensions_appendTRE<span class="br0">&#40;</span>record-&gt;header-&gt;extendedSection, xmlTre, &amp;error<span class="br0">&#41;</span><span class="br0">&#41;</span><br />
<span class="br0">&#123;</span><br />
&nbsp; &nbsp; nitf_Error_print<span class="br0">&#40;</span>&amp;error, stdout, <span class="st0">&quot;Append failed&quot;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; exit<span class="br0">&#40;</span>EXIT_FAILURE<span class="br0">&#41;</span>;<br />
<span class="br0">&#125;</span></div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=AddTreToRecord15C/grabcode" method="post" id="form_61092f4ded_4">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="AddTreToRecord15C" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="nitf_TRE%2A+xmlTre+%3D+createXMLTRE%28xmlData%2C+xmlSize%29%3B%0Aif+%28%21nitf_Extensions_appendTRE%28record-%3Eheader-%3EextendedSection%2C+xmlTre%2C+%26error%29%29%0A%7B%0A%09nitf_Error_print%28%26error%2C+stdout%2C+%22Append+failed%22%29%3B%0A%09exit%28EXIT_FAILURE%29%3B%0A%7D" /></form>

</div>
