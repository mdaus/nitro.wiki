<div class="page">
<h4>Iterating Tagged Record Extension (2.0)</h4>

<br />
<!--start GeSHi-->
<div class="code" style="font-family: monospace;"><span class="kw1">for</span> <span class="br0">&#40;</span>Iterator&lt;FieldPair&gt; it = tre.<span class="me1">iterator</span><span class="br0">&#40;</span><span class="br0">&#41;</span>; it.<span class="me1">hasNext</span><span class="br0">&#40;</span><span class="br0">&#41;</span>;<span class="br0">&#41;</span><br />
<span class="br0">&#123;</span><br />
&nbsp; &nbsp; FieldPair pair = <span class="br0">&#40;</span>FieldPair<span class="br0">&#41;</span> it.<span class="me1">next</span><span class="br0">&#40;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="kw3">System</span>.<span class="me1">out</span>.<span class="me1">println</span><span class="br0">&#40;</span><span class="st0">&quot;Field name: &quot;</span> + pair.<span class="me1">getName</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="kw3">System</span>.<span class="me1">out</span>.<span class="me1">println</span><span class="br0">&#40;</span><span class="st0">&quot;Field value: &quot;</span> + pair.<span class="me1">getField</span><span class="br0">&#40;</span><span class="br0">&#41;</span>.<span class="me1">toString</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="br0">&#41;</span>;<br />
<span class="br0">&#125;</span></div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=IterTres20Java/grabcode" method="post" id="form_61092f4ded">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="IterTres20Java" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="for+%28Iterator%3CFieldPair%3E+it+%3D+tre.iterator%28%29%3B+it.hasNext%28%29%3B%29%0A%7B%0A%09FieldPair+pair+%3D+%28FieldPair%29+it.next%28%29%3B%0A%09System.out.println%28%22Field+name%3A+%22+%2B+pair.getName%28%29%29%3B%0A%09System.out.println%28%22Field+value%3A+%22+%2B+pair.getField%28%29.toString%28%29%29%3B%0A%7D" /></form>

</div>