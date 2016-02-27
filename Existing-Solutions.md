# HDF5
From the HDF Group's FAQ, The HDF5 technology suite includes:
* A versatile data model that can represent very complex data objects and a wide variety of metadata. 
* A completely portable file format with no limit on the number or size of data objects in the collection. 
* A software library that runs on a range of computational platforms, from laptops to massively parallel systems, and implements a high-level API with C, C++, Fortran 90, and Java interfaces. 
* A rich set of integrated performance features that allow for access time and storage space optimizations. 
    Tools and applications for managing, manipulating, viewing, and analyzing the data in the collection.

More discussion about HDF5 is [here](https://github.com/osPlanning/omx/wiki/HDF5)

# NetCDF v3

From the NetCDF FAQ:

NetCDF (network Common Data Form) is a set of interfaces for array-oriented data access and a freely distributed collection of data access libraries for C, Fortran, C++, Java, and other languages. The netCDF libraries support a machine-independent format for representing scientific data. Together, the interfaces, libraries, and format support the creation, access, and sharing of scientific data.

NetCDF data is:

* Self-Describing. A netCDF file includes information about the data it contains.
* Portable. A netCDF file can be accessed by computers with different ways of storing integers, characters, and floating-point numbers.
* Scalable. A small subset of a large dataset may be accessed efficiently.
* Appendable. Data may be appended to a properly structured netCDF file without copying the dataset or redefining its structure.
* Sharable. One writer and multiple readers may simultaneously access the same netCDF file.
* Archivable. Access to all earlier forms of netCDF data will be supported by current and future versions of the software. 

NetCDF v4 has roughly the same featureset as v3, but notably implements the Common Data Form on top of HDF5, providing an alternative implementation for reading / writing most HDF5 datasets.

# SQLite
From the website (http://sqlite.org): SQLite is a software library that implements a self-contained, serverless, zero-configuration, transactional SQL database engine. SQLite is the most widely deployed SQL database engine in the world. The source code for SQLite is in the public domain.

SQL is the standard access mechanism for relational data and can naturally handle row and column indexing with equal efficiency. It is not an "out of the box" solution (though neither are other solutions such as HDF5 or NetCDF).

# BSON

From the BSON Web Page (http://bsonspec.org/):

BSON [bee · sahn], short for Bin­ary JSON, is a bin­ary-en­coded seri­al­iz­a­tion of JSON-like doc­u­ments. Like JSON, BSON sup­ports the em­bed­ding of doc­u­ments and ar­rays with­in oth­er doc­u­ments and ar­rays. BSON also con­tains ex­ten­sions that al­low rep­res­ent­a­tion of data types that are not part of the JSON spec. For ex­ample, BSON has a Date type and a BinData type.

BSON can be com­pared to bin­ary inter­change for­mats, like Proto­col Buf­fers. BSON is more "schema-less" than Proto­col Buf­fers, which can give it an ad­vant­age in flex­ib­il­ity but also a slight dis­ad­vant­age in space ef­fi­ciency (BSON has over­head for field names with­in the seri­al­ized data).

BSON was de­signed to have the fol­low­ing three char­ac­ter­ist­ics:

* Lightweight  - Keep­ing spa­tial over­head to a min­im­um is im­port­ant for any data rep­res­ent­a­tion format, es­pe­cially when used over the net­work.
* Traversable - BSON is de­signed to be tra­versed eas­ily. This is a vi­tal prop­erty in its role as the primary data rep­res­ent­a­tion for Mon­goDB.
* Efficient -  En­cod­ing data to BSON and de­cod­ing from BSON can be per­formed very quickly in most lan­guages due to the use of C data types.

# Zip Matrix

Zip matrix (or [ZMX](https://github.com/bstabler/ZMX)) is a file format developed by Parsons Brinckerhoff for stored matrices in compressed form.  The file is easy to read and write and only requires a library that understands zip files.  Zip Tensor was a proposed replacement for Zip Matrix also developed by Parsons Brinckerhoff. It never gained much use, but had a few interesting features. A brief summary of it is as follows:

* Like Zip Matrix, it uses the zip file format as a container. Rather than disassembling the various components elements, data is zipped in full chunks. This means fine grained access for things like matrix rows is not available directly from the file. The intention behind this was that with the current state of things, generally available computer memory and speed allows for easy unzipping of data, and over-complicating the format was not worth the (possibly negligible) performance benefits.
* Multiple tensors (generalized matrices with 0 to n dimensions) can be held in each zip tensor, so long as they have the same shape. The tensors in a given zip tensor may be of different data types.
* Indices, which provide aliases for dimensional indexes, can be stored in a zip tensor. These indices may reshape (subset or rearrange) the tensors.
* Tensor groups may be specified, which allow sets of tensors to be logically grouped with names.
* Each element in the zip tensor can have any amount of metadata associated with it, in the form of (String) key->value pairs.

# Vendor Binary Formats
The major transportation modeling software packages have their own vendor specific binary formats as well.
There are four major transportation modeling vendors and each has a binary matrix format (or multiple ones).  All of the vendor tools can read/write simple text format matrices.

* Cube - Cube stores matrices in binary format and matrix I/O is done through a C++ library stored in a DLL.  One matrix file has multiple matrices stored by name and number.  A license is required for binary-level matrix I/O.

* EMME - With the release of EMME 4, EMME matrices are stored in EMX files inside an emmemat folder.  Each EMX file stores one matrix.  Matrix I/O is done through the EMME Modeller Python API, which is when row and column names (i.e. zone names/numbers) can be referenced.  An example of matrix I/O can be found in the case studies.  A license is required for binary-level matrix I/O.  EMME also recently added their own simple binary matrix I/O format.  This format contains one matrix per file and can be used to store data in.  The Modeller Python API is still required to get/set the matrix into EMX format for use with EMME.

* TransCAD - TransCAD stores matrices in binary format and matrix I/O is done through a C++ library stored in a DLL.  One matrix file has multiple matrices stored by name and number.  A license is required for binary-level matrix I/O.

* VISUM - VISUM's compressed binary matrix format, called $BI or $BK, stores one matrix per file.  The compression library used in zlib and the matrices can be read/written using the VisumPy Python libraries.  A license is not required for binary-level matrix I/O.