The generation of shapes as is consists of the following steps:

1. Generate a cube of random dimensions between 1 and 20

```
width = random.uniform(1, 20)
depth = random.uniform(1, 20)
height = random.uniform(1, 20)

# Create first cube
bpy.ops.mesh.primitive_cube_add(size=1, location=(0,0,0))
cube1 = bpy.context.active_object
cube1.scale = (width, depth, height)
```
The way blender classifies objects means that we have to set cube1 to be the active object and perform operations on it. We can refer to the object later by typing the code `cube1.name = 'cube1'` This seems redundant but the name that you use to recall the object is different than the name of the variable that holds the object. The .name is a property of the specific object you are editing and the variable is used to call functions on that object.