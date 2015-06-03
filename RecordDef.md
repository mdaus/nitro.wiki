<body  >
<div class="page">
The term 'record,' suggests a structure containing a representation of all of the necessary components of a transaction. The Record in NITRO stores the meta-data contained in the NITF. When the NITRO Reader object loads a file, it places meta-data in the Record. Likeweise, when we take our in-memory structures and transfer them back to file, using our writer, the representation we choose is the NITF Record. Here are the key components of a Record:<br />
<br />
<ul><li> <a href="http://nitro-nitf.sourceforge.net/wikka.php?wakka=FileHeaderDef">File Header Representation</a>
</li><li> <a href="http://nitro-nitf.sourceforge.net/wikka.php?wakka=ImageSegmentDef">Image Section Containing Multiple Segments</a>
</li><li> <a class="missingpage" href="http://nitro-nitf.sourceforge.net/wikka.php?wakka=GraphicSegmentDef/edit" title="Create this page">Graphics Section Containing Multiple Segments</a>
</li><li> <a class="missingpage" href="http://nitro-nitf.sourceforge.net/wikka.php?wakka=TextSegmentDef/edit" title="Create this page">Text Section Containing Multiple Segments</a>
</li><li> <a class="missingpage" href="http://nitro-nitf.sourceforge.net/wikka.php?wakka=DESegmentDef/edit" title="Create this page">Data Extension Segments</a>
</li><li> <a class="missingpage" href="http://nitro-nitf.sourceforge.net/wikka.php?wakka=RESegmentDef/edit" title="Create this page">Reserved Extension Segments</a></li></ul>
<br />
You can think of the NITF record as a hierarchical view of the NITF file. The children correspond to actual sections of the file. Where it makes sense, data fields found in headers are stored in fields of objects. For example, the file version, once read from the file, is stored in the <a href="http://nitro-nitf.sourceforge.net/wikka.php?wakka=FileHeaderDef">FileHeader</a> component of that name. When data is variable, such as in <a href="http://nitro-nitf.sourceforge.net/wikka.php?wakka=TreDef">TREs</a>, it may be recovered from the <a href="http://nitro-nitf.sourceforge.net/wikka.php?wakka=HashTableDef">HashTable</a> of a <a href="http://nitro-nitf.sourceforge.net/wikka.php?wakka=TreDef">TRE</a> object, which can be recovered from each segment's <a href="http://nitro-nitf.sourceforge.net/wikka.php?wakka=ExtensionDef">Extension</a> segment.<br />

</div>
</body>
