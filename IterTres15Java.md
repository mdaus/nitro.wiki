<div class="page">
There isn't a way to get an iterator for the TRE fields in the 1.5 release. However, you can get/set field values. Below is an example that illustrates setting the FILCMT field in a JITCID TRE. (i_3228c.ntf is an example NITF file that contains a JITCID TRE in the <a class="missingpage" href="http://nitro-nitf.sourceforge.net/wikka.php?wakka=FileHeader/edit" title="Create this page">FileHeader</a>).<br />
<br />
<!--start GeSHi-->
<div class="code" style="font-family: monospace;">Extensions extendedSection = record.<span class="me1">getHeader</span><span class="br0">&#40;</span><span class="br0">&#41;</span>.<span class="me1">getExtendedSection</span><span class="br0">&#40;</span><span class="br0">&#41;</span>;<br />
Iterable&lt;TRE&gt; tres = extendedSection.<span class="me1">getTREsByName</span><span class="br0">&#40;</span><span class="st0">&quot;JITCID&quot;</span><span class="br0">&#41;</span>;<br />
<span class="kw1">if</span> <span class="br0">&#40;</span>tres.<span class="me1">iterator</span><span class="br0">&#40;</span><span class="br0">&#41;</span>.<span class="me1">hasNext</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="br0">&#41;</span><br />
<span class="br0">&#123;</span><br />
&nbsp; &nbsp; <span class="kw2">final</span> TRE tre = tres.<span class="me1">iterator</span><span class="br0">&#40;</span><span class="br0">&#41;</span>.<span class="me1">next</span><span class="br0">&#40;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="kw2">try</span><br />
&nbsp; &nbsp; <span class="br0">&#123;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="kw2">final</span> <span class="kw3">Field</span> field = tre.<span class="me1">getField</span><span class="br0">&#40;</span><span class="st0">&quot;FILCMT&quot;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="co1">// let's go ahead and just re-set the field</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; field.<span class="me1">setData</span><span class="br0">&#40;</span><span class="st0">&quot;My comment&quot;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="br0">&#125;</span><br />
&nbsp; &nbsp; <span class="kw2">catch</span> <span class="br0">&#40;</span><span class="kw3">NoSuchFieldException</span> e<span class="br0">&#41;</span><br />
&nbsp; &nbsp; <span class="br0">&#123;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="co1">// TODO Auto-generated catch block</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; e.<span class="me1">printStackTrace</span><span class="br0">&#40;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="br0">&#125;</span><br />
<span class="br0">&#125;</span></div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=IterTres15Java/grabcode" method="post" id="form_61092f4ded">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="IterTres15Java" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="Extensions+extendedSection+%3D+record.getHeader%28%29.getExtendedSection%28%29%3B%0AIterable%3CTRE%3E+tres+%3D+extendedSection.getTREsByName%28%22JITCID%22%29%3B%0Aif+%28tres.iterator%28%29.hasNext%28%29%29%0A%7B%0A%09final+TRE+tre+%3D+tres.iterator%28%29.next%28%29%3B%0A%09try%0A%09%7B%0A%09%09final+Field+field+%3D+tre.getField%28%22FILCMT%22%29%3B%0A%09%09%2F%2F+let%27s+go+ahead+and+just+re-set+the+field%0A%09%09field.setData%28%22My+comment%22%29%3B%0A%09%7D%0A%09catch+%28NoSuchFieldException+e%29%0A%09%7B%0A%09%09%2F%2F+TODO+Auto-generated+catch+block%0A%09%09e.printStackTrace%28%29%3B%0A%09%7D%0A%7D" /></form>
</div>
