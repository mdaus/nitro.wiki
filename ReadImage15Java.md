<div class="page">
<!--start GeSHi-->
<div class="code" style="font-family: monospace;"><span class="co2">import nitf.IOHandle;</span><br />
<span class="co2">import nitf.ImageReader;</span><br />
<span class="co2">import nitf.ImageSegment;</span><br />
<span class="co2">import nitf.ImageSubheader;</span><br />
<span class="co2">import nitf.NITFException;</span><br />
<span class="co2">import nitf.Reader;</span><br />
<span class="co2">import nitf.Record;</span><br />
<span class="co2">import nitf.SubWindow;</span><br />
<br />
<span class="kw2">public</span> <span class="kw2">class</span> ReadImageSample<br />
<span class="br0">&#123;</span><br />
<br />
&nbsp; &nbsp; <span class="kw2">public</span> <span class="kw2">static</span> <span class="kw4">void</span> main<span class="br0">&#40;</span><span class="kw3">String</span><span class="br0">&#91;</span><span class="br0">&#93;</span> args<span class="br0">&#41;</span> <span class="kw2">throws</span> NITFException<br />
&nbsp; &nbsp; <span class="br0">&#123;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="kw1">if</span> <span class="br0">&#40;</span>args.<span class="me1">length</span> &lt; <span class="nu0">1</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="br0">&#123;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="kw3">System</span>.<span class="me1">err</span>.<span class="me1">println</span><span class="br0">&#40;</span><span class="st0">&quot;args: &lt;filename&gt;&quot;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="kw3">System</span>.<span class="me1">exit</span><span class="br0">&#40;</span><span class="nu0">0</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="br0">&#125;</span><br />
<br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="kw3">Reader</span> reader = <span class="kw2">new</span> <span class="kw3">Reader</span><span class="br0">&#40;</span><span class="br0">&#41;</span>;<br />
<br />
&nbsp; &nbsp; &nbsp; &nbsp; IOHandle handle = <span class="kw2">new</span> IOHandle<span class="br0">&#40;</span>args<span class="br0">&#91;</span><span class="nu0">0</span><span class="br0">&#93;</span>, IOHandle.<span class="me1">NITF_ACCESS_READONLY</span>,<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; IOHandle.<span class="me1">NITF_OPEN_EXISTING</span><span class="br0">&#41;</span>;<br />
<br />
&nbsp; &nbsp; &nbsp; &nbsp; Record record = reader.<span class="me1">read</span><span class="br0">&#40;</span>handle<span class="br0">&#41;</span>;<br />
<br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="co1">// get the image segments</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; ImageSegment<span class="br0">&#91;</span><span class="br0">&#93;</span> segments = record.<span class="me1">getImages</span><span class="br0">&#40;</span><span class="br0">&#41;</span>;<br />
<br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="co1">// let's read in just the first image</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="kw1">if</span> <span class="br0">&#40;</span>segments.<span class="me1">length</span> &gt; <span class="nu0">0</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="br0">&#123;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ImageSegment segment = segments<span class="br0">&#91;</span><span class="nu0">0</span><span class="br0">&#93;</span>;<br />
<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="co1">// get a new ImageReader</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ImageReader deserializer = reader.<span class="me1">getNewImageReader</span><span class="br0">&#40;</span><span class="nu0">0</span><span class="br0">&#41;</span>;<br />
<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="co1">// get some metadata regarding the image</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; ImageSubheader subheader = segment.<span class="me1">getSubheader</span><span class="br0">&#40;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="kw4">int</span> nBits = subheader.<span class="me1">getNumBitsPerPixel</span><span class="br0">&#40;</span><span class="br0">&#41;</span>.<span class="me1">getIntData</span><span class="br0">&#40;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="kw4">int</span> nBands = subheader.<span class="me1">getNumImageBands</span><span class="br0">&#40;</span><span class="br0">&#41;</span>.<span class="me1">getIntData</span><span class="br0">&#40;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="kw4">int</span> xBands = subheader.<span class="me1">getNumMultispectralImageBands</span><span class="br0">&#40;</span><span class="br0">&#41;</span>.<span class="me1">getIntData</span><span class="br0">&#40;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="co1">// get the number of bands</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; nBands += xBands;<br />
<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="kw4">int</span> nRows = subheader.<span class="me1">getNumRows</span><span class="br0">&#40;</span><span class="br0">&#41;</span>.<span class="me1">getIntData</span><span class="br0">&#40;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="kw4">int</span> nColumns = subheader.<span class="me1">getNumCols</span><span class="br0">&#40;</span><span class="br0">&#41;</span>.<span class="me1">getIntData</span><span class="br0">&#40;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="kw4">int</span> numBytesPerPixel = <span class="br0">&#40;</span><span class="br0">&#40;</span>nBits - <span class="nu0">1</span><span class="br0">&#41;</span> / <span class="nu0">8</span> + <span class="nu0">1</span><span class="br0">&#41;</span>;<br />
<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="kw4">int</span> imageBandSize = nRows * nColumns * numBytesPerPixel;<br />
<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="kw4">byte</span><span class="br0">&#91;</span><span class="br0">&#93;</span><span class="br0">&#91;</span><span class="br0">&#93;</span> buffer = <span class="kw2">new</span> <span class="kw4">byte</span><span class="br0">&#91;</span>nBands<span class="br0">&#93;</span><span class="br0">&#91;</span>imageBandSize<span class="br0">&#93;</span>;<br />
<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="co1">// set the band list</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="kw4">int</span><span class="br0">&#91;</span><span class="br0">&#93;</span> bands = <span class="kw2">new</span> <span class="kw4">int</span><span class="br0">&#91;</span>nBands<span class="br0">&#93;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="kw1">for</span> <span class="br0">&#40;</span><span class="kw4">int</span> i = <span class="nu0">0</span>; i &lt; bands.<span class="me1">length</span>; i++<span class="br0">&#41;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; bands<span class="br0">&#91;</span>i<span class="br0">&#93;</span> = i;<br />
<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="co1">// let's read the entire image in one fell swoop</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; SubWindow imageRequest = <span class="kw2">new</span> SubWindow<span class="br0">&#40;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; imageRequest.<span class="me1">setStartCol</span><span class="br0">&#40;</span><span class="nu0">0</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; imageRequest.<span class="me1">setStartRow</span><span class="br0">&#40;</span><span class="nu0">0</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; imageRequest.<span class="me1">setNumCols</span><span class="br0">&#40;</span>nColumns<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; imageRequest.<span class="me1">setNumRows</span><span class="br0">&#40;</span>nRows<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; imageRequest.<span class="me1">setBandList</span><span class="br0">&#40;</span>bands<span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; imageRequest.<span class="me1">setNumBands</span><span class="br0">&#40;</span>nBands<span class="br0">&#41;</span>;<br />
<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="co1">// read the image data to the buffer</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="kw4">boolean</span> readStatus = deserializer.<span class="me1">read</span><span class="br0">&#40;</span>imageRequest, buffer<span class="br0">&#41;</span>;<br />
<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="co1">// TODO -- do something with the image data now...</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="co1">// you could write it to disk, display it, etc.</span><br />
<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="co1">// be nice and cleanup</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; imageRequest.<span class="me1">destruct</span><span class="br0">&#40;</span><span class="br0">&#41;</span>;<br />
<br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="br0">&#125;</span><br />
<br />
&nbsp; &nbsp; &nbsp; &nbsp; handle.<span class="me1">close</span><span class="br0">&#40;</span><span class="br0">&#41;</span>;<br />
&nbsp; &nbsp; <span class="br0">&#125;</span><br />
<span class="br0">&#125;</span></div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=ReadImage15Java/grabcode" method="post" id="form_61092f4ded">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="ReadImage15Java" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="import+nitf.IOHandle%3B%0Aimport+nitf.ImageReader%3B%0Aimport+nitf.ImageSegment%3B%0Aimport+nitf.ImageSubheader%3B%0Aimport+nitf.NITFException%3B%0Aimport+nitf.Reader%3B%0Aimport+nitf.Record%3B%0Aimport+nitf.SubWindow%3B%0A%0Apublic+class+ReadImageSample%0A%7B%0A%0A%09public+static+void+main%28String%5B%5D+args%29+throws+NITFException%0A%09%7B%0A%09%09if+%28args.length+%3C+1%29%0A%09%09%7B%0A%09%09%09System.err.println%28%22args%3A+%3Cfilename%3E%22%29%3B%0A%09%09%09System.exit%280%29%3B%0A%09%09%7D%0A%0A%09%09Reader+reader+%3D+new+Reader%28%29%3B%0A%0A%09%09IOHandle+handle+%3D+new+IOHandle%28args%5B0%5D%2C+IOHandle.NITF_ACCESS_READONLY%2C%0A%09%09%09%09IOHandle.NITF_OPEN_EXISTING%29%3B%0A%0A%09%09Record+record+%3D+reader.read%28handle%29%3B%0A%0A%09%09%2F%2F+get+the+image+segments%0A%09%09ImageSegment%5B%5D+segments+%3D+record.getImages%28%29%3B%0A%0A%09%09%2F%2F+let%27s+read+in+just+the+first+image%0A%09%09if+%28segments.length+%3E+0%29%0A%09%09%7B%0A%09%09%09ImageSegment+segment+%3D+segments%5B0%5D%3B%0A%0A%09%09%09%2F%2F+get+a+new+ImageReader%0A%09%09%09ImageReader+deserializer+%3D+reader.getNewImageReader%280%29%3B%0A%0A%09%09%09%2F%2F+get+some+metadata+regarding+the+image%0A%09%09%09ImageSubheader+subheader+%3D+segment.getSubheader%28%29%3B%0A%09%09%09int+nBits+%3D+subheader.getNumBitsPerPixel%28%29.getIntData%28%29%3B%0A%09%09%09int+nBands+%3D+subheader.getNumImageBands%28%29.getIntData%28%29%3B%0A%09%09%09int+xBands+%3D+subheader.getNumMultispectralImageBands%28%29.getIntData%28%29%3B%0A%09%09%09%2F%2F+get+the+number+of+bands%0A%09%09%09nBands+%2B%3D+xBands%3B%0A%0A%09%09%09int+nRows+%3D+subheader.getNumRows%28%29.getIntData%28%29%3B%0A%09%09%09int+nColumns+%3D+subheader.getNumCols%28%29.getIntData%28%29%3B%0A%09%09%09int+numBytesPerPixel+%3D+%28%28nBits+-+1%29+%2F+8+%2B+1%29%3B%0A%0A%09%09%09int+imageBandSize+%3D+nRows+%2A+nColumns+%2A+numBytesPerPixel%3B%0A%0A%09%09%09byte%5B%5D%5B%5D+buffer+%3D+new+byte%5BnBands%5D%5BimageBandSize%5D%3B%0A%0A%09%09%09%2F%2F+set+the+band+list%0A%09%09%09int%5B%5D+bands+%3D+new+int%5BnBands%5D%3B%0A%09%09%09for+%28int+i+%3D+0%3B+i+%3C+bands.length%3B+i%2B%2B%29%0A%09%09%09%09bands%5Bi%5D+%3D+i%3B%0A%0A%09%09%09%2F%2F+let%27s+read+the+entire+image+in+one+fell+swoop%0A%09%09%09SubWindow+imageRequest+%3D+new+SubWindow%28%29%3B%0A%09%09%09imageRequest.setStartCol%280%29%3B%0A%09%09%09imageRequest.setStartRow%280%29%3B%0A%09%09%09imageRequest.setNumCols%28nColumns%29%3B%0A%09%09%09imageRequest.setNumRows%28nRows%29%3B%0A%09%09%09imageRequest.setBandList%28bands%29%3B%0A%09%09%09imageRequest.setNumBands%28nBands%29%3B%0A%0A%09%09%09%2F%2F+read+the+image+data+to+the+buffer%0A%09%09%09boolean+readStatus+%3D+deserializer.read%28imageRequest%2C+buffer%29%3B%0A%0A%09%09%09%2F%2F+TODO+--+do+something+with+the+image+data+now...%0A%09%09%09%2F%2F+you+could+write+it+to+disk%2C+display+it%2C+etc.%0A%0A%09%09%09%2F%2F+be+nice+and+cleanup%0A%09%09%09imageRequest.destruct%28%29%3B%0A%0A%09%09%7D%0A%0A%09%09handle.close%28%29%3B%0A%09%7D%0A%7D" /></form>
</div>
