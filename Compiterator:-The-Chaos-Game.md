#### [Open the Compiterator](https://magicgonads.github.io/compiterator/index.html)

## Controls

* `space`: Toggle RENDER/EDIT modes   
* `L alt` **HOLD** + LMB: Add node {EDIT}    
* `L mouse` **HOLD**: Delete node {EDIT}     
* `up arrow`: New layer {EDIT}   
* `down arrow`: Delete top layer {EDIT}     
* `right arrow`: Next layer {EDIT}    
* `left arrow`: Previous layer {EDIT}    
* 'R': Clear render {RENDER}
* `E`: Cycle iteration mode and mouse input {RENDER}    
* `B`: Cycle colour mode (clears window also) {RENDER}   
* `N`: Cycle node exclusion {RENDER}    
* `M`: Cycle layer exclusion {RENDER}    
* `<`: Decrease colour cycle depth {RENDER}    
* `>`: Increase colour cycle depth {RENDER}    
* `enter`: Save Image {RENDER}    

## Instructions
In edit mode (default state):    
   place nodes in different layers to inform the kind of image that will be generated in render mode.   
   Use the up and down arrow keys to increase or decrease the total number of layers.   
   Use the right and left arrow keys to select the current layer that the new node will be part of.   
   Alt + Left Click to place a node at the cursor, an already existing node at the cursor will be overridden.   
   Hold left click to remove any nodes at the cursor, it will not remove a node if it is the last of its layer.   
Press spacebar to move to render mode.   

In render mode:   
You can save the image in render mode using the enter key.   
_NOTE: If your window resizes due to the downloads bar popping up it will clear the render mode but the image can still be saved._   
To clear the screen press R or go to edit mode and then back to render.   
Pressing E will cycle the different algorithms for the chaos game, it will not clear the screen.   
The mouse behaves differently in each algorithm:   
* In the first mode clicking will draw the plot towards the cursor, this is not a useful feature.
* In the second mode, clicking will set the complex parameter for the linear interpolation algorithm, drag the mouse around slowly to see accumulative effects.
* In the third mode, clicking will set the complex parameter for the constant distance algorithm, drag the mouse around slowly to see accumulative effects.      
                           
You can cycle through different modes of the colours shown by pressing B. This will clear the screen.   
The depth to which the colour algorithm refers to can be increased or decreased by using `>` and `<`.    
This will increase the time it takes the render to fill but it can allow for a clearer exploration of the self-similarities and symmetries in the fractal structures produced.

## Background Information

   At 50% probability each iteration there is a chance that a new layer is chosen at random, this could include the layer previously selected.
   Each iteration in the chosen layer a single node is chosen at random, it also can include the node that was previously selected.  
## Examples

