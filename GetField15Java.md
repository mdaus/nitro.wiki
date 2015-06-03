<div class="page">
<!--start GeSHi-->
<div class="code" style="font-family: monospace;">FileHeader fileHeader = record.<span class="me1">getHeader</span><span class="br0">&#40;</span><span class="br0">&#41;</span>;<br />
<br />
<span class="kw3">Field</span> fileDateTime = fileHeader.<span class="me1">getFileDateTime</span><span class="br0">&#40;</span><span class="br0">&#41;</span>;<br />
<br />
<span class="kw3">System</span>.<span class="me1">out</span>.<span class="me1">println</span><span class="br0">&#40;</span><span class="st0">&quot;Field length: &quot;</span> + fileDateTime.<span class="me1">getLength</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="br0">&#41;</span>;<br />
<span class="kw3">System</span>.<span class="me1">out</span>.<span class="me1">println</span><span class="br0">&#40;</span><span class="st0">&quot;Field type: &quot;</span> + fileDateTime.<span class="me1">getType</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="br0">&#41;</span>;<br />
<span class="kw3">System</span>.<span class="me1">out</span>.<span class="me1">println</span><span class="br0">&#40;</span><span class="st0">&quot;Field data: &quot;</span> + fileDateTime.<span class="me1">getStringData</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="br0">&#41;</span>;</div>
