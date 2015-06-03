<div class="code" style="font-family: monospace;">headerTREs = record.<span class="me1">header</span>.<span class="me1">getXHD</span><span class="br0">&#40;</span><span class="br0">&#41;</span><br />
<span class="kw1">for</span> tre <span class="kw1">in</span> headerTREs:<br />
&nbsp; &nbsp; <span class="kw1">print</span> <span class="st0">' --- TRE [%s] ---'</span> % tre.<span class="me1">getTag</span><span class="br0">&#40;</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; <span class="kw1">for</span> fieldname, field <span class="kw1">in</span> tre:<br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="kw1">print</span> <span class="st0">&quot;%s(%s) = '%s'&quot;</span> % <span class="br0">&#40;</span>fieldname, field.<span class="me1">getLength</span><span class="br0">&#40;</span><span class="br0">&#41;</span>, <span class="kw2">str</span><span class="br0">&#40;</span>field<span class="br0">&#41;</span><span class="br0">&#41;</span></div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=IterTres15Python/grabcode" method="post" id="form_61092f4ded">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="IterTres15Python" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="headerTREs+%3D+record.header.getXHD%28%29%0Afor+tre+in+headerTREs%3A%0A%09print+%27+---+TRE+%5B%25s%5D+---%27+%25+tre.getTag%28%29%0A%09for+fieldname%2C+field+in+tre%3A%0A%09%09print+%22%25s%28%25s%29+%3D+%27%25s%27%22+%25+%28fieldname%2C+field.getLength%28%29%2C+str%28field%29%29" /></form>
</div>
