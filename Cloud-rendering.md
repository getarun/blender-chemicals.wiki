Because most of the (more or less complex) images you render will eat a lot of CPU-time it is useful to get a lot of it. If you do not want to take the fast [computing-devices](http://www.lrz.de/services/compute/) from the LRZ but rather stick  to what you have, try this:

Otherwise go to [render on Linux cluster](https://github.com/getarun/blender-chemicals/wiki/LRZ-Linux-Cluster)

There are different approaches for different kind of problems:  
### Rendering single frames (still images - no animation)  
#### 1a Render with LoKiRender  
1. Grep a bunch of computers in your office and install JAVA on them  
[official Java-Download](https://www.java.com/de/download/) on windows  
`sudo apt-get install openjdk-7-jre` on linuxes  
2. Get  a copy of LokiRender [Loci Render on Sourceforge](http://sourceforge.net/projects/loki-render/) - this neat programm splits of the single image in as many tiles you want to have
3. On each computer call LokiRender and select "Grunt" --- these are the computing nodes used by the master
4. On your computer, just select "Master" if you do not want to include this computer in the group of computing nodes - "Master + Grunt" renders on the master machine, too.
5. The output tiles are sent to the master and put together to get a complete image.

#### 1b Render without LokiRender  
Rendering single frame without creating tiles is possible too, start blender on each computer (same .blender file!!) and within the render menu, select ("Placeholder, and deselect "Overwrite"). Now start the render process on each machine - but be sure, that your /tmp directory and your render output point to the same location and is accessible for all nodes.

#### 1c Cycles rendering  
This enables the possibility to get nice shader nodes on your material, but to improve the time used for sampling (let's say 500 samples for final image), one can choose every computer the render the same image, but with a "seed" for noise-variing on every sample, then use the Network-render Addon (build into blender) to spread the animation frames onto the computers. Composition of the final image through the compositor. Noise reduction through render-pass-composition