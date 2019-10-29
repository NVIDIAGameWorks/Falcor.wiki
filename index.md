# Index

List and short description of most classes in Falcor. File paths are relative to `Source/Falcor/`.

## Core

| Class/File | Description | Path |
|-----|-----|-----|
| `Framework` | The highest level and the most general includes, macros, and utilities. | `Core/Framework.h` |
| `Sample` | Bootstrapper class for running a Falcor renderer/application. | `Core/Sample.h` |
| `IRenderer` | Interface for implementing all Falcor applications. | `Core/Renderer.h` |
| `Window` | Creates and manages the OS window. | `Core/Window.h` |
| `OS` | OS functionality implemented per platform. | `Core/Platform/OS.h` |
| `ProgressBar` | Manages a simple progress bar. | `Core/Platform/ProgressBar.h` |

## API Abstractions

| Class/File | Description | Path |
|-----|-----|-----|
| `BlendState` | Controls properties of blend states. | `Core/API/BlendState.h` |
| `Buffer` | Base class for all GPU buffer types. Can be used directly as a raw (byte-addressed) buffer. | `Core/API/Buffer.h` |
| `ComputeContext` | GPU device context supporting dispatching compute operations. | `Core/API/ComputeContext.h` |
| `ComputeProgram` | Interface for loading or creating a compute shader. Related: `Program` | `Core/Program/ComputeProgram.h` |
| `ComputeState` | Interface for setting state for the compute pipeline. Related: `Program` | `Core/State/ComputeState.h` |
| `ConstantBuffer` | Abstracts a constant buffer and provides data setters. Related: `VariablesBuffer` | `Core/BufferTypes/ConstantBuffer.h` |
| `CopyContext` | GPU device context supporting copy operations. | `Core/API/CopyContext.h` |
| `DepthStencilState` | Controls properties of depth testing and stencil operations. | `Core/API/DepthStencilState.h` |
| `Device` | Core GPU device management. | `Core/API/Device.h` |
| `FBO` | Encapsulates and manages a set of render targets, and optionally a depth buffer, to be used when rendering. | `Core/API/FBO.h` |
| `Formats.h` | Enumerations and helpers regarding GPU data formats. | `Core/API/Formats.h` |
| `GraphicsProgram` | Interface for loading or creating a set of shaders to be bound to each shader stage of the graphics pipeline. Related: `Program` | `Core/Program/GraphicsProgram.h` |
| `GraphicsState` | Interface for setting all state parameters that can be bound to the graphics pipeline. Related: `BlendState`, `DepthStencilState`, `FBO`, `Program`, `RasterizerState`, `VAO` | `Core/API/GraphicsState.h` |
| `Program` | Common functionality shared between `ComputeProgram` and `GraphicsProgram`. High-level abstraction that manages a set of shaders that can be bound together to their respective stages. | `Core/Program/Program.h` |
| `ProgramReflection` | Data structure containing reflection information for a program. | `Core/Program/ProgramReflection.h` |
| `ProgramVars` | Interface for (and management of) program variable/resource assignments. Created through `GraphicsVars` and `ComputeVars` classes. Related: `ProgramReflection` | `Core/Program/ProgramVars.h` |
| `ProgramVersion` | Handles program compilation and low-level management. Conceptually, a `ProgramVersion` object is a compiled program permutation based on a particular set of defines. Related: `Program` | `Core/Program/ProgramVersion.h` |
| `RasterizerState` | Controls properties of rasterizer state. | `Core/API/RasterizerState.h` |
| `RenderContext` | GPU device context supporting graphics operations. | `Core/API/RenderContext.h` |
| `Resource` | Base class for all GPU resources. | `Core/API/Resource.h` |
| `ResourceViews.h` | Abstractions of views/descriptors for various resource types. | `Core/API/ResourceViews.h` |
| `Sampler` | Manages a sampler state. | `Core/API/Sampler.h` |
| `StructuredBuffer` | Abstracts a structured buffer and provides data setters. Related: `VariablesBuffer` | `Core/BufferTypes/StructuredBuffer.h` |
| `Texture` | Manages a texture resource. | `Core/API/Texture.h` |
| `TypedBuffer` | Abstracts a typed buffer (e.g. `Buffer<float4>` in HLSL). | `Core/BufferTypes/TypedBuffer.h` |
| `Vao` | Encapsulates and manages a set of graphics pipeline inputs (input layout, vertex buffers, index buffers). Related: `VertexBufferLayout`, `VertexLayout` | `Core/API/VAO.h` |
| `VariablesBuffer` | Common code and functionality shared between `ConstantBuffer` and `StructuredBuffer` | `Core/BufferTypes/VariablesBuffer.h` |
| `VariablesBufferUI` | Helper to render UI for controlling `ConstantBuffer` and `StructuredBuffer` values directly. | `Core/BufferTypes/VariablesBufferUI.h` |
| `VertexBufferLayout` | Describes element layout for a single vertex buffer. | `Core/API/VertexLayout.h` |
| `VertexLayout` | Container for a set of `VertexBufferLayout`'s. | `Core/API/VertexLayout.h` |

## Render Graph

| Class/File | Description | Path |
|-----|-----|-----|
| `RenderGraph` | Manages editing and execution of a render graph. | `RenderGraph/RenderGraph.h` |
| `RenderPass` | Base class and interface for implementing render passes. | `RenderGraph/RenderPass.h` |
| `RenderPassLibrary` | Manages DLL's containing render passes.  | `RenderGraph/RenderPassLibrary.h` |
| `RenderPassReflection` | Manages properties for a render pass' inputs and outputs. | `RenderGraph/RenderPassReflection.h` |

## Scene Components

| Class/File | Description | Path |
|-----|-----|-----|
| `Animation` | Contains data for a single animation. | `Scene/Animation/Animation.h` |
| `AnimationController` | Manages animations in a scene and calculates final transforms. Related: `Animation`, `Scene` | `Scene/Animation/AnimationController.h` |
| `Camera` | All functions related to camera data. | `Scene/Camera/Camera.h` |
| `CameraController` | Helper classes for controlling cameras through keyboard and mouse input. Related: `Camera` | `Scene/Camera/CameraController.h` |
| `Light` | Functionality related to controlling properties  | `Scene/Lights/Light.h` |
| `LightProbe` | A light probe using image-based lighting. | `Scene/Lights/LightProbe.h` |
| `Material` | CPU-side container for material data. | `Scene/Material/Material.h` |
| `Scene` | Container for ready-to-render scene data. Also handles object updates and scene render calls. Related: `AnimationController`, `Camera`, `Light`, `LightProbe`, `Material`, `SceneBuilder` | `Scene/Scene.h` |
| `SceneBuilder` | Handles creation and loading of scenes and models. Related: `Scene` | `Scene/Scene/SceneBuilder.h` |

## Utilities

| Class/File | Description | Path |
|-----|-----|-----|
| `AABB` | Axis-Aligned Bounding Box | `Utils/Math/AABB.h` |
| `ArgList` | Helper to parse and query command line arguments. Accessed from renderers through `gpFramework->getArgList()`. | `Utils/ArgList.h` |
| `BaseGraphicsPass` | Encapsulates commonly needed objects for running a graphics technique including the program, state, and vars. **NOTE: NOT A `RenderPass`!** Related: `GraphicsProgram`, `GraphicsState`, `GraphicsVars`, `ProgramVars` | `RenderGraph/BasePasses/BaseGraphicsPass.h` |
| `BinaryFileStream` | Manages file I/O with binary files. | `Utils/BinaryFileStream.h` |
| `Bitmap` | Loading, saving, and management for a bitmap image. | `Utils/Image/Bitmap.h` |
| `Clock` | Full-featured clock supporting real-time and fixed timesteps. | `Utils/Timing/Clock.h` |
| `ComputePass` | Encapsulates commonly needed objects for running a compute technique including the program, state, and vars. **NOTE: NOT A `RenderPass`!** Related: `ComputeProgram`, `ComputeState`, `ComputeVars`, `ProgramVars` | `RenderGraph/BasePasses/ComputePass.h` |
| `CPUSampleGenerator` | Interface for implementing a 2D sample generator on the CPU. | `Utils/SampleGenerators/CPUSampleGenerator.h` |
| `CpuTimer` | Basic timer and duration calculation. | `Utils/Timing/CpuTimer.h` |
| `CubicSpline` | Cubic spline functionality. | `Utils/Math/CubicSpline.h` |
| `DebugConsole` | Opens a console and redirects std::out, std::cerr, and std::cin there. | `Utils/Debug/DebugConsole.h` |
| `DebugDrawer` | Draws debug shapes. | `Utils/UI/DebugDrawer.h` |
| `Dictionary` | Dictionary container used to serialize and move around `RenderGraph` and `RenderPass` data. | `Utils/Scripting/Dictionary.h` |
| `DirectedGraph` | A directed graph data structure. | `Utils/Algorithm/DirectedGraph.h` |
| `DirectedGraphTraversal` | Collection of algorithms and operations on a directed graph. | `Utils/Algorithm/DirectedGraphTraversal.h` |
| `DxSamplePattern` | Sample pattern generator for the DirectX 8x MSAA pattern. | `Utils/SampleGenerators/DxSamplePattern.h` |
| `FalcorMath` | Miscellaneous math functions. | `Utils/Math/FalcorMath.h` |
| `FrameRate` | Framerate calculator. | `Utils/Timing/FrameRate.h` |
| `FullScreenPass` | An interface to `BaseGraphicsClass` simplifying shading across an entire texture input, such as for post-processing effects. Outputs `float2 : TEXCOORD` from vertex shader. **NOTE: NOT A `RenderPass`!** | `RenderGraph/BasePasses/FullScreenPass.h` |
| `Gui` | Code to create, renders, and manages UI elements. Implement `onGuiRender()` in your Renderer to add custom UI elements. | `Utils/UI/Gui.h` |
| `HaltonSamplePattern` | Sample pattern generator using the Halton sequence. | `Utils/SampleGenerators/HaltonSamplePattern.h` |
| `Logger` | Logging functionality used throughout Falcor. | `Utils/Logger.h` |
| `ParallelReduction` | Performs a parallel reduction operation on a texture. | `Utils/Algorithm/ParallelReduction.h` |
| `PixelDebug` | Helper for shader debugging using print() and assert() | `Utils/Debug/PixelDebug.h` |
| `PixelZoom` | Magnifies a region of the screen. Available in all applications by default. Hold `Z` to use. While holding `Z`, use mouse wheel to change zoom. | `Utils/UI/PixelZoom.h` |
| `Profiler` | Falcor's CPU and GPU profiler. Use through the macros defined in the file instead of the class itself. Available in all applications by default. Enable by pressing `P`. | `Utils/Timing/Profiler.h` |
| `RasterPass` | An interface to `BaseGraphicsClass` simplifying basic draw, and indexed draw calls. **NOTE: NOT A `RenderPass`!** | `RenderGraph/BasePasses/RasterPass.h` |
| `RasterScenePass` | An interface to `BaseGraphicsClass` simplifying scene rendering. **NOTE: NOT A `RenderPass`!** | `RenderGraph/BasePasses/RasterScenePass.h` |
| `Scripting` | Wrapper and context for running scripts through pybind11. | `Utils/Scripting/Scripting.h` |
| `StratifiedSamplePattern` | Stratified random sample pattern generator. | `Utils/SampleGenerators/StratifiedSamplePattern.h` |
| `StringUtils` | Collection of common string operations not implemented in the standard library. | `Utils/StringUtils.h` |
| `TextRenderer` | Renders text to an FBO. | `Utils/UI/TextRenderer.h` |
| `Threading` | Basic global thread pool. | `Utils/Threading.h` |
| `UserInput` | Mouse and keyboard message types. | `Utils/UI/UserInput.h` |
| `VideoEncoder` | Falcor's video capture feature. Available in all applications by default. Press `Shift+F12` to open UI. | `Utils/Video/VideoEncoder.h` |

## Shaders

| File | Description | Path |
|-----|-----|-----|
| `BRDF` | Library of BRDF implementations. | `ShadingUtils/BRDF.slang` |
| `Helpers` | Miscellaneous helpers for shading. | `ShadingUtils/Helpers.slang` |
| `Lights` | Functions to sample and evaluate lights. | `ShadingUtils/Lights.slang` |
| `Raytracing` | Helpers for raytracing. | `ShadingUtils/Raytracing.slang` |
| `Scene` | Must import to access scene data in a shader. Defines scene data structure and helpers for accessing scene data. Declares resource binding for scene data. | `ShadingUtils/Scene.slang` |
| `Shading` | Helpers for fetching vertex, material, and texture data, and evaluating them against lights using default BRDF's. | `ShadingUtils/Shading.slang` |
| `HostDeviceSharedMacros` |  Data struct definitions and helper code shared between CPU and GPU. | `Data/HostDeviceSharedMacros.h` |
| `HostDeviceSharedCode` | Macros shared between CPU and GPU code. | `Data/HostDeviceSharedCode.h` |
| `HostDeviceData` | Helper file that includes both `HostDeviceSharedMacros.h` and `HostDeviceSharedCode.h`. | `Data/HostDeviceData.h` |
| `Raster` | The default vertex shader used for rasterizing a scene. Defines vertex output struct. | `Data/Raster.slang` |

------------
------------

## Render Passes

Render passes of existing Falcor 3 effects currently remain in the same location.

| Project/Library/Folder Name | Contained Passes | Description | Project Location |
|-----|-----|-----|-----|
| `AccumulatePass` | `AccumulatePass` | Temporal accumulation pass. Takes a texture as input and outputs a temporally accumulated texture. | `Source/RenderPasses/AccumulatePass/` |
| `AmbientOcclusion` | `SSAOPass` | Screen-space ambient occlusion pass. | `Source/Falcor/Effects/AmbientOcclusion/` |
| `BlitPass` | `BlitPass` | Performs a texture blit (copy) using a set filter. | `Source/Falcor/RenderPasses/BlitPass/` |
| `BSDFViewer` | `BSDFViewer` | Browse a scene's materials and view their BSDF slices. | `Source/RenderPasses/BSDFViewer/` |
| `DebugPasses` | `SplitScreenPass`, `InvalidPixelDetectionPass`, `SideBySidePass` | Library of debug utility passes. Contains split screen, invalid pixel detection, and image comparison passes. | `Source/RenderPasses/DebugPasses/` |
| `DepthPass` | `DepthPass` | Rasterizes a depth buffer. | `Source/Falcor/RenderPasses/DepthPass/` |
| `ErrorMeasurePass` | `ErrorMeasurePass` | Measures a texture's error compared to a reference texture. | `Source/RenderPasses/ErrorMeasurePass/` |
| `ForwardLightingPass` | `ForwardLightingPass` | Rasterizes the scene with forward lighting. | `Source/Falcor/RenderPasses/ForwardLightingPass/` |
| `FXAAPass` | `FXAAPass` | Fast Approximate Anti-Aliasing. | `Source/Falcor/Effects/FXAAPass/` |
| `GBuffer` | `GBufferRaster`, `GBufferRT` | Generates a G-Buffer, either through raster or ray tracing. | `Source/RenderPasses/GBuffer/` |
| `ImageLoader` | `ImageLoader` | Loads an image into a texture. | `Source/RenderPasses/ImageLoader/` |
| `MinimalPathTracer` | `MinimalPathTracer` | A minimal brute-force path tracer. | `Source/RenderPasses/MinimalPathTracer/` |
| `PathTracer` | `MegakernelPathTracer` | A forward path tracer using a megakernel with many configurable settings. | `Source/RenderPasses/PathTracer/` |
| `PixelInspectorPass` | `PixelInspectorPass` | Examines details of selected pixel. | `Source/RenderPasses/PixelInspectorPass/` |
| `Shadows` | `CascadedShadowMaps` | Cascaded Shadow Map. | `Source/Falcor/Effects/Shadows/` |
| `SkyBox` | `SkyBox` | Rasterizes a skybox. Can override the scene's environment. | `Source/Falcor/Effects/SkyBox/` |
| `SVGFPass` | `SVGFPass` | Denoising pass using Spatiotemporal Variance-Guided Filtering. | `Source/RenderPasses/SVGFPass/` |
| `TAAPass` | `TemporalAAPass` | Temporal Anti-Aliasing. | `Source/Falcor/Effects/TAAPass.h` |
| `TemporalDelayPass` | `TemporalDelayPass` | Outputs the input texture delayed by a set number of frames. | `Source/RenderPasses/TemporalDelayPass/` |
| `ToneMapping` | `ToneMappingPass` | Performs tone-mapping using one of several operators. | `Source/Falcor/Effects/ToneMappingPass/` |
| `Utils` | `GaussianBlurPass` | Various general utility passes. | `Source/Falcor/Effects/Utils/` |