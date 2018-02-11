Welcome to the MultiNode wiki!

**Node based programming**
- graphical ui
- advantages

**Sockets, values & Drive types**
- push / pull ,when to use, how to configure, connecting push to pull and vice versa
- Value, current status and eventual status
- node.process, processinternal

**Nodemanager**
- autoprocess
- (de)registration of nodes
- announce?

**Implementing nodes**
- fixed nr sockets
- variable nr sockets
- registering to factory
- serialization

**proxynodes & channels**
- text in comments
- udp for chip to chip, websocket for ui panels

**graphicsnodes, shapenodes & rendering**
- points: 2d/3d
- getstackedcolor, colorat, intersects
- implementation of shapes
- implementation of special layers: blur / image
- future plans: as nodes

**platform specific implementations**
- factories & interfaces
- directory structire

**ui & client**
- composer project
- websocket
- documeted messages

**saving / opening compositions**
- filesystem / spiffs / sd
- from client?


# (planned) Nodes
Extra qc patches:
https://github.com/rybotron/EMIT-Quartz-Composer-Library/tree/master/Quartz%20Composer%20Patches

**Math:**
- Add, Subtract, Divide, Multiply, Modulo
- Floor, Min, Max, Rescale, Constrain
- <, >, =, !=, >=, <=
- Sin, cos, tan, atan2, 
- Expression editor
- min, max, avg

**Logic:**
- And, Or, Xor, Not
- Sample and hold
- FlipFlop (Set/Unset)
- Toggle
- Watcher
-Counter

**Data**
- Multiplexer 
- Demultiplexer

**Time, sequence generation**
- Smooth, Integrator, Differentiator
- Patch time
- BPM
- LFO
- Random
- Stopwatch
- Sequencer/Event trigger, will bang outputs on specified times after triggered

**Color**
- RGBA to Color
- HSLA to Color
- Color to RGBA
- Color to HSLA
- Color smooth

**2D Shapes**
- Line
- Rect
- Circle
- Triangle
- Hexagon

**3D Shapes**
- Line
- Cuboid
- Sphere
- Pyramid
- Cone

**Special graphics layers**
- Camera, will project 3d shapes into a 2d plane
- Blur
- Anti Alias
- Image from file
- Color from expression
- Blend: Add, Lighter, Darker
- Mask

**Communication**
- Proxy
- Websocketproxy
- Http rest client

**I/O**
- Midi in 
- OSC in
- PinInput 
- PinOutput
- AnalogPinOutput
- Play audio/video file (single or random from directory)
- Serial in
- Keyboard in
- Mouse in

**Control**
- Iterator 
- Macro
- Poller
- Conditional
- Splitter/Converter
- Send / Receive

**LED?**
(Not sure if this will become nodes or implemented differently)
- RenderNode (create list of pixel values from GraphicsNode + PixelPos)
- PixelPos from: File / Formula / Hardcoded / UDP(live moving pixels)
- broadcast udp
- broadcast Artnet
- output DMX
- output as ws2801 / ws2811 / apa102 etc
- 





