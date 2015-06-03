<div class="page">
<!--start GeSHi-->
<div class="code" style="font-family: monospace;">field = record.<span class="me1">header</span><span class="br0">&#91;</span><span class="st0">'fileDateTime'</span><span class="br0">&#93;</span> &nbsp;<span class="co1"># the lookup is case insensitive, so filedatetime would also work</span><br />
fieldStr = <span class="kw2">str</span><span class="br0">&#40;</span>field<span class="br0">&#41;</span> &nbsp;<span class="co1"># same as field.getString()</span><br />
fieldLen = field.<span class="me1">getLength</span><span class="br0">&#40;</span><span class="br0">&#41;</span><br />
<br />
<span class="co1">#this demonstrates getting the nbpp of the first image</span><br />
nbpp = record.<span class="me1">getImages</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="br0">&#91;</span><span class="nu0">0</span><span class="br0">&#93;</span>.<span class="me1">subheader</span><span class="br0">&#91;</span><span class="st0">'nbpp'</span><span class="br0">&#93;</span> &nbsp;<span class="co1">#could've also used numBitsPerPixel</span></div>
