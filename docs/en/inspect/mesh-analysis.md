**English** | [Русский](../../ru/inspect/mesh-analysis.md)

# Check a mesh

The **Check Mesh** button checks the mesh of a model and reports errors and warnings. They include unconnected vertices, flipped faces, incorrect normals, non-manifold edges and vertices, and concave polygons. Not every finding is an error. Some findings are only warnings, which are worth checking. Each finding is counted and explained with a drawing, and you can highlight almost every finding on the model. Run the check before you hand off a model, and whenever a model shades or bakes incorrectly.

The check works with all supported formats. It does not change the model file.

## Run the check

1. Hover over the card and press `I`.

   The **File Info** panel opens next to the card.

2. In the **Mesh Analysis** section, click **Check Mesh**.

   While the check runs, a progress indicator spins in the section. You can keep working during this time.

3. Read the result.

   Each error and each warning has its own row with a count. Red marks the errors, which cause problems with the model in an engine or in printing. Yellow marks the warnings: they do not necessarily interfere with work on the model, but they are worth checking. The **no errors found** row means that the check found nothing.

![The Mesh Analysis section after a check, and the tooltip of one row with the drawings Correct and With the error.](../img/inspect/mesh-analysis_result.webp)

MeshGarage saves the result. The next time you open this file, the section shows the result immediately. If the file has changed, run the check again.

## Show findings on the model

1. Hover over the name of an error or warning.

   A tooltip appears with two drawings: **Correct** and **With the error**. The places where the error or warning was found are highlighted on the card: faces as colored patches, vertices as dots, and edges as lines.

2. To keep the highlight, click the name.
3. To examine these places, orbit the model and zoom in on the board. Highlights behind the surface of the model are fainter.
4. To remove the highlight, click the name again.

[![After you click the name of an error, the faces with this error stay highlighted while you orbit the model.](../img/inspect/mesh-analysis_marks.webp)](../img/inspect/mesh-analysis_marks.mp4)

## Show only objects with errors

If a model consists of many objects, you can find the errors faster with everything else hidden.

1. Click the icon <img src="../img/icons/mesh-error-icon.webp" alt="icon at the start of an error row" height="22"> at the start of an error row.

   The card shows only the objects and sub-objects that have this error.

2. To show the whole model again, click the icon again. The highlight stays on. To remove it, click the name of the error.

### Show cracks at unconnected vertices

Unconnected vertices lie exactly on top of each other, so the cracks in the surface cannot be seen. To make the cracks visible, do the following:

1. On the card, show only the objects that have the **unconnected verts** error, or click the name of this error.
2. Hover over the card and press `Space`.

   The sub-objects that only touch each other move apart, and the cracks become visible.

3. To move the sub-objects back into place, press `Space` again.

![Three views: a set of three objects, only the hemisphere that has unconnected vertices, and the same hemisphere after Space is pressed, with its upper part moved away from the lower part.](../img/inspect/mesh-analysis_isolate.webp)

In the image, 1 is the whole model, 2 is only the object with the error, and 3 is the crack between the sub-objects.

## Notes on the results

- In OBJ, FBX, PLY, and USD files, errors are counted on the polygons of the model: a quad stays a quad. In STL, glTF, 3MF, STEP, and IGES files, errors are counted on triangles.
- Some rows appear even before you run the check: non-manifold edges, degenerate faces, and, for models made only of triangles, reversed vertex normals. To see these places on the model, run **Check Mesh**.

> [!NOTE]
> A file with more than 30 million polygon corners is too large for a full check. The section says so.

## Open edges are not an error

The number of open edges is shown in the **Geometry** section without a warning. In models for games and renders, surfaces are often left open. For 3D printing, open edges matter, because a slicer needs a closed surface. Before you print the model, use a 3D program to fill the holes in the mesh.

## See also

- [Mesh errors and warnings](mesh-errors.md)
- [File Info panel](file-info.md)
- [Hide objects and explode a model](../viewing/parts.md)

---

[← File Info panel](../inspect/file-info.md) | [Contents](../README.md) | [Mesh errors and warnings →](../inspect/mesh-errors.md)
