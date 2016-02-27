#APIs

An application programming interface (API) is available to create, read, and write OMX matrices. This API can be used for new code, and can also be used to retrofit or upgrade existing models and software systems to use OMX instead of current matrix implementations.

Each language has its own specific implementation of the OMX API, leading to an API that feels most “natural” for coders familiar with that language. For example, the Python API makes extensive use of native dictionaries and lists, while the Java API uses get/set constructs.  The latest APIs are available here.

#License

All code written for OMX should be licensed Apache.

#C Sharp

C# API User's Guide

Installation and Set up

Download the github code:
You'll need to clone from github: 
  git clone https://github.com/osPlanning/omx.git
  git checkout dev
  cd omx

Development Environment
It will be easiest if you have Visual Studio 2012 Express for Windows Desktop installed. The solution file provided on github was created using this version of Visual Studio. It might work with different versions but it hasn't been tested yet.

Where is the C# library for working with OMX?
The dll is located at: https://github.com/osPlanning/omx/blob/dev/api/csharp/src/CSharpOMX/CSharpOMX/bin/Debug/CSharpOMX.dll

When you create a new project and to want use this dll, add it as a reference to your project.

HDFDotNet
Before you begin any work, it is recommended that you look through the site: http://hdf5.net/ to familiarize yourself with how Dot Net works with HDF5.  Warning!  The HDFDotNet library and documentation is not well-maintained and so you will find some special puzzles when working with it.

The CSharpOMX.dll code references the HDF5DotNet dlls, and you may need reference the HDF5DotNet dlls if you wish to access omx files. 

For your convenience, the version of the dlls that have been tested against can be found on GitHub in the subdirectory
https://github.com/osPlanning/omx/tree/dev/api/csharp/hdf5dotnet

What if I just want to look at the code and solution that creates the C# OMX dll so I can understand what's happening?
No problem, just look at the solution and files here: https://github.com/osPlanning/omx/tree/dev/api/csharp/src/CSharpOMX


C# Classes, Methods, CodeStuff


Example Test Code.
This test code uses the CSharpOMX dll and HDFDotNet dll libraries to create and read omx files.
It can even read in the R and Python example files referenced in their user's guides.  As you can see, the paths are hard-coded so you will to set them for your environment.

An example test solution is also available from github here that uses this code:
https://github.com/osPlanning/omx/tree/dev/api/csharp/test/TestOMX