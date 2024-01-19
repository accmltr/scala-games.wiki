## Overview

The game engine is made up of the following packages:
1. `core`
2. `render`
3. `input`
4. `physics`
5. `ui`
6. `audio`

The entire engine is meant to be minimal, and provide a clean and concise solution to creating game prototypes. Each package serves a clear purpose and solves its own problem.

It is, however, also designed to be extendable. Allowing for feature rich libraries to be built along side it, in order to improve its functionality and performance.

### Rendering

The `render` package does window creation, contains the system for rendering frames and drawing polygons, sprites and basic shapes. This is where the frame-rate is determined.

It also provides the option to plug in custom shaders and render managers, which can be used to make the render pipeline more efficient and also add visuals to your project that would not otherwise be possible. For most projects however, the included features should be more than enough to get prototypes of your ideas up and running.

### Input

The `input` package listens to input events given by the operating system to the window manager and provides a mechanism to listen in on these events or check the current state of different inputs.

### Physics

The `physics` package, collision detection and rigid-body simulation is done. The physics simulation runs at a fixed frame-rate, in order to be consistent even when the processing power of the system it runs on fluctuates, or if it runs on various systems of varying power.

### UI

The `ui` package contains the basic elements required to build a functional user interface, such as buttons, panels, text, lists and more. It is designed to be easily extendable to further add features to these basic elements or create entirely new UI frameworks.

### Audio

The `audio` package is very simple, and only provides a system that can play audio clips in stereo, based on their given position - which is at the screen center by default. It can play clips in parallel and offers a clip-manager which can be used to simplify keeping track of which clips are being played by which sources.

### Core

Finally, the `core` package brings all the other packages together and provides the building blocks needed to build almost any game, the `World` class and the `Entity` class. The `World` class automatically uses the systems from all the other packages in the engine, and manages the entity life-cycle along with providing engine callbacks. It also acts as an index to the rest of the engine framework and the engine settings.