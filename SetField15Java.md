<div class="page">
<!--start GeSHi-->
<div class="code" style="font-family: monospace;">FileHeader fileHeader = record.<span class="me1">getHeader</span><span class="br0">&#40;</span><span class="br0">&#41;</span>;<br />
<br />
<span class="co1">// set a field using a String</span><br />
fileHeader.<span class="me1">getFileTitle</span><span class="br0">&#40;</span><span class="br0">&#41;</span>.<span class="me1">setData</span><span class="br0">&#40;</span><span class="st0">&quot;New Title&quot;</span><span class="br0">&#41;</span>;<br />
<br />
<span class="co1">// set a field using raw bytes</span><br />
fileHeader.<span class="me1">getBackgroundColor</span><span class="br0">&#40;</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; .<span class="me1">setRawData</span><span class="br0">&#40;</span><span class="kw2">new</span> <span class="kw4">byte</span><span class="br0">&#91;</span><span class="br0">&#93;</span> <span class="br0">&#123;</span> 0xf, 0xf, 0xf <span class="br0">&#125;</span><span class="br0">&#41;</span>;</div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=SetField15Java/grabcode" method="post" id="form_61092f4ded">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="SetField15Java" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="FileHeader+fileHeader+%3D+record.getHeader%28%29%3B%0A%0A%2F%2F+set+a+field+using+a+String%0AfileHeader.getFileTitle%28%29.setData%28%22New+Title%22%29%3B%0A%0A%2F%2F+set+a+field+using+raw+bytes%0AfileHeader.getBackgroundColor%28%29%0A%09%09.setRawData%28new+byte%5B%5D+%7B+0xf%2C+0xf%2C+0xf+%7D%29%3B" /></form>
</div>
