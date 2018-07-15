# Background
In order to demo pointcloud data in this JupyterLab extension for GeoJS, a primitive capability was put together by adapting a standalone prototype by Aashish that combines the LAS file reader from [plasio pointcloud app](https://github.com/verma/plasio) with a [vtk.js](https://github.com/kitware/vtk-js) viewer. This page give some description of how the pointcloud code in the jupyterlab_geojs works, and makes some recommendations for the next implementation.

# Limitations
The LAS reader code lifted from plasio has a number of limitations:
* It only supports LAS file versions 1.1-1.3. (The current LAS file version is 1.4.)
* It only supports point record formats 0-3, omitting formats 4-10.
* Our code does NOT support compressed (LAZ) files. The plasio code uses a NaCl module which we have commented out.
As for the vtk.js-based viewer:
* The Z coordinates for each point are scaled between 0 and 1, to work with the default vtk.js colormap. (I haven't tried changing that color map.) The X and Y coordinates are also offset so that their min values are 0.
* The only coloring is by the Z coordinate.
* The only point shape is square, and I don't know if vtk.js supports anything else.

# Design
The code consists of 3 files in the `src/pointcloud` folder:
* **index.js** provides the one public class, LASPointCloud, for applications.
* **laslaz.js** contains a number of classes, but exports one class LASFile. The code in this file parses the binary LAS data files and extracts the point data content.
* **particlesystem.js** contains one class, ParticleSystem, which initializes the vtk.js pipeline and loads point data from LASFile instances. (This is the only file that contains any vtk.js code.)



* Support for multiple input files
* Classes
* API
* Theory of operation

# Recommendations Going Forward

* Start with single LAS file now, but know that multiple file input will be needed, and it will be incremental.
* Segregate LASFile from particle system. Expect to need .bpf support in the future
