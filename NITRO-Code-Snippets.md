This page contains snippets of code, and sometimes mini-tutorials showing how to use portions of the NITRO API. The snippets are not necessarily full programs, but they are chunks of code that developers can use to learn the basic functionality. The page is divided into sections for each released binding (currently C and Java) and for each version of the library.


Listing

***

Read in a NITF Record 
o	1.5/2.0 C 
o	1.5 Java, Python

Reading an image from a NITF file 
o	1.5/2.0 C 
o	1.5 Java, Python 

Writing a NITF file from scratch (New) 
o	1.5/2.0 C 

Reading an image using Java imageio code 
o	1.5/2.0 Java 

Reading and manipulating XML Data from TREs (INDXMA, TXML1A) 
o	2.0 C, Java

Reading and manipulating XML Data from the DESDATA (SICD_XML) 
o	2.0 C, Java 

Getting and manipulating fields 
o	1.5 C, Java, Python 
o	2.0 C, Java 
o	2.5 (Includes Date-times/Geo-corners) C, ""C++"" Java Python

Setting and manipulating Fields 
o	1.5 C, Java 
o	2.0 C, Java 
o	2.5 (Includes Date-times/Geo-corners) C, ""C++"" Java Python

Iterating ImageSegments 
o	1.5/2.0 C 
o	1.5 Java

Iterating Extensions segments 
o	1.5/2.0/2.5 C, ""C++"", Java 
o	1.5 Python 

Iterating Tagged Record Extensions 
o	1.5 C, Java, Python 
o	2.0 C, Java

Explicitly Loading the PluginRegistry 
o	1.5/2.0 C, Java 

Adding a TRE to the Record 
o	1.5 C, Java 
o	2.0 C, Java 

Writing out a file from raw DataSources 
o	1.5 C, Java

Writing out a file using Java imageio 
o	1.5/2.0 Java 

Writing GraphicsSegments using CGM 
o	1.5/2.0 C, Java 

Writing out data with a DES 
o	1.5/2.0 C, Java

Writing your own DataSource for writes 
o	1.5/2.0 C, Java

Deferring Tagged Record Extension processing (XML example) 
o	1.5 C, Java

Extensions: Writing a basic TRE processing plug-in 
o	1.5 C 
o	2.0 C 

Extensions: Writing an advanced processing TRE plug-in 
o	2.0 C 

Extensions: Writing an image decompression plug-in 
o	1.5 C 
o	2.0 C 

ImageReader Optimizations 
o	2.0 C 


Full Samples

***

C 
o	a JPEG and putting it into an image segment as compressed data 
o	Our test cases currently serve the dual-purpose of also being examples for how to use the library 

JAVA
o	You can find Java samples in the repository here∞: 

PYTHON
nitf_print.py∞ 
o	Shows how to access different components of the NITF Record 
o	Prints all header metadata to stdout 
nitf_extract.py∞ 
o	Shows how to read image data and save to a file 
o	Extracts all image bands to disk


