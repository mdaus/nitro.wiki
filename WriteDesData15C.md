<div class="page">
<h4>Write DES Data</h4>

<br />
Writing <a href="http://nitro-nitf.sourceforge.net/wikka.php?wakka=DEReaderDef">DES</a> data is slightly different between 1.5 and 2.0.  There is an example in the repository (test_create_des.c) that is a good example for how to add TREs and it will be fairly different depending on which version of NITRO you are using.  You can also read about <br />
<br />
Writing the DES is easy.  The DESSHF will already live in the record (which is where you should be manipulating it).  Now you just need to write the DESDATA.  Lets assume for this example that we already have DE data in a raw buffer, and that we have the length.  Writing the data looks like this.  Lets also assume that the DES has a set of user defined headers (DESSHF) that we also want to write:<br />
<br />
<!--start GeSHi-->
<div class="code" style="font-family: monospace;"><span class="kw4">static</span> <span class="kw4">char</span> DESDATA<span class="br0">&#91;</span><span class="br0">&#93;</span> = <span class="st0">&quot;123456789ABCDEF0&quot;</span> <span class="coMULTI">/* Length is 16 */</span><br />
<br />
<br />
...<br />
<br />
&nbsp; &nbsp; <span class="me1">des</span> = nitf_Record_newDataExtensionSegment<span class="br0">&#40;</span>record, &amp;error<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="kw1">if</span> <span class="br0">&#40;</span>!des<span class="br0">&#41;</span><br />
&nbsp; &nbsp; <span class="br0">&#123;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<span class="coMULTI">/* Error */</span><br />
&nbsp; &nbsp; <span class="br0">&#125;</span><br />
<br />
&nbsp; &nbsp; <span class="coMULTI">/* Copy our security record from the FHDR */</span><br />
&nbsp; &nbsp; security = nitf_FileSecurity_clone<span class="br0">&#40;</span>record-&gt;header-&gt;securityGroup, &amp;error<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; nitf_FileSecurity_destruct<span class="br0">&#40;</span>&amp;<span class="br0">&#40;</span>des-&gt;subheader-&gt;securityGroup<span class="br0">&#41;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; des-&gt;subheader-&gt;securityGroup = security;<br />
<br />
&nbsp; &nbsp; des-&gt;subheader-&gt;subheaderFields = <br />
&nbsp; &nbsp; &nbsp; &nbsp; nitf_TRE_construct<span class="br0">&#40;</span><span class="st0">&quot;TEST DES&quot;</span>, <span class="st0">&quot;TEST DES&quot;</span>,<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;NITF_TRE_DEFAULT_LENGTH, &amp;error<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="kw1">if</span> <span class="br0">&#40;</span>!des-&gt;subheader-&gt;subheaderFields<span class="br0">&#41;</span><br />
&nbsp; &nbsp; <span class="br0">&#123;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="coMULTI">/* Error */</span><br />
&nbsp; &nbsp; <span class="br0">&#125;</span><br />
&nbsp; &nbsp; <span class="coMULTI">/* Lets pretend these fields are important */</span><br />
&nbsp; &nbsp; nitf_TRE_setField<span class="br0">&#40;</span>des-&gt;subheader-&gt;subheaderFields, <br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="st0">&quot;TEST_DES_COUNT_PLUS_ONE&quot;</span>, <span class="st0">&quot;17&quot;</span>, <span class="nu0">2</span>, &amp;error<span class="br0">&#41;</span>; <span class="coMULTI">/* Total length of LDSH + 1 */</span><br />
&nbsp; <br />
&nbsp; &nbsp; nitf_Field_setString<span class="br0">&#40;</span>des-&gt;subheader-&gt;NITF_DE, <span class="st0">&quot;DE&quot;</span>, &amp;error<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; nitf_Field_setString<span class="br0">&#40;</span>des-&gt;subheader-&gt;NITF_DESTAG, <span class="st0">&quot;TEST DES&quot;</span>, &amp;error<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; nitf_Field_setString<span class="br0">&#40;</span>des-&gt;subheader-&gt;NITF_DESVER, <span class="st0">&quot;01&quot;</span>, &amp;error<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; nitf_Field_setString<span class="br0">&#40;</span>des-&gt;subheader-&gt;NITF_DESCLAS, <span class="st0">&quot;U&quot;</span>, &amp;error<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; ...<br />
&nbsp; &nbsp; <span class="coMULTI">/* By now, we have a nitf_Writer, so we will use it to create our DEWriter and attach our DE data (DESDATA) */</span><br />
&nbsp; &nbsp; <br />
&nbsp; &nbsp; desWriter = nitf_Writer_newDEWriter<span class="br0">&#40;</span>writer, <span class="nu0">0</span>, &amp;error<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="kw1">if</span> <span class="br0">&#40;</span>desWriter == <span class="kw2">NULL</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; <span class="br0">&#123;</span><br />
&nbsp; &nbsp; &nbsp;<span class="coMULTI">/* Error */</span><br />
&nbsp; &nbsp; <span class="br0">&#125;</span><br />
<br />
&nbsp; &nbsp; desData = nitf_SegmentMemorySource_construct<span class="br0">&#40;</span>DESDATA, <span class="nu0">16</span>, <span class="coMULTI">/* Data and length */</span> <br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<span class="nu0">0</span>, <span class="nu0">0</span>, &amp;error<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="kw1">if</span> <span class="br0">&#40;</span>desData == <span class="kw2">NULL</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; <span class="br0">&#123;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<span class="coMULTI">/* Error */</span><br />
<br />
&nbsp; &nbsp; <span class="br0">&#125;</span><br />
<br />
&nbsp; &nbsp; <span class="kw1">if</span> <span class="br0">&#40;</span>!nitf_SegmentWriter_attachSource<span class="br0">&#40;</span>desWriter, desData, &amp;error<span class="br0">&#41;</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; <span class="br0">&#123;</span> &nbsp; &nbsp; &nbsp; &nbsp;<br />
&nbsp; &nbsp; &nbsp; &nbsp;<span class="coMULTI">/* Error */</span><br />
&nbsp; &nbsp; <span class="br0">&#125;</span><br />
<br />
&nbsp; &nbsp; <span class="kw1">if</span> <span class="br0">&#40;</span>!nitf_Writer_write<span class="br0">&#40;</span>writer, &amp;error<span class="br0">&#41;</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; <span class="br0">&#123;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<span class="coMULTI">/* Error */</span><br />
&nbsp; &nbsp; <span class="br0">&#125;</span></div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=WriteDesData15C/grabcode" method="post" id="form_61092f4ded">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="WriteDesData15C" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="static+char+DESDATA%5B%5D+%3D+%22123456789ABCDEF0%22+%2F%2A+Length+is+16+%2A%2F%0A%0A%0A...%0A%0A%09des+%3D+nitf_Record_newDataExtensionSegment%28record%2C+%26error%29%3B%0A%09if+%28%21des%29%0A%09%7B%0A%09%09+%2F%2A+Error+%2A%2F%0A%09%7D%0A%0A%09%2F%2A+Copy+our+security+record+from+the+FHDR+%2A%2F%0A%09security+%3D+nitf_FileSecurity_clone%28record-%3Eheader-%3EsecurityGroup%2C+%26error%29%3B%0A%09nitf_FileSecurity_destruct%28%26%28des-%3Esubheader-%3EsecurityGroup%29%29%3B%0A%09des-%3Esubheader-%3EsecurityGroup+%3D+security%3B%0A%0A%09des-%3Esubheader-%3EsubheaderFields+%3D+%0A%09%09nitf_TRE_construct%28%22TEST+DES%22%2C+%22TEST+DES%22%2C%0A%09%09%09%09%09%09+++NITF_TRE_DEFAULT_LENGTH%2C+%26error%29%3B%0A%09if+%28%21des-%3Esubheader-%3EsubheaderFields%29%0A%09%7B%0A%09%09%2F%2A+Error+%2A%2F%0A%09%7D%0A%09%2F%2A+Lets+pretend+these+fields+are+important+%2A%2F%0A%09nitf_TRE_setField%28des-%3Esubheader-%3EsubheaderFields%2C+%0A%09%09%09%09%09++%22TEST_DES_COUNT_PLUS_ONE%22%2C+%2217%22%2C+2%2C+%26error%29%3B+%2F%2A+Total+length+of+LDSH+%2B+1+%2A%2F%0A++%0A%09nitf_Field_setString%28des-%3Esubheader-%3ENITF_DE%2C+%22DE%22%2C+%26error%29%3B%0A%09nitf_Field_setString%28des-%3Esubheader-%3ENITF_DESTAG%2C+%22TEST+DES%22%2C+%26error%29%3B%0A%09nitf_Field_setString%28des-%3Esubheader-%3ENITF_DESVER%2C+%2201%22%2C+%26error%29%3B%0A%09nitf_Field_setString%28des-%3Esubheader-%3ENITF_DESCLAS%2C+%22U%22%2C+%26error%29%3B%0A%09...%0A%09%2F%2A+By+now%2C+we+have+a+nitf_Writer%2C+so+we+will+use+it+to+create+our+DEWriter+and+attach+our+DE+data+%28DESDATA%29+%2A%2F%0A%09%0A%09desWriter+%3D+nitf_Writer_newDEWriter%28writer%2C+0%2C+%26error%29%3B%0A%09if+%28desWriter+%3D%3D+NULL%29%0A%09%7B%0A%09+%2F%2A+Error+%2A%2F%0A%09%7D%0A%0A%09desData+%3D+nitf_SegmentMemorySource_construct%28DESDATA%2C+16%2C+%2F%2A+Data+and+length+%2A%2F+%0A%09%09%09%09%09%09%09%09%09%09%09%09+0%2C+0%2C+%26error%29%3B%0A%09if+%28desData+%3D%3D+NULL%29%0A%09%7B%0A%09%09+%2F%2A+Error+%2A%2F%0A%0A%09%7D%0A%0A%09if+%28%21nitf_SegmentWriter_attachSource%28desWriter%2C+desData%2C+%26error%29%29%0A%09%7B++++++++%0A%09+++%2F%2A+Error+%2A%2F%0A%09%7D%0A%0A%09if+%28%21nitf_Writer_write%28writer%2C+%26error%29%29%0A%09%7B%0A%09%09+%2F%2A+Error+%2A%2F%0A%09%7D" /></form>
<br />
<br />
Thats pretty much all there is to it!  You can use any <a class="missingpage" href="http://nitro-nitf.sourceforge.net/wikka.php?wakka=SegmentSource/edit" title="Create this page">SegmentSource</a> to attach, or you can define your own.
</div>
