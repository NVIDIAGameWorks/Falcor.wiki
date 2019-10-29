# Mogwai Scripting

## Global configuration

```python
# Scene
m.loadScene(fn)     # Load scene/model file
m.scene()           # Get scene

# Graphs
m.addGraph(graph_name)    # add an graph to Mogwai. You'll need to create the graph yourself using the graph API
m.activeGraph()           # Get the active graph
m.activeGraph(graph_name) # set active graph
m.removeGraph(graph_name) # remove graph

# Window Configuration
m.resizeSwapChain(1920, 1080) # Resize the window and swap-chain
m.ui(true)                    # Show/hide the UI

# Scripts
m.script(filename)         # Run script
m.saveConfig(filename)     # Save config

# App
m.help()               # Print help message
```

## Global functions

```python
renderFrame()        # Render a frame. If the clock is not paused, it will advance by one tick. 
                     # You can use it inside for-loops, for example to loop over a specific time-range

exit()               # Exit Mogwai

```

## Time controls

```python
t.now(0)        # Set time in seconds
t.framerate(0)  # Set animation frame rate in fps, or 0 for wall-clock time 
t.frame(0)      # If framerate() is not zero, you can use the following function to set the current frame
t.pause()       # Pause time
t.step()        # Step to the next frame (when time is paused)
t.exitTime(s)   # Exit at time s in seconds
t.exitFrame(n)  # Exit at frame N
```

## Frame capture

The frame capture will always dump the marked graph output. You can use `graph.markOutput()` and `graph.unmarkOutput()` to control which outputs to dump.

Note that the frame counter starts at zero in Falcor (it starts by default at one in Maya, so the frame numbers may be offset by one frame).

Note also that the frame counter is not advanced when time is paused. If you capture with time paused, the captured frame will be overwritten for every rendered frame.


```python
fc.outputDir(".")             # Set output directory
fc.baseFilename("Mogwai")     # Set the base filename. The frameID and output name will be appended to it
fc.capture()                  # Capture the current frame
fc.frames(graph, [10, 23, 1]) # Set a list of frames to capture
fc.print()                    # Print the requested frames to capture for all available graphs
fc.print(graph)               # Print the requested frames to capture for the specified graph
fc.ui(true)                   # Show/hide the UI
```

Example:
```
# Frame Capture
fc.outputDir("../../../Source/Mogwai")
fc.baseFilename("Mogwai")

g = m.activeGraph()
fc.frames(g, [20, 50, 32])
```

## Video capture
The video capture will always capture the marked graph output. You can use `graph.markOutput()` and `graph.unmarkOutput()` to control which outputs to dump

```python
# Video capture commands
vc.ui(true)      # Show/hide the UI
vc.codec()       # Set the codec - Raw, H264, HEVC, MPEG2, MPEG4
vc.fps(11)       # Set the framerate
vc.bitrate(4000) # Set the bitrate
vc.gopSize(8)    # Set the GOP size
vc.ranges()      # Set a list of time ranges to capture
vc.print()       # Print the current configuration for all available graphs
vc.print(graph)  # the current configuration for the specified graph
```

Example:
```python
# Video Capture
vc.outputDir(".")
vc.baseFilename("Mogwai")
vc.codec(Codec.H264)
vc.fps(60)
vc.bitrate(4.000000)
vc.gopSize(10)
vc.ranges(g, [[30, 300]])
```

## Render Graphs

Run `RenderGraphEditor` to visually edit graph and save graph .py file.

Example:
```python
def render_graph_DefaultRenderGraph():
	DefaultRenderGraph = RenderGraph("PathTracerGraph")
	loadRenderPassLibrary("ErrorMeasurePass.dll")
	loadRenderPassLibrary("AccumulatePass.dll")
	loadRenderPassLibrary("GBuffer.dll")
	loadRenderPassLibrary("MinimalPathTracer.dll")
	loadRenderPassLibrary("PathTracer.dll")
	loadRenderPassLibrary("PixelInspectorPass.dll")
	AccumulatePass = RenderPass("AccumulatePass", {'mDoAccumulation': True})
	DefaultRenderGraph.addPass(AccumulatePass, "AccumulatePass")
	ToneMapping = RenderPass("ToneMapper", {'operator': ToneMapOp.Aces, 'exposureKey': 0.041999999433755875, 'whiteMaxLuminance': 1.0, 'luminanceLod': 16.0, 'whiteScale': 11.199999809265137})
	DefaultRenderGraph.addPass(ToneMapping, "ToneMapping")
	GBufferRaster = RenderPass("GBufferRaster", {'cull': CullMode.CullBack})
	DefaultRenderGraph.addPass(GBufferRaster, "GBufferRaster")
	PathTracer = RenderPass("PathTracer")
	DefaultRenderGraph.addPass(PathTracer, "PathTracer")
	DefaultRenderGraph.addEdge("AccumulatePass.output", "ToneMapping.src")
	DefaultRenderGraph.addEdge("GBufferRaster.posW", "PathTracer.posW")
	DefaultRenderGraph.addEdge("GBufferRaster.normW", "PathTracer.normalW")
	DefaultRenderGraph.addEdge("GBufferRaster.bitangentW", "PathTracer.bitangentW")
	DefaultRenderGraph.addEdge("GBufferRaster.diffuseOpacity", "PathTracer.mtlDiffOpacity")
	DefaultRenderGraph.addEdge("GBufferRaster.specRough", "PathTracer.mtlSpecRough")
	DefaultRenderGraph.addEdge("GBufferRaster.emissive", "PathTracer.mtlEmissive")
	DefaultRenderGraph.addEdge("GBufferRaster.matlExtra", "PathTracer.mtlParams")
	DefaultRenderGraph.addEdge("PathTracer.color", "AccumulatePass.input")
	DefaultRenderGraph.markOutput("ToneMapping.dst")
	return DefaultRenderGraph

DefaultRenderGraph = render_graph_DefaultRenderGraph()
try: m.addGraph(DefaultRenderGraph)
except NameError: None
```