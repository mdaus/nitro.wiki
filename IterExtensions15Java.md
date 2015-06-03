
<!--start GeSHi-->
<div class="code" style="font-family: monospace;">Extensions extendedSection = record.<span class="me1">getHeader</span><span class="br0">&#40;</span><span class="br0">&#41;</span>.<span class="me1">getExtendedSection</span><span class="br0">&#40;</span><span class="br0">&#41;</span>;<br />
Iterable&lt;TRE&gt; tres = extendedSection.<span class="me1">getAll</span><span class="br0">&#40;</span><span class="br0">&#41;</span>;<br />
<span class="kw1">for</span> <span class="br0">&#40;</span>TRE tre : tres<span class="br0">&#41;</span><br />
<span class="br0">&#123;</span><br />
&nbsp; &nbsp; <span class="kw3">String</span> treName = tre.<span class="me1">getTag</span><span class="br0">&#40;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; tre.<span class="me1">print</span><span class="br0">&#40;</span><span class="kw3">System</span>.<span class="me1">out</span><span class="br0">&#41;</span>;<br />
<span class="br0">&#125;</span></div>