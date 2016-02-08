======
Standard environment
======
Please be sure to refer to additional packages needed if not already in the Header:  

`#!/usr/bin/env python`  
`# -*- coding: UTF-8 -*-`  
`import bpy`  
___  
1. Simply create a new paragraph and describe in a few words, what you have considered and how you solved issues.  
2. Script files may be uploaded within blender-files, to show the output,too (Default>=Scripting-view, upper panel)  
___  
##### Render all cameras  
![Uploaded blend file](http://getarun.lima-city.de/blender-chemicals/render-all-cameras.blend)
![](http://getarun.lima-city.de/blender-chemicals/render-output-3/Full-view-TOP.png)

#!/usr/bin/env python
# -*- coding: UTF-8 -*-
import bpy 


import os
path = "./"
def render_all_cameras(path):

	scene = bpy.context.scene
	for ob in scene.objects:
		if ob.type == 'CAMERA':
			bpy.context.scene.camera = ob
			print('Set camera %s' % ob.name )
			file = os.path.join(path, ob.name )
			bpy.context.scene.render.filepath = file
			bpy.ops.render.render( write_still=True )
render_all_cameras(path)
___  
