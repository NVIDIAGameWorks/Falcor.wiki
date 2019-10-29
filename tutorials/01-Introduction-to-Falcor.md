## Solution/Project Layout

### Falcor
All core framework features and code are contained within the `Falcor` project in the solution. This is a DLL project and is not executable on its own. 

### Samples
Projects in the `Samples` folder (`HelloDXR`, `ModelViewer`, and `ShaderToy`) are applications using Falcor directly that demonstrate how to use some of the fundamental features and abstractions Falcor provides.

### Mogwai
The `Mogwai` project is an application created using Falcor that simplifies using render graphs and provides some useful utilities. Some sample render graphs are located under its project folder (`Source/Mogwai/Data/`).

### RenderPasses
The `RenderPasses` folder contains a number of components ("Render Passes") that can be assembled to create render graphs. These components are required for some of the included sample render graphs, but will not build unless you select them manually (Right-Click -> `Build`), or use `Build Solution`. 

Effects from Falcor 3 such as ToneMapping, CSM, and SSAO have also been converted to render passes, but as of Falcor 4.0-preview, the files have not been moved and are compiled together with the main `Falcor` project.


-----------------------
## Workflows

There are two main workflows when using Falcor:

### Render Graphs

The recommended workflow when prototyping or implementing rendering techniques is to create render passes, render graphs, then render them with Mogwai. This tutorial series will focus on this workflow.

### Falcor Applications

This was the main workflow before Falcor 4.0. In some cases, users may still prefer to create an application using Falcor directly. Follow the instructions in the README to create a new project. A good place to look for how to get started would be the projects in the solution's `Samples` folder.