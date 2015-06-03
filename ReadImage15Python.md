<div class="page">
Below is the nitf_extract.py test application that comes with the NITRO software.<br />
<br />
<!--start GeSHi-->
<div class="code" style="font-family: monospace;"><span class="kw1">from</span> nitf <span class="kw1">import</span> *<br />
<span class="kw1">import</span> <span class="kw3">os</span>, <span class="kw3">sys</span>, <span class="kw3">logging</span>, <span class="kw3">glob</span><br />
<br />
<span class="kw3">logging</span>.<span class="me1">basicConfig</span><span class="br0">&#40;</span>level=<span class="kw3">logging</span>.<span class="me1">INFO</span>, <br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; format=<span class="st0">'%(asctime)s %(levelname)s %(message)s'</span><span class="br0">&#41;</span><br />
<br />
<br />
<span class="kw1">def</span> extract_image<span class="br0">&#40;</span>subheader, index, imageReader, outDir=<span class="kw2">None</span>, baseName=<span class="kw2">None</span><span class="br0">&#41;</span>:<br />
&nbsp; &nbsp; window = SubWindow<span class="br0">&#40;</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; window.<span class="me1">numRows</span> = subheader<span class="br0">&#91;</span><span class="st0">'numRows'</span><span class="br0">&#93;</span>.<span class="me1">intValue</span><span class="br0">&#40;</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; window.<span class="me1">numCols</span> = subheader<span class="br0">&#91;</span><span class="st0">'numCols'</span><span class="br0">&#93;</span>.<span class="me1">intValue</span><span class="br0">&#40;</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; window.<span class="me1">bandList</span> = <span class="kw2">range</span><span class="br0">&#40;</span>subheader.<span class="me1">getBandCount</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; nbpp = subheader<span class="br0">&#91;</span><span class="st0">'numBitsPerPixel'</span><span class="br0">&#93;</span>.<span class="me1">intValue</span><span class="br0">&#40;</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; bandData = imageReader.<span class="me1">read</span><span class="br0">&#40;</span>window<span class="br0">&#41;</span><br />
&nbsp; &nbsp; <br />
&nbsp; &nbsp; <span class="kw1">if</span> <span class="kw1">not</span> outDir: outDir = <span class="kw3">os</span>.<span class="me1">getcwd</span><span class="br0">&#40;</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; <span class="kw1">if</span> <span class="kw1">not</span> baseName: baseName = <span class="kw3">os</span>.<span class="me1">path</span>.<span class="me1">basename</span><span class="br0">&#40;</span><span class="kw3">os</span>.<span class="me1">tempnam</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; <br />
&nbsp; &nbsp; outNames = <span class="br0">&#91;</span><span class="br0">&#93;</span><br />
&nbsp; &nbsp; <span class="kw1">for</span> band, data <span class="kw1">in</span> <span class="kw2">enumerate</span><span class="br0">&#40;</span>bandData<span class="br0">&#41;</span>:<br />
&nbsp; &nbsp; &nbsp; &nbsp; outName = <span class="st0">'%s_%d__%d_x_%d_%d_band_%d.out'</span> % <span class="br0">&#40;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;baseName, index, window.<span class="me1">numRows</span>, window.<span class="me1">numCols</span>, nbpp, band<span class="br0">&#41;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; outName = <span class="kw3">os</span>.<span class="me1">path</span>.<span class="me1">join</span><span class="br0">&#40;</span>outDir, outName<span class="br0">&#41;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; f = <span class="kw2">open</span><span class="br0">&#40;</span>outName, <span class="st0">'wb'</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; f.<span class="me1">write</span><span class="br0">&#40;</span>data<span class="br0">&#41;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; f.<span class="me1">close</span><span class="br0">&#40;</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; outNames.<span class="me1">append</span><span class="br0">&#40;</span>outName<span class="br0">&#41;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="kw3">logging</span>.<span class="me1">info</span><span class="br0">&#40;</span><span class="st0">'Wrote band data to file %s'</span> % outName<span class="br0">&#41;</span><br />
&nbsp; &nbsp; <span class="kw1">return</span> outNames<br />
<br />
<br />
<br />
<span class="kw1">def</span> extract_images<span class="br0">&#40;</span>fileName, outDir=<span class="kw2">None</span><span class="br0">&#41;</span>:<br />
&nbsp; &nbsp; <span class="kw1">if</span> <span class="kw1">not</span> outDir: outDir = <span class="kw3">os</span>.<span class="me1">getcwd</span><span class="br0">&#40;</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; <span class="kw1">if</span> <span class="kw1">not</span> <span class="kw3">os</span>.<span class="me1">path</span>.<span class="me1">exists</span><span class="br0">&#40;</span>outDir<span class="br0">&#41;</span>: <span class="kw3">os</span>.<span class="me1">makedirs</span><span class="br0">&#40;</span>outDir<span class="br0">&#41;</span><br />
&nbsp; &nbsp; <br />
&nbsp; &nbsp; handle = IOHandle<span class="br0">&#40;</span>fileName<span class="br0">&#41;</span><br />
&nbsp; &nbsp; reader = Reader<span class="br0">&#40;</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; record = reader.<span class="me1">read</span><span class="br0">&#40;</span>handle<span class="br0">&#41;</span><br />
&nbsp; &nbsp; <span class="kw3">logging</span>.<span class="me1">info</span><span class="br0">&#40;</span><span class="st0">'Dumping file: %s'</span> % fileName<span class="br0">&#41;</span><br />
&nbsp; &nbsp; <br />
&nbsp; &nbsp; <span class="kw1">for</span> i, segment <span class="kw1">in</span> <span class="kw2">enumerate</span><span class="br0">&#40;</span>record.<span class="me1">getImages</span><span class="br0">&#40;</span><span class="br0">&#41;</span><span class="br0">&#41;</span>:<br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="kw3">logging</span>.<span class="me1">info</span><span class="br0">&#40;</span><span class="st0">'--- Image [%d] ---'</span> % i<span class="br0">&#41;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; imReader = reader.<span class="me1">newImageReader</span><span class="br0">&#40;</span>i<span class="br0">&#41;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; extract_image<span class="br0">&#40;</span>segment.<span class="me1">subheader</span>, i, imReader, outDir, <span class="kw3">os</span>.<span class="me1">path</span>.<span class="me1">basename</span><span class="br0">&#40;</span>fileName<span class="br0">&#41;</span><span class="br0">&#41;</span><br />
&nbsp; &nbsp; handle.<span class="me1">close</span><span class="br0">&#40;</span><span class="br0">&#41;</span><br />
<br />
<br />
<span class="kw1">if</span> __name__ == <span class="st0">'__main__'</span>:<br />
&nbsp; &nbsp; <span class="kw1">for</span> arg <span class="kw1">in</span> <span class="kw3">sys</span>.<span class="me1">argv</span><span class="br0">&#91;</span><span class="nu0">1</span>:<span class="br0">&#93;</span>:<br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="kw1">if</span> <span class="kw3">os</span>.<span class="me1">path</span>.<span class="me1">isfile</span><span class="br0">&#40;</span>arg<span class="br0">&#41;</span>:<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; extract_images<span class="br0">&#40;</span>arg<span class="br0">&#41;</span><br />
&nbsp; &nbsp; &nbsp; &nbsp; <span class="kw1">elif</span> <span class="kw3">os</span>.<span class="me1">path</span>.<span class="me1">isdir</span><span class="br0">&#40;</span>arg<span class="br0">&#41;</span>:<br />
&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; <span class="kw2">map</span><span class="br0">&#40;</span>extract_images, <span class="kw3">glob</span>.<span class="kw3">glob</span><span class="br0">&#40;</span><span class="kw3">os</span>.<span class="me1">path</span>.<span class="me1">join</span><span class="br0">&#40;</span>arg, <span class="st0">'*.ntf'</span><span class="br0">&#41;</span><span class="br0">&#41;</span> + <span class="kw3">glob</span>.<span class="kw3">glob</span><span class="br0">&#40;</span><span class="kw3">os</span>.<span class="me1">path</span>.<span class="me1">join</span><span class="br0">&#40;</span>arg, <span class="st0">'*.NTF'</span><span class="br0">&#41;</span><span class="br0">&#41;</span><span class="br0">&#41;</span></div>
<!--end GeSHi-->
<form action="http://nitro-nitf.sourceforge.net/wikka.php?wakka=ReadImage15Python/grabcode" method="post" id="form_61092f4ded">
<fieldset class="hidden">
	<input type="hidden" name="wakka" value="ReadImage15Python" />
</fieldset>
<input type="submit" class="grabcode" name="save" value="Grab" title="Download" /><input type="hidden" name="filename" value="" /><input type="hidden" name="code" value="from+nitf+import+%2A%0Aimport+os%2C+sys%2C+logging%2C+glob%0A%0Alogging.basicConfig%28level%3Dlogging.INFO%2C+%0A%09%09%09%09%09format%3D%27%25%28asctime%29s+%25%28levelname%29s+%25%28message%29s%27%29%0A%0A%0Adef+extract_image%28subheader%2C+index%2C+imageReader%2C+outDir%3DNone%2C+baseName%3DNone%29%3A%0A%09window+%3D+SubWindow%28%29%0A%09window.numRows+%3D+subheader%5B%27numRows%27%5D.intValue%28%29%0A%09window.numCols+%3D+subheader%5B%27numCols%27%5D.intValue%28%29%0A%09window.bandList+%3D+range%28subheader.getBandCount%28%29%29%0A%09nbpp+%3D+subheader%5B%27numBitsPerPixel%27%5D.intValue%28%29%0A%09bandData+%3D+imageReader.read%28window%29%0A%09%0A%09if+not+outDir%3A+outDir+%3D+os.getcwd%28%29%0A%09if+not+baseName%3A+baseName+%3D+os.path.basename%28os.tempnam%28%29%29%0A%09%0A%09outNames+%3D+%5B%5D%0A%09for+band%2C+data+in+enumerate%28bandData%29%3A%0A%09%09outName+%3D+%27%25s_%25d__%25d_x_%25d_%25d_band_%25d.out%27+%25+%28%0A%09%09%09+baseName%2C+index%2C+window.numRows%2C+window.numCols%2C+nbpp%2C+band%29%0A%09%09outName+%3D+os.path.join%28outDir%2C+outName%29%0A%09%09f+%3D+open%28outName%2C+%27wb%27%29%0A%09%09f.write%28data%29%0A%09%09f.close%28%29%0A%09%09outNames.append%28outName%29%0A%09%09logging.info%28%27Wrote+band+data+to+file+%25s%27+%25+outName%29%0A%09return+outNames%0A%0A%0A%0Adef+extract_images%28fileName%2C+outDir%3DNone%29%3A%0A%09if+not+outDir%3A+outDir+%3D+os.getcwd%28%29%0A%09if+not+os.path.exists%28outDir%29%3A+os.makedirs%28outDir%29%0A%09%0A%09handle+%3D+IOHandle%28fileName%29%0A%09reader+%3D+Reader%28%29%0A%09record+%3D+reader.read%28handle%29%0A%09logging.info%28%27Dumping+file%3A+%25s%27+%25+fileName%29%0A%09%0A%09for+i%2C+segment+in+enumerate%28record.getImages%28%29%29%3A%0A%09%09logging.info%28%27---+Image+%5B%25d%5D+---%27+%25+i%29%0A%09%09imReader+%3D+reader.newImageReader%28i%29%0A%09%09extract_image%28segment.subheader%2C+i%2C+imReader%2C+outDir%2C+os.path.basename%28fileName%29%29%0A%09handle.close%28%29%0A%0A%0Aif+__name__+%3D%3D+%27__main__%27%3A%0A%09for+arg+in+sys.argv%5B1%3A%5D%3A%0A%09%09if+os.path.isfile%28arg%29%3A%0A%09%09%09extract_images%28arg%29%0A%09%09elif+os.path.isdir%28arg%29%3A%0A%09%09%09map%28extract_images%2C+glob.glob%28os.path.join%28arg%2C+%27%2A.ntf%27%29%29+%2B+glob.glob%28os.path.join%28arg%2C+%27%2A.NTF%27%29%29%29" /></form>
</div>
