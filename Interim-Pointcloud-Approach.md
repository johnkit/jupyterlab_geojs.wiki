# 1\. Background
In order to demo pointcloud data in this JupyterLab extension for GeoJS, a primitive capability was put together by adapting a standalone prototype by Aashish that combines the LAS file reader from [plasio pointcloud app](https://github.com/verma/plasio) with a [vtk.js](https://github.com/kitware/vtk-js) viewer. This page give some description of how the pointcloud code in the jupyterlab_geojs works, and makes some recommendations for the next implementation.

# 2\. Limitations
Before getting into the design details, it should be noted that this initial implementation has very limited capabilities. To start with, it only supports LAS pointcloud files, and the LAS reader code (lifted from plasio) has a number of limitations:
* It only supports LAS file versions 1.1-1.3. (The current LAS file version is 1.4.)
* It only supports point record formats 0-3 (omitting formats 4-10).
* Our code does NOT support compressed (LAZ) files. (The plasio code uses a NaCl module which we have commented out.)
As for the vtk.js-based viewer:
* The Z coordinates for each point are scaled between 0 and 1, to work with the default vtk.js colormap. (I haven't tried changing that color map.) The X and Y coordinates are also offset so that their min values are 0.
* The only coloring is by the Z coordinate.
* The only point shape is square, and I don't know if vtk.js supports anything else.

# 3\. Design
The code consists of 3 files in the `src/pointcloud` folder:
* **index.js** provides the one public class, LASPointCloud, for applications.
* **laslaz.js** contains a number of classes, and exports one class LASFile. The code in this file parses the binary LAS data files and extracts the point data content.
* **particlesystem.js** contains one class, ParticleSystem, which initializes the vtk.js pipeline and loads point data from LASFile instances. (This is the only file that contains any vtk.js code.)

## 3\.1 index.js
The index.js exports the LASPointCloud class, which is the entry point for applications. Key methods are described next.

### loadBuffers()
The loadBuffers() method is the top-level entry point called by the JupyterLab extension. Its one argument is a list of ArrayBuffer instances, each containing the content of one LAS input file. The method does 3 main things:
1. Loads the LAS public header for each, primarily to obtain the overall bounding box for the input files. The headers can be loaded in parallel.
2. Use the bounding box coordinates in step 1 to set the Z range for the ParticleSystem instance.
3. Load the point data into the ParticleSystem. These must be loaded serially.

### loadFiles()
The loadFiles() method is a second, top-level entry point, intended for web applications. The code here simply reads the input files into array buffers and then calls the loadBuffers() method.

### render()
Basically calls the calls the ParticleSystem.render() method.

### dispose()
Not much thought has been put into this method, but the code tries to release the vtk resources that are created when point data are loaded.

### getLASHeader()
This static method is provide only as a convenience for applications. It parses the public header wihtout loading the entire LAS file, providing info such as the number of points, the xyz bounds, and the point record format.

## 3\.2 laslaz.js
The code in this file was copied from the plasio project and is used without any significant changes, other than commenting out the NaCl code that is needed for LAZ decompression. The top-level class in this source is LASFile(), which uses a number of other classes to parse the LAS point data.

## 3\.3 particlesystem.js
This file has one class, ParticleSystem, that performs the rendering. Key methods are described here.

### push()
This method takes as input a "decoder" object from the laslaz.js that provides the point coordinates. The push() method instantiates and populates a vtkPolydata, including a point data array set to the Z coordinates. The polydata is pushed onto an array for use in the render() method.

### render()
The render() method finished the rendering pipeline, creating mappers and actors for each of the polydata there were created by the push() method. The current logic is fragile in a number of ways, most notably, because it presumes that no points are loaded after the data are first rendered.


# 4\. Recommendations Going Forward
* Generalize to support other file formats (.bfp)
* Autoscaling not important
* Not clear why the data are offset to zero
* Other scalar data
* Incremental point input load and release
* Independent scaling in z
