|  
 <font color="#ffffff" face="helvetica, arial"> 
<big><big>**nitf**</big></big></font> | <font color="#ffffff" face="helvetica, arial">[index](.)
[Source Code](http://nitro-nitf.svn.sourceforge.net/viewvc/nitro-nitf/trunk/python/nitf/src/main/python/nitf/__init__.py?view=markup)</font> |

<tt>* =========================================================================
 * This file is part of NITRO
 * =========================================================================
 * 
 * (C) Copyright 2004 - 2008, General Dynamics - Advanced Information Systems
 *
 * NITRO is free software; you can redistribute it and/or modify
 * it under the terms of the GNU Lesser General Public License as published by
 * the Free Software Foundation; either version 3 of the License, or
 * (at your option) any later version.
 *
 * This program is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 * GNU Lesser General Public License for more details.
 *
 * You should have received a copy of the GNU Lesser General Public 
 * License along with this program; if not, If not, 
 * see <[http://www.gnu.org/licenses/](http://www.gnu.org/licenses/)>.
 *
 *</tt>

|  
 <font color="#ffffff" face="helvetica, arial"><big>**Package Contents**</big></font> |

| [_nitropy](nitf._nitropy.html)
 | [nitropy](nitf.nitropy.html)
 |

 |

|  
 <font color="#ffffff" face="helvetica, arial"><big>**Classes**</big></font> |


<dt><font face="helvetica, arial">[ComponentInfo](nitf.html#ComponentInfo)</font></dt>

<dt><font face="helvetica, arial">[DataSource](nitf.html#DataSource)</font></dt>

&nbsp;&nbsp;&nbsp;&nbsp;<font face="helvetica, arial">[BandSource](nitf.html#BandSource)</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font face="helvetica, arial">[FileBandSource](nitf.html#FileBandSource)</font><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font face="helvetica, arial">[MemoryBandSource](nitf.html#MemoryBandSource)</font>


<dt><font face="helvetica, arial">[DownSampler](nitf.html#DownSampler)</font></dt>

<dd>

<dl>

<dt><font face="helvetica, arial">[MaxDownSampler](nitf.html#MaxDownSampler)</font></dt>

<dt><font face="helvetica, arial">[PixelSkipDownSampler](nitf.html#PixelSkipDownSampler)</font></dt>

</dl>

</dd>

<dt><font face="helvetica, arial">[Extensions](nitf.html#Extensions)</font></dt>

<dt><font face="helvetica, arial">[Field](nitf.html#Field)</font></dt>

<dt><font face="helvetica, arial">[FieldHeader](nitf.html#FieldHeader)</font></dt>

<dd>

<dl>

<dt><font face="helvetica, arial">[FileSecurity](nitf.html#FileSecurity)</font></dt>

<dt><font face="helvetica, arial">[Header](nitf.html#Header)</font></dt>

<dd>

<dl>

<dt><font face="helvetica, arial">[DESubheader](nitf.html#DESubheader)</font></dt>

<dt><font face="helvetica, arial">[FileHeader](nitf.html#FileHeader)</font></dt>

<dt><font face="helvetica, arial">[GraphicSubheader](nitf.html#GraphicSubheader)</font></dt>

<dt><font face="helvetica, arial">[ImageSubheader](nitf.html#ImageSubheader)</font></dt>

<dt><font face="helvetica, arial">[LabelSubheader](nitf.html#LabelSubheader)</font></dt>

<dt><font face="helvetica, arial">[RESubheader](nitf.html#RESubheader)</font></dt>

<dt><font face="helvetica, arial">[TextSubheader](nitf.html#TextSubheader)</font></dt>

</dl>

</dd>

</dl>

</dd>

<dt><font face="helvetica, arial">[IOHandle](nitf.html#IOHandle)</font></dt>

<dt><font face="helvetica, arial">[ImageReader](nitf.html#ImageReader)</font></dt>

<dt><font face="helvetica, arial">[ImageSource](nitf.html#ImageSource)</font></dt>

<dt><font face="helvetica, arial">[ImageWriter](nitf.html#ImageWriter)</font></dt>

<dt><font face="helvetica, arial">[PluginRegistry](nitf.html#PluginRegistry)</font></dt>

<dt><font face="helvetica, arial">[Reader](nitf.html#Reader)</font></dt>

<dt><font face="helvetica, arial">[Record](nitf.html#Record)</font></dt>

<dt><font face="helvetica, arial">[RecordSegment](nitf.html#RecordSegment)</font></dt>

<dd>

<dl>

<dt><font face="helvetica, arial">[DESegment](nitf.html#DESegment)</font></dt>

<dt><font face="helvetica, arial">[GraphicSegment](nitf.html#GraphicSegment)</font></dt>

<dt><font face="helvetica, arial">[ImageSegment](nitf.html#ImageSegment)</font></dt>

<dt><font face="helvetica, arial">[LabelSegment](nitf.html#LabelSegment)</font></dt>

<dt><font face="helvetica, arial">[RESegment](nitf.html#RESegment)</font></dt>

<dt><font face="helvetica, arial">[TextSegment](nitf.html#TextSegment)</font></dt>

</dl>

</dd>

<dt><font face="helvetica, arial">[SegmentReader](nitf.html#SegmentReader)</font></dt>

<dt><font face="helvetica, arial">[SegmentSource](nitf.html#SegmentSource)</font></dt>

<dd>

<dl>

<dt><font face="helvetica, arial">[FileSegmentSource](nitf.html#FileSegmentSource)</font></dt>

<dt><font face="helvetica, arial">[MemorySegmentSource](nitf.html#MemorySegmentSource)</font></dt>

</dl>

</dd>

<dt><font face="helvetica, arial">[SegmentWriter](nitf.html#SegmentWriter)</font></dt>

<dt><font face="helvetica, arial">[SubWindow](nitf.html#SubWindow)</font></dt>

<dt><font face="helvetica, arial">[TRE](nitf.html#TRE)</font></dt>

<dt><font face="helvetica, arial">[Writer](nitf.html#Writer)</font></dt>

</dl>

|  
 <font color="#000000" face="helvetica, arial"><a name="BandSource">class **BandSource**</a>([DataSource](nitf.html#DataSource))</font> |
 <tt>Base [BandSource](#BandSource) class
 </tt> |
 Methods defined here:

<dl>

<dt><a name="BandSource-__del__">**__del__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="BandSource-__init__">**__init__**</a>(self, ref)</dt>

</dl>

* * *

Methods inherited from [DataSource](nitf.html#DataSource):

<dl>

<dt><a name="BandSource-read">**read**</a>(self, size)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="ComponentInfo">class **ComponentInfo**</a></font> |
 Methods defined here:

<dl>

<dt><a name="ComponentInfo-__init__">**__init__**</a>(self, ref)</dt>

</dl>

<dl>

<dt><a name="ComponentInfo-__str__">**__str__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="ComponentInfo-getDataLength">**getDataLength**</a>(self)</dt>

</dl>

<dl>

<dt><a name="ComponentInfo-getHeaderLength">**getHeaderLength**</a>(self)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="DESegment">class **DESegment**</a>([RecordSegment](nitf.html#RecordSegment))</font> |
 <tt>#NITF [DESegment](#DESegment) class
 </tt> |
 Methods defined here:

<dl>

<dt><a name="DESegment-__init__">**__init__**</a>(self, ref)</dt>

</dl>

* * *

Methods inherited from [RecordSegment](nitf.html#RecordSegment):

<dl>

<dt><a name="DESegment-__getitem__">**__getitem__**</a>(self, key)</dt>

<dd><tt>Forward to the SubHeader</tt></dd>

</dl>

<dl>

<dt><a name="DESegment-__str__">**__str__**</a>(self)</dt>

<dd><tt>Forward to the SubHeader</tt></dd>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="DESubheader">class **DESubheader**</a>([Header](nitf.html#Header))</font> |
 <tt>#NITF [DESubheader](#DESubheader) class
 </tt> |

<dl>

<dt>Method resolution order:</dt>

<dd>[DESubheader](nitf.html#DESubheader)</dd>

<dd>[Header](nitf.html#Header)</dd>

<dd>[FieldHeader](nitf.html#FieldHeader)</dd>

</dl>

* * *

Methods inherited from [Header](nitf.html#Header):

<dl>

<dt><a name="DESubheader-__init__">**__init__**</a>(self, ref, field_list<font color="#909090">=None</font>)</dt>

</dl>

<dl>

<dt><a name="DESubheader-__iter__">**__iter__**</a>(self)</dt>

</dl>

* * *

Methods inherited from [FieldHeader](nitf.html#FieldHeader):

<dl>

<dt><a name="DESubheader-__contains__">**__contains__**</a>(self, key)</dt>

</dl>

<dl>

<dt><a name="DESubheader-__getitem__">**__getitem__**</a>(self, key)</dt>

<dd><tt>Provide container get</tt></dd>

</dl>

<dl>

<dt><a name="DESubheader-__setitem__">**__setitem__**</a>(self, key, value)</dt>

<dd><tt>Provide the container 'set' functionality</tt></dd>

</dl>

<dl>

<dt><a name="DESubheader-__str__">**__str__**</a>(self)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="DataSource">class **DataSource**</a></font> |
 <tt>Base [DataSource](#DataSource) class
 </tt> |
 Methods defined here:

<dl>

<dt><a name="DataSource-__del__">**__del__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="DataSource-__init__">**__init__**</a>(self, ref)</dt>

</dl>

<dl>

<dt><a name="DataSource-read">**read**</a>(self, size)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="DownSampler">class **DownSampler**</a></font> |
 <tt>Base [DownSampler](#DownSampler) class
 </tt> |
 Methods defined here:

<dl>

<dt><a name="DownSampler-__del__">**__del__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="DownSampler-__init__">**__init__**</a>(self, ref)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="Extensions">class **Extensions**</a></font> |
 <tt>[TRE](#TRE) [Extensions](#Extensions)
 </tt> |
 Methods defined here:

<dl>

<dt><a name="Extensions-__call__">**__call__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="Extensions-__getitem__">**__getitem__**</a>(self, key)</dt>

</dl>

<dl>

<dt><a name="Extensions-__init__">**__init__**</a>(self, ref)</dt>

</dl>

<dl>

<dt><a name="Extensions-__iter__">**__iter__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="Extensions-__len__">**__len__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="Extensions-append">**append**</a>(self, tre)</dt>

<dd><tt>appends the given [TRE](#TRE) to this [Extensions](#Extensions) object</tt></dd>

</dl>

<dl>

<dt><a name="Extensions-removeTREsByName">**removeTREsByName**</a>(self, tag)</dt>

<dd><tt>removes all TREs with the given name</tt></dd>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="Field">class **Field**</a></font> |
 <tt>#NITF [Field](#Field) object
 </tt> |
 Methods defined here:

<dl>

<dt><a name="Field-__init__">**__init__**</a>(self, ref)</dt>

</dl>

<dl>

<dt><a name="Field-__int__">**__int__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="Field-__str__">**__str__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="Field-getLength">**getLength**</a>(self)</dt>

</dl>

<dl>

<dt><a name="Field-getString">**getString**</a>(self)</dt>

</dl>

<dl>

<dt><a name="Field-intValue">**intValue**</a>(self)</dt>

</dl>

<dl>

<dt><a name="Field-setString">**setString**</a>(self, data)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="FieldHeader">class **FieldHeader**</a></font> |
 <tt>Base class for any [Header](#Header) that has fields

 This provides list-based get access to the fields

 e.g.
 >>> numImages = header['numImages']
 </tt> |
 Methods defined here:

<dl>

<dt><a name="FieldHeader-__contains__">**__contains__**</a>(self, key)</dt>

</dl>

<dl>

<dt><a name="FieldHeader-__getitem__">**__getitem__**</a>(self, key)</dt>

<dd><tt>Provide container get</tt></dd>

</dl>

<dl>

<dt><a name="FieldHeader-__init__">**__init__**</a>(self, ref, field_list<font color="#909090">=None</font>)</dt>

</dl>

<dl>

<dt><a name="FieldHeader-__iter__">**__iter__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="FieldHeader-__setitem__">**__setitem__**</a>(self, key, value)</dt>

<dd><tt>Provide the container 'set' functionality</tt></dd>

</dl>

<dl>

<dt><a name="FieldHeader-__str__">**__str__**</a>(self)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="FileBandSource">class **FileBandSource**</a>([BandSource](nitf.html#BandSource))</font> |
 <tt>[BandSource](#BandSource) derived from an [IOHandle](#IOHandle)
 </tt> |

<dl>

<dt>Method resolution order:</dt>

<dd>[FileBandSource](nitf.html#FileBandSource)</dd>

<dd>[BandSource](nitf.html#BandSource)</dd>

<dd>[DataSource](nitf.html#DataSource)</dd>

</dl>

* * *

Methods defined here:

<dl>

<dt><a name="FileBandSource-__init__">**__init__**</a>(self, handle, start<font color="#909090">=0</font>, nbpp<font color="#909090">=1</font>, pixelskip<font color="#909090">=0</font>)</dt>

</dl>

* * *

Methods inherited from [BandSource](nitf.html#BandSource):

<dl>

<dt><a name="FileBandSource-__del__">**__del__**</a>(self)</dt>

</dl>

* * *

Methods inherited from [DataSource](nitf.html#DataSource):

<dl>

<dt><a name="FileBandSource-read">**read**</a>(self, size)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="FileHeader">class **FileHeader**</a>([Header](nitf.html#Header))</font> |
 <tt>The [FileHeader](#FileHeader) class

 Besides having list-based access to its fields, this class
 also provides list-based access to its componentInfos.

 Supported keys are (case-insensitive):
     imageInfo, graphicInfo, textInfo, labelInfo, dataExtensionInfo, reservedExtensionInfo

 e.g.
 >>> infoList = header['imageinfo']
 >>> #print the first component info object
 >>> print infoList[0]
 </tt> |

<dl>

<dt>Method resolution order:</dt>

<dd>[FileHeader](nitf.html#FileHeader)</dd>

<dd>[Header](nitf.html#Header)</dd>

<dd>[FieldHeader](nitf.html#FieldHeader)</dd>

</dl>

* * *

Methods defined here:

<dl>

<dt><a name="FileHeader-__getitem__">**__getitem__**</a>(self, key)</dt>

</dl>

<dl>

<dt><a name="FileHeader-__init__">**__init__**</a>(self, ref)</dt>

</dl>

<dl>

<dt><a name="FileHeader-__iter__">**__iter__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="FileHeader-getComponentInfo">**getComponentInfo**</a>(self, type, index)</dt>

</dl>

<dl>

<dt><a name="FileHeader-getComponentInfos">**getComponentInfos**</a>(self, type)</dt>

</dl>

<dl>

<dt><a name="FileHeader-getUDHD">**getUDHD**</a>(self)</dt>

</dl>

<dl>

<dt><a name="FileHeader-getXHD">**getXHD**</a>(self)</dt>

</dl>

* * *

Methods inherited from [FieldHeader](nitf.html#FieldHeader):

<dl>

<dt><a name="FileHeader-__contains__">**__contains__**</a>(self, key)</dt>

</dl>

<dl>

<dt><a name="FileHeader-__setitem__">**__setitem__**</a>(self, key, value)</dt>

<dd><tt>Provide the container 'set' functionality</tt></dd>

</dl>

<dl>

<dt><a name="FileHeader-__str__">**__str__**</a>(self)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="FileSecurity">class **FileSecurity**</a>([FieldHeader](nitf.html#FieldHeader))</font> |
 <tt>#NITF [FileSecurity](#FileSecurity) class
 </tt> |
 Methods defined here:

<dl>

<dt><a name="FileSecurity-__iter__">**__iter__**</a>(self)</dt>

</dl>

* * *

Methods inherited from [FieldHeader](nitf.html#FieldHeader):

<dl>

<dt><a name="FileSecurity-__contains__">**__contains__**</a>(self, key)</dt>

</dl>

<dl>

<dt><a name="FileSecurity-__getitem__">**__getitem__**</a>(self, key)</dt>

<dd><tt>Provide container get</tt></dd>

</dl>

<dl>

<dt><a name="FileSecurity-__init__">**__init__**</a>(self, ref, field_list<font color="#909090">=None</font>)</dt>

</dl>

<dl>

<dt><a name="FileSecurity-__setitem__">**__setitem__**</a>(self, key, value)</dt>

<dd><tt>Provide the container 'set' functionality</tt></dd>

</dl>

<dl>

<dt><a name="FileSecurity-__str__">**__str__**</a>(self)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="FileSegmentSource">class **FileSegmentSource**</a>([SegmentSource](nitf.html#SegmentSource))</font> |
 <tt>[SegmentSource](#SegmentSource) derived from an [IOHandle](#IOHandle)
 </tt> |
 Methods defined here:

<dl>

<dt><a name="FileSegmentSource-__init__">**__init__**</a>(self, handle, start<font color="#909090">=0</font>, byteSkip<font color="#909090">=0</font>)</dt>

</dl>

* * *

Methods inherited from [SegmentSource](nitf.html#SegmentSource):

<dl>

<dt><a name="FileSegmentSource-__del__">**__del__**</a>(self)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="GraphicSegment">class **GraphicSegment**</a>([RecordSegment](nitf.html#RecordSegment))</font> |
 <tt>#NITF [GraphicSegment](#GraphicSegment) class
 </tt> |
 Methods defined here:

<dl>

<dt><a name="GraphicSegment-__init__">**__init__**</a>(self, ref)</dt>

</dl>

* * *

Methods inherited from [RecordSegment](nitf.html#RecordSegment):

<dl>

<dt><a name="GraphicSegment-__getitem__">**__getitem__**</a>(self, key)</dt>

<dd><tt>Forward to the SubHeader</tt></dd>

</dl>

<dl>

<dt><a name="GraphicSegment-__str__">**__str__**</a>(self)</dt>

<dd><tt>Forward to the SubHeader</tt></dd>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="GraphicSubheader">class **GraphicSubheader**</a>([Header](nitf.html#Header))</font> |
 <tt>#NITF [GraphicSubheader](#GraphicSubheader) class
 </tt> |

<dl>

<dt>Method resolution order:</dt>

<dd>[GraphicSubheader](nitf.html#GraphicSubheader)</dd>

<dd>[Header](nitf.html#Header)</dd>

<dd>[FieldHeader](nitf.html#FieldHeader)</dd>

</dl>

* * *

Methods defined here:

<dl>

<dt><a name="GraphicSubheader-getXHD">**getXHD**</a>(self)</dt>

</dl>

* * *

Methods inherited from [Header](nitf.html#Header):

<dl>

<dt><a name="GraphicSubheader-__init__">**__init__**</a>(self, ref, field_list<font color="#909090">=None</font>)</dt>

</dl>

<dl>

<dt><a name="GraphicSubheader-__iter__">**__iter__**</a>(self)</dt>

</dl>

* * *

Methods inherited from [FieldHeader](nitf.html#FieldHeader):

<dl>

<dt><a name="GraphicSubheader-__contains__">**__contains__**</a>(self, key)</dt>

</dl>

<dl>

<dt><a name="GraphicSubheader-__getitem__">**__getitem__**</a>(self, key)</dt>

<dd><tt>Provide container get</tt></dd>

</dl>

<dl>

<dt><a name="GraphicSubheader-__setitem__">**__setitem__**</a>(self, key, value)</dt>

<dd><tt>Provide the container 'set' functionality</tt></dd>

</dl>

<dl>

<dt><a name="GraphicSubheader-__str__">**__str__**</a>(self)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="Header">class **Header**</a>([FieldHeader](nitf.html#FieldHeader))</font> |
 <tt>#base class for actual NITF headers
 </tt> |
 Methods defined here:

<dl>

<dt><a name="Header-__init__">**__init__**</a>(self, ref, field_list<font color="#909090">=None</font>)</dt>

</dl>

<dl>

<dt><a name="Header-__iter__">**__iter__**</a>(self)</dt>

</dl>

* * *

Methods inherited from [FieldHeader](nitf.html#FieldHeader):

<dl>

<dt><a name="Header-__contains__">**__contains__**</a>(self, key)</dt>

</dl>

<dl>

<dt><a name="Header-__getitem__">**__getitem__**</a>(self, key)</dt>

<dd><tt>Provide container get</tt></dd>

</dl>

<dl>

<dt><a name="Header-__setitem__">**__setitem__**</a>(self, key, value)</dt>

<dd><tt>Provide the container 'set' functionality</tt></dd>

</dl>

<dl>

<dt><a name="Header-__str__">**__str__**</a>(self)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="IOHandle">class **IOHandle**</a></font> |
 <tt>The [IOHandle](#IOHandle) class.
 </tt> |
 Methods defined here:

<dl>

<dt><a name="IOHandle-__del__">**__del__**</a>(self)</dt>

<dd><tt>#close the handle</tt></dd>

</dl>

<dl>

<dt><a name="IOHandle-__init__">**__init__**</a>(self, filename, accessFlags<font color="#909090">=1</font>, createFlags<font color="#909090">=13</font>)</dt>

</dl>

<dl>

<dt><a name="IOHandle-close">**close**</a>(self)</dt>

</dl>

<dl>

<dt><a name="IOHandle-write">**write**</a>(self, data, size<font color="#909090">=-1</font>)</dt>

</dl>

* * *

Data and other attributes defined here:

<dl>

<dt>

</dl>

<dl>

<dt>

</dl>

<dl>

<dt>

</dl>

<dl>

<dt>

</dl>

<dl>

<dt>

</dl>

<dl>

<dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="ImageReader">class **ImageReader**</a></font> |
 <tt>The [ImageReader](#ImageReader) object

 This is created by calling [Reader](#Reader).newImageReader()
 </tt> |
 Methods defined here:

<dl>

<dt><a name="ImageReader-__del__">**__del__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="ImageReader-__init__">**__init__**</a>(self, ref, nbpp)</dt>

</dl>

<dl>

<dt><a name="ImageReader-read">**read**</a>(self, window, downsampler<font color="#909090">=None</font>)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="ImageSegment">class **ImageSegment**</a>([RecordSegment](nitf.html#RecordSegment))</font> |
 <tt>#NITF [ImageSegment](#ImageSegment) class
 </tt> |
 Methods defined here:

<dl>

<dt><a name="ImageSegment-__init__">**__init__**</a>(self, ref)</dt>

</dl>

<dl>

<dt><a name="ImageSegment-addBands">**addBands**</a>(self, num<font color="#909090">=1</font>)</dt>

<dd><tt>adds the specified number of bands to the image</tt></dd>

</dl>

* * *

Methods inherited from [RecordSegment](nitf.html#RecordSegment):

<dl>

<dt><a name="ImageSegment-__getitem__">**__getitem__**</a>(self, key)</dt>

<dd><tt>Forward to the SubHeader</tt></dd>

</dl>

<dl>

<dt><a name="ImageSegment-__str__">**__str__**</a>(self)</dt>

<dd><tt>Forward to the SubHeader</tt></dd>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="ImageSource">class **ImageSource**</a></font> |
 Methods defined here:

<dl>

<dt><a name="ImageSource-__call__">**__call__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="ImageSource-__del__">**__del__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="ImageSource-__init__">**__init__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="ImageSource-__iter__">**__iter__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="ImageSource-addBand">**addBand**</a>(self, band)</dt>

</dl>

<dl>

<dt><a name="ImageSource-getBand">**getBand**</a>(self, index)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="ImageSubheader">class **ImageSubheader**</a>([Header](nitf.html#Header))</font> |
 <tt>#NITF [ImageSubheader](#ImageSubheader) class
 </tt> |

<dl>

<dt>Method resolution order:</dt>

<dd>[ImageSubheader](nitf.html#ImageSubheader)</dd>

<dd>[Header](nitf.html#Header)</dd>

<dd>[FieldHeader](nitf.html#FieldHeader)</dd>

</dl>

* * *

Methods defined here:

<dl>

<dt><a name="ImageSubheader-__init__">**__init__**</a>(self, ref)</dt>

</dl>

<dl>

<dt><a name="ImageSubheader-__iter__">**__iter__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="ImageSubheader-getBandCount">**getBandCount**</a>(self)</dt>

</dl>

<dl>

<dt><a name="ImageSubheader-getComments">**getComments**</a>(self)</dt>

</dl>

<dl>

<dt><a name="ImageSubheader-getUDHD">**getUDHD**</a>(self)</dt>

</dl>

<dl>

<dt><a name="ImageSubheader-getXHD">**getXHD**</a>(self)</dt>

</dl>

<dl>

<dt><a name="ImageSubheader-insertComment">**insertComment**</a>(self, comment, index<font color="#909090">=-1</font>)</dt>

<dd><tt>Inserts a comment. By default, adds it to the end</tt></dd>

</dl>

<dl>

<dt><a name="ImageSubheader-removeComment">**removeComment**</a>(self, index)</dt>

<dd><tt>Removes the comment at the specified index. If index is out of bounds, nothing is done</tt></dd>

</dl>

* * *

Methods inherited from [FieldHeader](nitf.html#FieldHeader):

<dl>

<dt><a name="ImageSubheader-__contains__">**__contains__**</a>(self, key)</dt>

</dl>

<dl>

<dt><a name="ImageSubheader-__getitem__">**__getitem__**</a>(self, key)</dt>

<dd><tt>Provide container get</tt></dd>

</dl>

<dl>

<dt><a name="ImageSubheader-__setitem__">**__setitem__**</a>(self, key, value)</dt>

<dd><tt>Provide the container 'set' functionality</tt></dd>

</dl>

<dl>

<dt><a name="ImageSubheader-__str__">**__str__**</a>(self)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="ImageWriter">class **ImageWriter**</a></font> |
 Methods defined here:

<dl>

<dt><a name="ImageWriter-__del__">**__del__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="ImageWriter-__init__">**__init__**</a>(self, ref)</dt>

</dl>

<dl>

<dt><a name="ImageWriter-attachSource">**attachSource**</a>(self, imagesource)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="LabelSegment">class **LabelSegment**</a>([RecordSegment](nitf.html#RecordSegment))</font> |
 <tt>#NITF [LabelSegment](#LabelSegment) class
 </tt> |
 Methods defined here:

<dl>

<dt><a name="LabelSegment-__init__">**__init__**</a>(self, ref)</dt>

</dl>

* * *

Methods inherited from [RecordSegment](nitf.html#RecordSegment):

<dl>

<dt><a name="LabelSegment-__getitem__">**__getitem__**</a>(self, key)</dt>

<dd><tt>Forward to the SubHeader</tt></dd>

</dl>

<dl>

<dt><a name="LabelSegment-__str__">**__str__**</a>(self)</dt>

<dd><tt>Forward to the SubHeader</tt></dd>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="LabelSubheader">class **LabelSubheader**</a>([Header](nitf.html#Header))</font> |
 <tt>#NITF [LabelSubheader](#LabelSubheader) class
 </tt> |

<dl>

<dt>Method resolution order:</dt>

<dd>[LabelSubheader](nitf.html#LabelSubheader)</dd>

<dd>[Header](nitf.html#Header)</dd>

<dd>[FieldHeader](nitf.html#FieldHeader)</dd>

</dl>

* * *

Methods inherited from [Header](nitf.html#Header):

<dl>

<dt><a name="LabelSubheader-__init__">**__init__**</a>(self, ref, field_list<font color="#909090">=None</font>)</dt>

</dl>

<dl>

<dt><a name="LabelSubheader-__iter__">**__iter__**</a>(self)</dt>

</dl>

* * *

Methods inherited from [FieldHeader](nitf.html#FieldHeader):

<dl>

<dt><a name="LabelSubheader-__contains__">**__contains__**</a>(self, key)</dt>

</dl>

<dl>

<dt><a name="LabelSubheader-__getitem__">**__getitem__**</a>(self, key)</dt>

<dd><tt>Provide container get</tt></dd>

</dl>

<dl>

<dt><a name="LabelSubheader-__setitem__">**__setitem__**</a>(self, key, value)</dt>

<dd><tt>Provide the container 'set' functionality</tt></dd>

</dl>

<dl>

<dt><a name="LabelSubheader-__str__">**__str__**</a>(self)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="MaxDownSampler">class **MaxDownSampler**</a>([DownSampler](nitf.html#DownSampler))</font> |
 <tt>Max [DownSampler](#DownSampler) class
 </tt> |
 Methods defined here:

<dl>

<dt><a name="MaxDownSampler-__init__">**__init__**</a>(self, rowSkip<font color="#909090">=1</font>, colSkip<font color="#909090">=1</font>)</dt>

<dd><tt>Default row and column skips are 1, meaning no downsampling</tt></dd>

</dl>

* * *

Methods inherited from [DownSampler](nitf.html#DownSampler):

<dl>

<dt><a name="MaxDownSampler-__del__">**__del__**</a>(self)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="MemoryBandSource">class **MemoryBandSource**</a>([BandSource](nitf.html#BandSource))</font> |
 <tt>[BandSource](#BandSource) derived from memory
 </tt> |

<dl>

<dt>Method resolution order:</dt>

<dd>[MemoryBandSource](nitf.html#MemoryBandSource)</dd>

<dd>[BandSource](nitf.html#BandSource)</dd>

<dd>[DataSource](nitf.html#DataSource)</dd>

</dl>

* * *

Methods defined here:

<dl>

<dt><a name="MemoryBandSource-__init__">**__init__**</a>(self, data, size<font color="#909090">=-1</font>, start<font color="#909090">=0</font>, nbpp<font color="#909090">=1</font>, pixelskip<font color="#909090">=0</font>)</dt>

</dl>

* * *

Methods inherited from [BandSource](nitf.html#BandSource):

<dl>

<dt><a name="MemoryBandSource-__del__">**__del__**</a>(self)</dt>

</dl>

* * *

Methods inherited from [DataSource](nitf.html#DataSource):

<dl>

<dt><a name="MemoryBandSource-read">**read**</a>(self, size)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="MemorySegmentSource">class **MemorySegmentSource**</a>([SegmentSource](nitf.html#SegmentSource))</font> |
 <tt>[SegmentSource](#SegmentSource) derived from memory
 </tt> |
 Methods defined here:

<dl>

<dt><a name="MemorySegmentSource-__init__">**__init__**</a>(self, data, size<font color="#909090">=-1</font>, start<font color="#909090">=0</font>, byteSkip<font color="#909090">=0</font>)</dt>

</dl>

* * *

Methods inherited from [SegmentSource](nitf.html#SegmentSource):

<dl>

<dt><a name="MemorySegmentSource-__del__">**__del__**</a>(self)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="PixelSkipDownSampler">class **PixelSkipDownSampler**</a>([DownSampler](nitf.html#DownSampler))</font> |
 <tt>PixelSkip [DownSampler](#DownSampler) class
 </tt> |
 Methods defined here:

<dl>

<dt><a name="PixelSkipDownSampler-__init__">**__init__**</a>(self, rowSkip<font color="#909090">=1</font>, colSkip<font color="#909090">=1</font>)</dt>

<dd><tt>Default row and column skips are 1, meaning no downsampling</tt></dd>

</dl>

* * *

Methods inherited from [DownSampler](nitf.html#DownSampler):

<dl>

<dt><a name="PixelSkipDownSampler-__del__">**__del__**</a>(self)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="PluginRegistry">class **PluginRegistry**</a></font> |
 Methods defined here:

<dl>

<dt><a name="PluginRegistry-__init__">**__init__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="PluginRegistry-canHandleTRE">**canHandleTRE**</a>(self, tre_name)</dt>

</dl>

* * *

Static methods defined here:

<dl>

<dt><a name="PluginRegistry-instance">**instance**</a>()</dt>

</dl>

<dl>

<dt><a name="PluginRegistry-loadDir">**loadDir**</a>(dirname)</dt>

<dd><tt>Loads any plugins in the given directory</tt></dd>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="RESegment">class **RESegment**</a>([RecordSegment](nitf.html#RecordSegment))</font> |
 <tt>#NITF [RESegment](#RESegment) class
 </tt> |
 Methods defined here:

<dl>

<dt><a name="RESegment-__init__">**__init__**</a>(self, ref)</dt>

</dl>

* * *

Methods inherited from [RecordSegment](nitf.html#RecordSegment):

<dl>

<dt><a name="RESegment-__getitem__">**__getitem__**</a>(self, key)</dt>

<dd><tt>Forward to the SubHeader</tt></dd>

</dl>

<dl>

<dt><a name="RESegment-__str__">**__str__**</a>(self)</dt>

<dd><tt>Forward to the SubHeader</tt></dd>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="RESubheader">class **RESubheader**</a>([Header](nitf.html#Header))</font> |
 <tt>#NITF [RESubheader](#RESubheader) class
 </tt> |

<dl>

<dt>Method resolution order:</dt>

<dd>[RESubheader](nitf.html#RESubheader)</dd>

<dd>[Header](nitf.html#Header)</dd>

<dd>[FieldHeader](nitf.html#FieldHeader)</dd>

</dl>

* * *

Methods inherited from [Header](nitf.html#Header):

<dl>

<dt><a name="RESubheader-__init__">**__init__**</a>(self, ref, field_list<font color="#909090">=None</font>)</dt>

</dl>

<dl>

<dt><a name="RESubheader-__iter__">**__iter__**</a>(self)</dt>

</dl>

* * *

Methods inherited from [FieldHeader](nitf.html#FieldHeader):

<dl>

<dt><a name="RESubheader-__contains__">**__contains__**</a>(self, key)</dt>

</dl>

<dl>

<dt><a name="RESubheader-__getitem__">**__getitem__**</a>(self, key)</dt>

<dd><tt>Provide container get</tt></dd>

</dl>

<dl>

<dt><a name="RESubheader-__setitem__">**__setitem__**</a>(self, key, value)</dt>

<dd><tt>Provide the container 'set' functionality</tt></dd>

</dl>

<dl>

<dt><a name="RESubheader-__str__">**__str__**</a>(self)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="Reader">class **Reader**</a></font> |
 <tt>The [Reader](#Reader) class.

 Construct a [Reader](#Reader) if you need to read a NITF
 </tt> |
 Methods defined here:

<dl>

<dt><a name="Reader-__del__">**__del__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="Reader-__init__">**__init__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="Reader-newGraphicReader">**newGraphicReader**</a>(self, num)</dt>

</dl>

<dl>

<dt><a name="Reader-newImageReader">**newImageReader**</a>(self, num)</dt>

</dl>

<dl>

<dt><a name="Reader-read">**read**</a>(self, handle)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="Record">class **Record**</a></font> |
 <tt>The [Record](#Record) class.

 The NITF [Record](#Record) is the top-level container of the NITF contents.
 This object contains all of the sub-components of the NITF.
 </tt> |
 Methods defined here:

<dl>

<dt><a name="Record-__del__">**__del__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="Record-__init__">**__init__**</a>(self, ref<font color="#909090">=None</font>, version<font color="#909090">=101</font>)</dt>

</dl>

<dl>

<dt><a name="Record-getDataExtensions">**getDataExtensions**</a>(self)</dt>

</dl>

<dl>

<dt><a name="Record-getGraphics">**getGraphics**</a>(self)</dt>

</dl>

<dl>

<dt><a name="Record-getImages">**getImages**</a>(self)</dt>

</dl>

<dl>

<dt><a name="Record-getLabels">**getLabels**</a>(self)</dt>

</dl>

<dl>

<dt><a name="Record-getReservedExtensions">**getReservedExtensions**</a>(self)</dt>

</dl>

<dl>

<dt><a name="Record-getTexts">**getTexts**</a>(self)</dt>

</dl>

<dl>

<dt><a name="Record-newGraphicSegment">**newGraphicSegment**</a>(self)</dt>

<dd><tt>Creates a new graphic segment, and updates the numGraphics value</tt></dd>

</dl>

<dl>

<dt><a name="Record-newImageSegment">**newImageSegment**</a>(self)</dt>

<dd><tt>Creates a new image segment, and updates the numImages value</tt></dd>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="RecordSegment">class **RecordSegment**</a></font> |
 <tt>Abstract class for Segments
 Not intended to be instantiated itself
 </tt> |
 Methods defined here:

<dl>

<dt><a name="RecordSegment-__getitem__">**__getitem__**</a>(self, key)</dt>

<dd><tt>Forward to the SubHeader</tt></dd>

</dl>

<dl>

<dt><a name="RecordSegment-__init__">**__init__**</a>(self, ref)</dt>

</dl>

<dl>

<dt><a name="RecordSegment-__str__">**__str__**</a>(self)</dt>

<dd><tt>Forward to the SubHeader</tt></dd>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="SegmentReader">class **SegmentReader**</a></font> |
 <tt>The [SegmentReader](#SegmentReader) object
 </tt> |
 Methods defined here:

<dl>

<dt><a name="SegmentReader-__del__">**__del__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="SegmentReader-__init__">**__init__**</a>(self, ref)</dt>

</dl>

<dl>

<dt><a name="SegmentReader-getSize">**getSize**</a>(self)</dt>

</dl>

<dl>

<dt><a name="SegmentReader-read">**read**</a>(self, size)</dt>

</dl>

<dl>

<dt><a name="SegmentReader-tell">**tell**</a>(self)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="SegmentSource">class **SegmentSource**</a></font> |
 <tt>Base [SegmentSource](#SegmentSource) class
 </tt> |
 Methods defined here:

<dl>

<dt><a name="SegmentSource-__del__">**__del__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="SegmentSource-__init__">**__init__**</a>(self, ref)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="SegmentWriter">class **SegmentWriter**</a></font> |
 Methods defined here:

<dl>

<dt><a name="SegmentWriter-__del__">**__del__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="SegmentWriter-__init__">**__init__**</a>(self, ref)</dt>

</dl>

<dl>

<dt><a name="SegmentWriter-attachSource">**attachSource**</a>(self, source)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="SubWindow">class **SubWindow**</a></font> |
 <tt>The [SubWindow](#SubWindow) class

 This is used to specify a subwindow into the image
 </tt> |
 Methods defined here:

<dl>

<dt><a name="SubWindow-__init__">**__init__**</a>(self, image_subheader<font color="#909090">=None</font>)</dt>

</dl>

<dl>

<dt><a name="SubWindow-__str__">**__str__**</a>(self)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="TRE">class **TRE**</a></font> |
 <tt>Tagged [Record](#Record) Extension
 </tt> |
 Methods defined here:

<dl>

<dt><a name="TRE-__contains__">**__contains__**</a>(self, field)</dt>

</dl>

<dl>

<dt><a name="TRE-__getitem__">**__getitem__**</a>(self, field)</dt>

</dl>

<dl>

<dt><a name="TRE-__init__">**__init__**</a>(self, ref, size<font color="#909090">=0</font>)</dt>

<dd><tt>Create either a new [TRE](#TRE) or refer to an existing underlying [TRE](#TRE)
 The ref parameter is checked</tt></dd>

</dl>

<dl>

<dt><a name="TRE-__iter__">**__iter__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="TRE-__str__">**__str__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="TRE-getLength">**getLength**</a>(self)</dt>

</dl>

<dl>

<dt><a name="TRE-getTag">**getTag**</a>(self)</dt>

</dl>

* * *

Data and other attributes defined here:

<dl>

<dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="TextSegment">class **TextSegment**</a>([RecordSegment](nitf.html#RecordSegment))</font> |
 <tt>#NITF [TextSegment](#TextSegment) class
 </tt> |
 Methods defined here:

<dl>

<dt><a name="TextSegment-__init__">**__init__**</a>(self, ref)</dt>

</dl>

* * *

Methods inherited from [RecordSegment](nitf.html#RecordSegment):

<dl>

<dt><a name="TextSegment-__getitem__">**__getitem__**</a>(self, key)</dt>

<dd><tt>Forward to the SubHeader</tt></dd>

</dl>

<dl>

<dt><a name="TextSegment-__str__">**__str__**</a>(self)</dt>

<dd><tt>Forward to the SubHeader</tt></dd>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="TextSubheader">class **TextSubheader**</a>([Header](nitf.html#Header))</font> |
 <tt>#NITF [TextSubheader](#TextSubheader) class
 </tt> |

<dl>

<dt>Method resolution order:</dt>

<dd>[TextSubheader](nitf.html#TextSubheader)</dd>

<dd>[Header](nitf.html#Header)</dd>

<dd>[FieldHeader](nitf.html#FieldHeader)</dd>

</dl>

* * *

Methods defined here:

<dl>

<dt><a name="TextSubheader-__iter__">**__iter__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="TextSubheader-getXHD">**getXHD**</a>(self)</dt>

</dl>

* * *

Methods inherited from [Header](nitf.html#Header):

<dl>

<dt><a name="TextSubheader-__init__">**__init__**</a>(self, ref, field_list<font color="#909090">=None</font>)</dt>

</dl>

* * *

Methods inherited from [FieldHeader](nitf.html#FieldHeader):

<dl>

<dt><a name="TextSubheader-__contains__">**__contains__**</a>(self, key)</dt>

</dl>

<dl>

<dt><a name="TextSubheader-__getitem__">**__getitem__**</a>(self, key)</dt>

<dd><tt>Provide container get</tt></dd>

</dl>

<dl>

<dt><a name="TextSubheader-__setitem__">**__setitem__**</a>(self, key, value)</dt>

<dd><tt>Provide the container 'set' functionality</tt></dd>

</dl>

<dl>

<dt><a name="TextSubheader-__str__">**__str__**</a>(self)</dt>

</dl>

 |

|  
 <font color="#000000" face="helvetica, arial"><a name="Writer">class **Writer**</a></font> |
 Methods defined here:

<dl>

<dt><a name="Writer-__del__">**__del__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="Writer-__init__">**__init__**</a>(self)</dt>

</dl>

<dl>

<dt><a name="Writer-newGraphicWriter">**newGraphicWriter**</a>(self, num)</dt>

</dl>

<dl>

<dt><a name="Writer-newImageWriter">**newImageWriter**</a>(self, imagenum)</dt>

</dl>

<dl>

<dt><a name="Writer-prepare">**prepare**</a>(self, record, handle)</dt>

</dl>

<dl>

<dt><a name="Writer-write">**write**</a>(self)</dt>

</dl>

 |

 |

|  
 <font color="#ffffff" face="helvetica, arial"><big>**Data**</big></font> |
 **FILE_HEADER_FIELDS** = [{'id': 'FHDR', 'name': 'fileHeader'}, {'id': 'FVER', 'name': 'fileVersion'}, {'id': 'CLEVEL', 'name': 'complianceLevel'}, {'id': 'STYPE', 'name': 'systemType'}, {'id': 'OSTAID', 'name': 'originStationID'}, {'id': 'FDT', 'name': 'fileDateTime'}, {'id': 'FTITLE', 'name': 'fileTitle'}, {'id': 'FSCLAS', 'name': 'classification'}, {'id': 'FSCOP', 'name': 'messageCopyNum'}, {'id': 'FSCPYS', 'name': 'messageNumCopies'}, {'id': 'ENCRYP', 'name': 'encrypted'}, {'id': 'FBKGC', 'name': 'backgroundColor'}, {'id': 'ONAME', 'name': 'originatorName'}, {'id': 'OPHONE', 'name': 'originatorPhone'}, {'id': 'FL', 'name': 'fileLength'}, {'id': 'HL', 'name': 'headerLength'}, {'id': 'NUMI', 'name': 'numImages'}, {'id': 'NUMS', 'name': 'numGraphics'}, {'id': 'NUMX', 'name': 'numLabels'}, {'id': 'NUMT', 'name': 'numTexts'}, ...]
 **IMAGE_SUBHEADER_FIELDS** = [{'id': 'IM', 'name': 'filePartType'}, {'id': 'IID1', 'name': 'imageId'}, {'id': 'IDATIM', 'name': 'imageDateAndTime'}, {'id': 'TGTID', 'name': 'targetId'}, {'id': 'IID2', 'name': 'imageTitle'}, {'id': 'ISCLAS', 'name': 'imageSecurityClass'}, {'id': 'ISORCE', 'name': 'imageSource'}, {'id': 'NROWS', 'name': 'numRows'}, {'id': 'NCOLS', 'name': 'numCols'}, {'id': 'PVTYPE', 'name': 'pixelValueType'}, {'id': 'IREP', 'name': 'imageRepresentation'}, {'id': 'ICAT', 'name': 'imageCategory'}, {'id': 'ABPP', 'name': 'actualBitsPerPixel'}, {'id': 'PJUST', 'name': 'pixelJustification'}, {'id': 'ICORDS', 'name': 'imageCoordinateSystem'}, {'id': 'IGEOLO', 'name': 'cornerCoordinates'}, {'id': 'NICOM', 'name': 'numImageComments'}, {'id': 'IC', 'name': 'imageCompression'}, {'id': 'COMRAT', 'name': 'compressionRate'}, {'id': 'NBANDS', 'name': 'numImageBands'}, ...]
 **NITF_VER_20** = 100
 **NITF_VER_21** = 101
 **NITF_VER_UNKNOWN** = 102 |