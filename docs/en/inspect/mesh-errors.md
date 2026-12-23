**English** | [Русский](../../ru/inspect/mesh-errors.md)

# Mesh errors and warnings

This page lists every mesh error and warning that the **Mesh Analysis** section of the **File Info** panel shows after you click **Check Mesh**. For each one, the page says what it means, what it leads to, and how to repair it in a 3D program. To learn how to run the check, see [Check a mesh](mesh-analysis.md).

Each image shows an example made for this guide: 1 marks the correct mesh, and 2 marks the same mesh with the error or warning. Arrows show the direction of the normals. Where the panel words a row differently from the heading, the name of the row follows the heading in parentheses. The panel marks errors in red and warnings in yellow.

## Errors

### Unconnected vertices (unconnected verts)

![A surface with shared vertices, and the same surface split along a row of vertices. The halves are moved apart to show that each half has its own vertices.](../img/inspect/mesh-errors_unconnected-verts.webp)

Unconnected vertices are vertices of one object that lie at the same coordinates but are not connected to each other. The surface is split there.

- Effect: Shading breaks along the split. Smoothing or subdivision opens the surface. A seam appears in the baked map.
- Repair: Merge the vertices by distance.

The row is red if some of these vertices lie on the border of a hole. In that case, the seam was left open, and the surface has a crack. The panel counts the vertices on the border of a hole separately, with the label **on open edges**. The row is yellow if closed pieces only touch each other.

### Pieces inside out

![A ring whose face normals point outward, and the same ring with the normals pointing inward: the back faces are visible.](../img/inspect/mesh-errors_pieces-inside-out.webp)

A piece is inside out when it is closed and the normals of all its faces point inward.

- Effect: An engine that culls back faces shows the inside of the piece or shows nothing. Lighting and baking come out wrong.
- Repair: Flip the normals of the piece, or recalculate the normals to point outward.

### Flipped face normals

![A hemisphere whose faces all point outward, and the same hemisphere with three flipped faces, which are filled with dark green.](../img/inspect/mesh-errors_flipped-face-normals.webp)

A face has a flipped normal when its normal points the opposite way from the normals of the neighboring faces. A face normal shows which way the face points and is set by the order of the face's corners.

- Effect: In an engine, the face is seen from the back or disappears. A slicer might mistake this area for a hole.
- Repair: Flip these faces, or recalculate the normals of the object.

By default, MeshGarage fills back faces with dark green, so flipped faces are easy to see on the card. See the **Back Faces** option in [Clay, PBR, and the Normals view](../viewing/shading.md).

### Non-manifold edges

![Edges shared by two faces, and the same edges with a third row of faces attached to them.](../img/inspect/mesh-errors_non-manifold-edges.webp)

Non-manifold edges are edges shared by three or more faces.

- Effect: The mesh has no definite inside and outside in this area. Boolean operations, bevels, and subdivision can fail or give a wrong result. A slicer might reject the mesh or slice this area incorrectly.
- Repair: Delete the extra face, usually one that was left inside the model, or separate the surfaces.

### Non-manifold vertices (non-manifold verts)

![A continuous surface, and two areas of it that are joined at only one vertex.](../img/inspect/mesh-errors_non-manifold-verts.webp)

Non-manifold vertices are vertices at which two areas of a surface meet without sharing an edge.

- Effect: The same as for non-manifold edges.
- Repair: Split the vertex in two, or join the areas with faces.

### Duplicate faces on shared vertices (duplicate faces)

![A surface without duplicates, and two faces built a second time on the same vertices. The copy is raised so that it is visible.](../img/inspect/mesh-errors_duplicate-faces.webp)

A duplicate face is built on the same vertices as another face and points the same way. In the panel, the full name of the row is **duplicate faces (shared verts)**.

- Effect: The surface flickers and is lit twice. The face count is inflated, and baking gives a wrong result.
- Repair: Delete the copy.

### Overlapping faces with separate vertices (faces on another face)

![A surface without duplicates, and a copy of two faces with its own vertices. The copy is raised so that it is visible.](../img/inspect/mesh-errors_faces-on-another-face.webp)

Some faces lie exactly on another face but are built on their own vertices. Usually they are a copy that was made in place and never deleted. In the panel, the full name of the row is **faces on another face (verts not shared)**.

- Effect: The two surfaces flicker, each covering the other in turn. The model has more polygons than you see on the screen.
- Repair: Delete the extra copy.

### Twisted polygons (twisted polys)

![A quad with its corners in order, and a quad whose outline crosses itself.](../img/inspect/mesh-errors_twisted-polys.webp)

A twisted polygon has an outline that crosses itself, because its corners are stored in the wrong order.

- Effect: The polygon is split into two triangles that face opposite ways.
- Repair: Delete the polygon and build it again with its corners in order.

### Vertices without a position (verts without a position)

A vertex has no position when the file stores values that are not numbers in place of its coordinates. Such vertices are not highlighted on the model, because they have no position in space.

- Effect: A program might not open the file, or it might show faces that run off to infinity.
- Repair: Delete these vertices in the program that created the file, and export the file again.

## Warnings

The rows in this section do not necessarily mean an error. What they report is often intentional, but it is worth checking.

### Polygons with reversed vertex normals (polys with reversed vertex normals)

![A hemisphere with vertex normals that point outward, and the same hemisphere with the vertex normals of four faces pointing inward: this area looks black.](../img/inspect/mesh-errors_reversed-vertex-normals.webp)

A polygon has reversed vertex normals when its vertex normals point the opposite way from the face itself. Vertex normals set the shading. The face is not flipped: its face normal is correct. For a format that stores only triangles, the row is named **tris with reversed vertex normals**.

- Effect: The area is lit as if from behind and looks dark.
- Repair: Recalculate the vertex normals, or remove the custom normals of these faces.

On the small smoothed bevels of game models, normals like these are often set on purpose. Check whether the model is shaded correctly in this area.

### Faces back to back

![A surface without duplicates, and a copy of two faces on the same vertices that points the opposite way. The copy is raised so that it is visible.](../img/inspect/mesh-errors_faces-back-to-back.webp)

Faces are back to back when one is built on the same vertices as the other but points the opposite way. Together, the two faces form a two-sided sheet.

- Effect: In an engine, a sheet like this might flicker or be lit incorrectly.
- Repair: Delete one of the two faces, and assign a two-sided material to the remaining face.

### Degenerate faces (faces without area)

![A row of three quads, and the same row with the middle quad collapsed into a line.](../img/inspect/mesh-errors_faces-without-area.webp)

Degenerate faces are polygons whose vertices all lie on one line or at one point. The area of such a face is zero.

- Effect: The face has no normal, so shading and baking show a dark line or a bright dot there.
- Repair: Merge the vertices of the face, or delete the face and fill the hole.

### Faces that use a vertex twice (faces using a vert twice)

A face uses a vertex twice when its outline passes through the same vertex two times.

- Effect: The triangulation of the face is unpredictable.
- Repair: Delete the face and build it again.

### Broken faces

Broken faces have fewer than three corners, or one of their corners refers to a vertex that does not exist. Such faces are not highlighted on the model.

- Effect: Programs skip these faces or do not open the file.
- Repair: Export the model again from the program in which it was made. If the faces remain, delete them in that program.

### Loose vertices (loose verts)

![A hemisphere in which every vertex belongs to a face, and the same hemisphere with loose vertices around it.](../img/inspect/mesh-errors_loose-verts.webp)

Loose vertices are vertices that no face uses.

- Effect: The size and the center of the model are calculated incorrectly, because these vertices count toward its bounding box. The file is larger than it needs to be.
- Repair: Delete the loose vertices.

### Non-planar polygons (non-planar polys)

![A flat quad, and a quad with one corner raised out of the plane.](../img/inspect/mesh-errors_non-planar-polys.webp)

Non-planar polygons have four or more corners that do not lie in one plane. A polygon is counted when it deviates from the plane by more than 5% of its size.

- Effect: Each program triangulates a polygon like this in its own way, so the shape differs from program to program.
- Repair: Triangulate these polygons yourself, or flatten them.

### Concave polygons (concave polys)

![A convex hexagon, and a hexagon with one corner pushed inward.](../img/inspect/mesh-errors_concave-polys.webp)

Concave polygons have four or more corners, and at least one of the corners is pushed inward.

- Effect: A program or an engine might triangulate the polygon incorrectly, so that one triangle covers the notch.
- Repair: Split the polygon into convex parts.

## What is not an error

- **open edges**

  Open edges belong to only one face: they are the borders of open surfaces and of holes. Their number is shown in the **Geometry** section. In models for games and renders, surfaces are often left open.

## See also

- [Check a mesh](mesh-analysis.md)
- [File Info panel](file-info.md)
- [3D print checks](../print/print-checks.md)

---

[← Check a mesh](../inspect/mesh-analysis.md) | [Contents](../README.md) | [Play animation →](../animation/playback.md)
