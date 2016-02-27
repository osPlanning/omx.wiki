# C# API

#Installation and Set up

You'll need to clone from github: 
  git clone https://github.com/osPlanning/omx.git
  git checkout dev
  cd omx

#Development Environment

It will be easiest if you have Visual Studio 2012 Express for Windows Desktop installed. The solution file provided was created using this version of Visual Studio. It might work with different versions but it hasn't been tested yet.

# Where is the C# library for working with OMX?

The dll is located [here](https://github.com/osPlanning/omx/tree/dev/api/csharp/src/CSharpOMX/CSharpOMX/bin/Debug)

# HDFDotNet
Before you begin any work, it is recommended that you look through the site: [http://hdf5.net](http://hdf5.net) to familiarize yourself with how Dot Net works with HDF5.  Warning!  The HDFDotNet library and documentation is not well-maintained and so you will find some special puzzles when working with it.

The CSharpOMX.dll code references the HDF5DotNet dlls, and you may need reference the HDF5DotNet dlls if you wish to access omx files. 

For your convenience, the version of the dlls that have been tested against can be found [here](https://github.com/osPlanning/omx/tree/dev/api/csharp/hdf5dotnet)

# Example Test Code

This [test code](https://github.com/osPlanning/omx/tree/dev/api/csharp/test/TestOMX) uses the CSharpOMX dll and HDFDotNet dll libraries to create and read omx files.  It can read in the R and Python example files referenced in their user's guides.  As you can see, the paths are hard-coded so you will to set them for your environment.