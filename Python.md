# Python API User's Guide

The Python OMX API borrows heavily from PyTables. An OMX file extends the equivalent PyTables File object, so anything you can do in PyTables you can do with OMX as well. This API attempts to be very Pythonic, including dictionary-style lookup of matrix names.

* [Pre-requisites](#pre-requisites)
* [Installation](#installation)
* [Quick Start Code](#quick-start-sample-code)
* [Usage Notes](#usage-notes)
* [API Reference](#api-reference)

# Pre-requisites

Python 2.6+, PyTables 3.1+, and NumPy. Python 3 is now supported too. 

On Windows, the easiest way to get these is from [Anaconda](https://www.continuum.io/downloads#windows) or from Chris Gohlke's python binaries [page](http://www.lfd.uci.edu/~gohlke/pythonlibs/).  On Linux, your distribution already has these available. 

#Installation

The easiest way to get OMX on Python is to use pip. Get the latest package (called OpenMatrix) from the [Python Package Index](https://pypi.python.org/pypi)

  `pip install openmatrix`

This command will fetch openmatrix from the PyPi repository and download/install it for you. The package name "omx" was already taken on pip for a lame xml library that no one uses. Thus our little project goes by "openmatrix" on pip instead of "omx". This means your import statements should look like, 

  `import openmatrix as omx`

and NOT:

  `import omx`

# Quick-Start Sample Code

```python
from __future__ import print_function
import openmatrix as omx
import numpy as np

# Create some data
ones = np.ones((100,100))
twos = 2.0*ones

# Create an OMX file (will overwrite existing file!)
print('Creating myfile.omx')
myfile = omx.open_file('myfile.omx','w')   # use 'a' to append/edit an existing file

# Write to the file.
myfile['m1'] = ones
myfile['m2'] = twos
myfile['m3'] = ones + twos           # numpy array math is fast
myfile.close()

# Open an OMX file for reading only
print('Reading myfile.omx')
myfile = omx.open_file('myfile.omx')

print ('Shape:', myfile.shape())                 # (100,100)
print ('Number of tables:', len(myfile))         # 3
print ('Table names:', myfile.list_matrices())   # ['m1','m2',',m3']

# Work with data. Pass a string to select matrix by name:
# -------------------------------------------------------
m1 = myfile['m1']
m2 = myfile['m2']
m3 = myfile['m3']

# halves = m1 * 0.5  # CRASH!  Don't modify an OMX object directly.
#                    # Create a new numpy array, and then edit it.
halves = np.array(m1) * 0.5

first_row = m2[0]
first_row[:] = 0.5 * first_row[:]

my_very_special_zone_value = m2[10][25]

# FANCY: Use attributes to find matrices
# --------------------------------------
myfile.close()                            # was opened read-only, so let's reopen.
myfile = omx.open_file('myfile.omx','a')  # append mode: read/write existing file

myfile['m1'].attrs.timeperiod = 'am'
myfile['m1'].attrs.mode = 'hwy'

myfile['m2'].attrs.timeperiod = 'md'

myfile['m3'].attrs.timeperiod = 'am'
myfile['m3'].attrs.mode = 'trn'

print('attributes:', myfile.list_all_attributes())       # ['mode','timeperiod']

# Use a DICT to select matrices via attributes:

all_am_trips = myfile[ {'timeperiod':'am'} ]                    # [m1,m3]
all_hwy_trips = myfile[ {'mode':'hwy'} ]                        # [m1]
all_am_trn_trips = myfile[ {'mode':'trn','timeperiod':'am'} ]   # [m3]

print('sum of some tables:', np.sum(all_am_trips))

# SUPER FANCY: Create a mapping to use TAZ numbers instead of matrix offsets
# --------------------------------------------------------------------------
# (any mapping would work, such as a mapping with large gaps between zone
#  numbers. For this simple case we'll just assume TAZ numbers are 1-100.)

taz_equivs = np.arange(1,101)                  # 1-100 inclusive

myfile.create_mapping('taz', taz_equivs)
print('mappings:', myfile.list_mappings())                 # ['taz']

tazs = myfile.mapping('taz')          # Returns a dict:  {1:0, 2:1, 3:2, ..., 100:99}
m3 = myfile['m3']
print('cell value:', m3[tazs[100]][tazs[100]])      # 3.0  (taz (100,100) is cell [99][99])

myfile.close()
```

# Usage Notes

### File Objects
OMX File objects extend Pytables.File, so all Pytables functions work normally. We've also added some useful stuff to make things even easier.

omx.openFile(filename, mode='r', shape=None, filters=tables.Filters(complib='zlib',complevel=1))

    Open or create an OMX file.

    filename: string
    mode:

        'r' for read-only; 
        'w' to write (erases existing file); 
        'a' to read/write an existing file (will create it if doesn't exist).

    shape: None, or a valid shape (e.g. (1000,1200)) to enforce shape-checking for all added objects. 

        If shape is not specified, the first added matrix will not be shape-checked and all subsequently added matrices must match the shape of the first matrix.

    filters: Default tables.Filter object for newly added matrices.

        Only specify this if you want something other than the recommended standard HDF5 zip compression. 'None' will create enormous uncompressed files. Only 'zlib' compression is guaranteed to be available on all HDF5 implementations.

    @returns omx.File object
    @throws NoSuchFileError if in read mode 'r' and file doesn't exist

### Writing Data
Writing data to an OMX file is simple: just call createMatrix() for each dataset. You must provide a name, and you must provide either an existing numpy (or python) array, or a shape and an "atom". You can optionally provide a descriptive title, a list of tags, and other implementation minutiae.

You may also use python dictionary nomenclature: file['name'] = mynumpyobject will call createMatrix() for you and populate it with the specified array. 

### Lookups and Tags
You can access matrix objects by name, using dictionary lookup e.g. myfile['hwydist'] ; or using PyTables path notation, e.g. myfile.root.hwydist. 

If you create tags for your objects, you can also look up matrices by those tags. You can assign tags to any matrix using the 'tags' property attribute.  Tags are a list of strings, e.g. ['skims','am','hwy'].  To retrieve the list of matrices that matches a given set of tags, pass in a tuple of tags when using dictionary-style lookups:

    list_all_hwy_skims = mybigfile[ ('skims','hwy') ]

This will always return a list (which can be empty). A matrix will only be included in the returned list if ALL tags specified match exactly. Tags are case-sensitive.

# API Reference

### Global Properties and Functions

omx.__version__

    OMX module version string.  Currently '0.3.3' as of this writing. This is the Python API version.

omx.__omx_version__

    OMX file format version. Currently '0.2'. This is the OMX file format specification that omx-python adheres to.


### File Objects

version()

    @returns String representation of OMX file version. 

shape()

    Get shape of all datasets in this file

    @returns Tuple defining the shape of all datasets in this file. All datasets in a single OMX file must have the same shape.


createMatrix(name, obj=None, title=None, tags=None, atom=None, shape=None, filters=None)

    Create a matrix dataset in the file, optionally populating it with an existing numpy dataset.

    name: Matrix name of HDF5 object. This is the primary lookup key for the matrix.
    obj: numpy object or python array containing data to be written
    title: Optional text description of dataset
    tags: List of strings with which to tag this dataset
    atom: HDF5 data type, e.g. Atom.Float64, Atom.Int32, etc. Leave this out if you're passing in a data object 'obj', as omx will auto-guess the atom type and shape for you.

    shape: Tuple describing the matrix shape, e.g. (1000,1200). Leave this out if you're passing in a data object 'obj'.

    filters: Leave this as 'None' to use the default file compression (zlib level 1). Or pass in a custom tables.Filters() object to specify your own compression for this matrix.

    @throws WrongShapeError if data shape does not match file shape. Only one shape is allowed per OMX file
    @throws IOError if something goes wrong while writing
    @returns Handle to omx.Matrix object (which inherits from PyTables.File).

close()

    Close an open OMX file


listMatrices()

    Get list of all named datasets in this file

    @returns List of all dataset names

listAllAttributes()

    Get set of all attributes used in this OMX file

    @returns List of all attributes present in this file

### Mappings

A mapping allows rows and columns to be accessed using an integer value other than a zero-based offset. For instance zone numbers often start at "1" not "0", and there can be significant gaps between zone numbers; they're rarely fully sequential. An OMX file can contain multiple mappings.

    Use the dictionary from mapping() to translate from an key value to a matrix lookup offset; 
        e.g. taznumber[1] -> matrix[0].
    Use the list from mapentries() to translate the other way; i.e. from an offset to an index value, 
        e.g. matrix[0] -> 1.  (Where 1 is the TAZ number).

createMapping(name, entries[])
    '''Create an equivalency index, which maps a raw data dimension to another integer value. Once created, mappings can be referenced by offset or by key.'''
    name: index name
    entries: List of mapped values for each raw data element. Length of entries list must be equal to one shape of the dataset.

mapping(title)
    '''Get key:value pairs for this mapping.'''
    @return Dict of key:value mappings. Key is map item, value is 0-based offset.

mapentries(title)
    '''Get ordered list of entries for this mapping.'''
    @return entries[] containing the key for each matrix offset in this mapping.

listMappings()
    '''Get list of all mappings defined in this file'''
    @return list of mapping names

deleteMapping(title)
    '''Delete the specified mapping.'''

### Matrix objects

OMX matrices extend numpy arrays. An OMX matrix object extends a Pytables/HDF5 "node" which means all HDF5 methods and properties behave normally. Generally these datasets are going to be numpy CArray objects of arbitrary shape.
You can access a matrix object by name using:

    dictionary syntax, e.g. myfile['hwydist']
    or by Pytables path syntax, e.g. myfile.root.hwydist.  

Once you have a matrix object, you can perform normal numpy math on it or you can access rows and columns pythonically:
    myfile['biketime'][0][0] = 0.60 * myfile['bikedist'][0][0]
    total_trips = numpy.sum(myfile.root.trips)

### Properties
Every Matrix has its own dictionary of key/value pair attributes (properties) which can be accessed using the standard Pytables .attrs field.  Add as many attributes as you like; attributes can be string, ints, floats, and lists:
* print mymatrix.attrs
* print mymatrix.attrs.myfield
* print mymatrix.attrs['myfield']

###Exceptions
* LookupError
* ShapeError
