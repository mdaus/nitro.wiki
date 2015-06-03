<div class="page">
<!--start GeSHi-->
<div class="code" style="font-family: monospace;"><span class="co1">// get the image segments</span><br />
ImageSegment<span class="br0">&#91;</span><span class="br0">&#93;</span> segments = record.<span class="me1">getImages</span><span class="br0">&#40;</span><span class="br0">&#41;</span>;<br />
<br />
<span class="kw1">for</span> <span class="br0">&#40;</span><span class="kw4">int</span> i = <span class="nu0">0</span>; i &lt; segments.<span class="me1">length</span>; i++<span class="br0">&#41;</span><br />
<span class="br0">&#123;</span><br />
&nbsp; &nbsp; ImageSegment imageSegment = segments<span class="br0">&#91;</span>i<span class="br0">&#93;</span>;<br />
&nbsp; &nbsp; ImageSubheader imageSubheader = imageSegment.<span class="me1">getSubheader</span><span class="br0">&#40;</span><span class="br0">&#41;</span>;<br />
<br />
&nbsp; &nbsp; <span class="co1">// TODO -- do something with the segment and/or subheader</span><br />
<span class="br0">&#125;</span></div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=IterImageSegs15Java/grabcode" method="post" id="form_61092f4ded">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="IterImageSegs15Java" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="%2F%2F+get+the+image+segments%0AImageSegment%5B%5D+segments+%3D+record.getImages%28%29%3B%0A%0Afor+%28int+i+%3D+0%3B+i+%3C+segments.length%3B+i%2B%2B%29%0A%7B%0A%09ImageSegment+imageSegment+%3D+segments%5Bi%5D%3B%0A%09ImageSubheader+imageSubheader+%3D+imageSegment.getSubheader%28%29%3B%0A%0A%09%2F%2F+TODO+--+do+something+with+the+segment+and%2For+subheader%0A%7D" /></form>
</div>