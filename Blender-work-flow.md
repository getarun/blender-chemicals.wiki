As it may take a lot of time for the unexperienced user to get into the rather complex GUI of blender I designed a workflow for flawless rendering.

####Scenes:
1. Every "real-world" situation you want to show goes into another scene.  
2. Substrates (Ag/Cu (100),(110),(111)) are created with the python/blender scripts and saved as blender files.  
These are linked from external blender files. Copy those in the same direectory as your working blender file.  
3. Molecules are created and saved in seperate blender files, too, import them easily. 
4. For every Camera in the scene - link it to a keyframe in animation view, then do animation rendering to render all cams in one shot. (Python script awailable, too)  
5. Render Layers are as such:  
               1.   Substrate (choose correct layer or link correct ones)  
               2-x. Things you want to show. Put each setup for an image in this render-layer configuration.
6. Render the animation (this creates a number of frames [each frame represents a single camera] with the different render layers included when choosing .exr file format)
7. Composite the final image :)  

####Overlay rendered molecules over STM/AFM data
1. Import your data as pixel-map (png etc) and set it as background in the scene.
    a. Go to Top view and set background (x-y-plane). Display it only in this plane.
2. Scale molecules (remember 1bu=1nm default) to match image (10x10 bu)
3. Apply scaling factor to all items in scene to make them match.
 
####Deformation of Molecules:
1. Get your molecule into blender as single atoms, first. Set ` join = False` in whatevermolecule-to-blender.py
2. Reorient the molecule to match the coordinate system, so that it is in the x-y-plane
3. Create (in Object mode) bones and scale them to the correct size to act like real bones in a body
4. For each rotating part of the molecule add an bone
5. Mark (shift-rightclick) on the atoms (twice if you did `vdW spheres = True`
6. Select the bone last and hit `Ctrl+P` to set the bone as parent of the atoms. Select _____ _________
7. If there is a more chain like structure where one bone is connected to another you may  
   a: Set the bones as parent from outer to inner ones OR  
   b: Select the bone and extrude (`E`) it in edit mode.  
8. Test it by rotating the bone. The atoms should behave the same.
9. With the molecule beeing in the AM1 calculated rotation etc, select all (bones and atoms) and apply Rotation and Scale with `Ctrl+A`.
10. When doing transformations, you can always check them in the `N`-shelf of the viewport. You can lways switch back by setting all to rotaion back to 0.

###Rendering part of the viewport
In 3D-View one can render part of the current window by selecting it with `Ctrl+B` then hold-left-click select area. Set the viewport display to "rendered".  
!!Warning!! This will also reset the current render setup to render only the selected area (`bor`), unselect in render properties to render whole camera view again.  

### To Do: Setup shareable material-file
