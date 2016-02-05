As it may take a lot of time for the unexperienced user to get into the rather complex GUI of blender I designed a workflow for flawless rendering.

####Scenes:
1. Every "real-world" situation you want to show goes into another scene.  
2. Substrates (Ag/Cu (100),(110),(111)) are created with the python/blender scripts and saved as blender files.  
These are linked from external blender files. Copy those in the same direectory as your working blender file.  
3. Molecules are created and saved in the blender file itself (scene: origin -- Molecules) and linked _within_ the blender document
4. For every Camera in the scene - link it to a keyframe in animation view
5. Render Layers are as such:  
               1.   Substrate (choose correct layer or link correct ones)  
               2-x. Things you want to show. Put each setup for an image in this render-layer configuration.
6. Render the animation (this creates a number of frames [each frame represents a single camera] with the different render layers included when choosing .exr file format)
7. Composite the final image :)