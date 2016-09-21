The babylon file format groups objects together by parent ID. This is usable for multi-prim objects. However, we still have to deal with viewer faces that can have different materials assigned.

Looking at the file structure, exporting for every individual prim is relatively straightforward:
For every face:
* Collect all vertices for all faces
* Collect all indices for all faces
* Collect all normals for all faces
* Collect all UVs for all faces

Then

* Create a new entry in meshes
* Give each 
* Give each prim vertexData a unique ID
* Export vertices (as "positions")

Then for each prim face:
* 

Moving from prim face materials to babylon materials 



