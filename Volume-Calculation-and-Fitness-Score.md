Volume calculation using the tetrahedral method:

Say we want to find the volume for a cube with 12 polygons. All meshes are made of triangles.
![cube](https://user-images.githubusercontent.com/49822262/219796863-b7edecf7-9085-40e5-b3b0-b481ab3881e1.png)

One way of finding the volume of this cube would be to split it into 12 different tetrahedrons. This would be done by creating a vector from the origin to every vertex of the triangles. This tetrahedron would look like this:
![Screenshot 2023-02-17 163501](https://user-images.githubusercontent.com/49822262/219798260-772950fc-f322-4c16-91ce-0aa2d0a9b4af.png)

Now, imagine adding all the tetrahedrons created like this for every polygon on the cube. You would get the volume of the cube. This makes sense if the cube is centered at the origin. If it were not then the tetrahedron would include an area outside of the cube as the vectors pointing to each vertex would have to come from the origin and those vectors make up the edges of the tetrahedron. However, this is taken into account because the normals of the polygon faces are preserved. Meshes are generated in such a way that preserves the winding order of the polygons.
![winding-order-triangle-unity](https://user-images.githubusercontent.com/49822262/219797484-ec9b53cc-d7f0-4377-8de1-fbff02af3007.png)

The equation for volume is:
![latex](https://user-images.githubusercontent.com/49822262/219797549-93eaa111-61b6-4e29-b14b-cc1313d7ba47.png)

Since the winding order is different for opposite sides of the cube there will be a negative volume that cancels out the extra bits outside of the cube as shown here where the red volume is negative and the blue is positive. The purple volume is the addition of these two.
![polys](https://user-images.githubusercontent.com/49822262/219797734-389ebb0c-049c-4927-a54e-2a5a50efe721.png)
Lastly, the formula for the area comes from the determinant of a 3x3 linear transformation that would take the 3 basis vectors in 3 space to the 3 vectors of the polygon. This would give a parallelpiped volume created by these vectors, but there are 6 equal sized tetrahedrons that fit in this parallelpiped so we can divide the volume by 6 to get the area of the tetrahedron. Here is the parallelpiped with the tetrahedron highlighted:

![Screenshot 2023-02-17 163520](https://user-images.githubusercontent.com/49822262/219798310-8e40190c-0794-4174-95cf-edd77989fbf0.png)
