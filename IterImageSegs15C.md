<div class="page">
<h4>Iterating image segments</h4>

<br />
Using just the iterator:<br />
<br />
<!--start GeSHi-->
<div class="code" style="font-family: monospace;">&nbsp; &nbsp; &nbsp; &nbsp;<span class="coMULTI">/* &nbsp;Walk each image and show &nbsp;*/</span><br />
&nbsp; &nbsp; &nbsp; &nbsp;nitf_ListIterator iter = nitf_List_begin<span class="br0">&#40;</span>record-&gt;images<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp;nitf_ListIterator end = nitf_List_end<span class="br0">&#40;</span>record-&gt;images<span class="br0">&#41;</span>;<br />
<br />
&nbsp; &nbsp; &nbsp; &nbsp;<span class="kw1">while</span> <span class="br0">&#40;</span>nitf_ListIterator_notEqualTo<span class="br0">&#40;</span>&amp;iter, &amp;end<span class="br0">&#41;</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp;<span class="br0">&#123;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;nitf_ImageSegment *segment = <span class="br0">&#40;</span>nitf_ImageSegment *<span class="br0">&#41;</span> nitf_ListIterator_get<span class="br0">&#40;</span>&amp;iter<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;...<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;<span class="me1">nitf_ListIterator_increment</span><span class="br0">&#40;</span>&amp;iter<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp;<span class="br0">&#125;</span></div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=IterImageSegs15C/grabcode" method="post" id="form_61092f4ded">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="IterImageSegs15C" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="%09+++%2F%2A++Walk+each+image+and+show++%2A%2F%0A%09+++nitf_ListIterator+iter+%3D+nitf_List_begin%28record-%3Eimages%29%3B%0A%09+++nitf_ListIterator+end+%3D+nitf_List_end%28record-%3Eimages%29%3B%0A%0A%09+++while+%28nitf_ListIterator_notEqualTo%28%26iter%2C+%26end%29%29%0A%09+++%7B%0A%09%09+++nitf_ImageSegment+%2Asegment+%3D+%28nitf_ImageSegment+%2A%29+nitf_ListIterator_get%28%26iter%29%3B%0A%09%09+++...%0A%09%09+++nitf_ListIterator_increment%28%26iter%29%3B%0A%09+++%7D" /></form>
<br />
<br />
Using an integer counter.  This method is less efficient than the first, but is occasionally more convenient:<br />
<br />
<!--start GeSHi-->
<div class="code" style="font-family: monospace;">&nbsp; &nbsp; &nbsp; &nbsp;<span class="coMULTI">/* &nbsp;Walk each image and show &nbsp;*/</span><br />
&nbsp; &nbsp; &nbsp; <span class="kw4">int</span> i, last;<br />
&nbsp; &nbsp; &nbsp; ...<br />
&nbsp; &nbsp; &nbsp; <span class="me1">last</span> = <span class="br0">&#40;</span><span class="kw4">int</span><span class="br0">&#41;</span>nitf_List_size<span class="br0">&#40;</span>list<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; <span class="kw1">for</span> <span class="br0">&#40;</span>i = <span class="nu0">0</span>; i &lt; last; i++<span class="br0">&#41;</span><br />
&nbsp; &nbsp; &nbsp; <span class="br0">&#123;</span> <br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;nitf_ListIterator iter = nitf_List_at<span class="br0">&#40;</span>list, i<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;nitf_ImageSegment *segment = <span class="br0">&#40;</span>nitf_ImageSegment *<span class="br0">&#41;</span> nitf_ListIterator_get<span class="br0">&#40;</span>&amp;iter<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;...<br />
&nbsp; &nbsp; &nbsp; &nbsp;<span class="br0">&#125;</span></div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=IterImageSegs15C/grabcode" method="post" id="form_61092f4ded_1">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="IterImageSegs15C" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="%09+++%2F%2A++Walk+each+image+and+show++%2A%2F%0A%09++int+i%2C+last%3B%0A%09++...%0A%09++last+%3D+%28int%29nitf_List_size%28list%29%3B%0A%09++for+%28i+%3D+0%3B+i+%3C+last%3B+i%2B%2B%29%0A%09++%7B+%0A%09%09+++nitf_ListIterator+iter+%3D+nitf_List_at%28list%2C+i%29%3B%0A%09%09+++nitf_ImageSegment+%2Asegment+%3D+%28nitf_ImageSegment+%2A%29+nitf_ListIterator_get%28%26iter%29%3B%0A%09%09+++...%0A%09+++%7D" /></form>
<br />
<br />
This same approach works for other segments as well.  
</div>
