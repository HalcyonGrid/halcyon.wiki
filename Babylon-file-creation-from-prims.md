The babylon file format doesn't seem to have a way to group together multiple meshes into one object. This is problematic for multi-prim objects.

Exporting for every individual prim is relatively straightforward:
For every face:
* Collect all vertices 
* Collect all indices
* Collect all normals
* Collect all UVs

Then

* Create a new entry in meshes
* Give each 
* Give each prim vertexData a unique ID
* Export vertices (as "positions")

Then for each prim face:
* 

Moving from prim face materials to babylon materials 



