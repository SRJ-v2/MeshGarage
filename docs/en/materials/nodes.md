**English** | [Русский](../../ru/materials/nodes.md)

# Texture nodes and UV nodes

A node shows a texture or a UV layout of a model on the board. It is placed next to the card, and a thread connects it to the card. A texture node shows the file of one slot at full resolution, and a UV node shows the UV layout of one material. With nodes, you can study a model side by side with its maps and find the area of the model that a UV shell covers.

![A card with its texture nodes and its UV node. One UV shell is highlighted on the model.](../img/materials/nodes_overview.webp)<br><sub>Model: [Treasure Chest](https://polyhaven.com/a/treasure_chest) by Rico Cilliers (Poly Haven, CC0)</sub>

## Show all nodes of a card

1. Hover over the card.
2. Press `U`.

   Nodes appear next to the card: one for each texture of the material and one for its UV layout. If the model has several materials, the nodes belong to the material that is open in the table of the **Textures** panel. A card in Clay mode switches to PBR mode.

3. To hide the nodes, press `U` again.

If the card is part of the selection, the key acts on all selected cards.

## Show individual nodes

Switch the card to PBR mode, open the card menu, and go to the **Textures** panel.

- To show one texture, open the slots of its material, and then, in the slot of the texture, select the **On Board** checkbox.
- To show the UV layout of the open material, select the **Show UV0** checkbox. The number in the name of the checkbox is the number of the UV channel.
- To show the UV layouts of all materials, select the **Show UV of All Materials** checkbox above the table.

In the **File Info** panel, the UV icon <img src="../img/icons/file-info-uv.webp" alt="UV icon in the row of a material" height="22"> in the row of a material shows or hides the UV node of that material.

## Where nodes are placed

When a node appears, it takes a free spot next to its card: textures on one side, UV layouts on the other. Neighboring cards move aside to make room for the node.

- To move a node, drag it.
- To resize a node, drag one of its corners.
- When you move or resize the card, its nodes follow it.

When you zoom in on the board, the pixels of a texture node stay sharp, so you can inspect the map up close.

## Highlight UV shells on the model

1. Click a UV shell in the UV node.

   The shell is highlighted in the node and on the model. On a textured model in PBR mode, the texture stays only on this shell, and the rest of the model turns gray.

2. To highlight one more shell, or to remove the highlight from a shell, hold `Ctrl` and click the shell.
3. To remove the highlight from all shells, click an empty area of the node or of the board.

   The texture returns to the whole model.

[![UV shells are clicked one after another in a UV node, and each clicked shell is highlighted on the model.](../img/materials/nodes_shells.webp)](../img/materials/nodes_shells.mp4)<br><sub>Model: [Treasure Chest](https://polyhaven.com/a/treasure_chest) by Rico Cilliers (Poly Haven, CC0)</sub>

If you hover over a shell, it becomes slightly lighter, but only in the node.

## UDIM tiles

A texture with UDIM tiles is shown as a grid of nodes. Each tile has its own cell, and one thread connects the whole grid to the card. A cell without a texture shows the number of its tile. To move the grid, drag it by a gap between the tiles. If you hover over a tile, all UV shells of that tile are highlighted on the model.

## Connect images to slots

You can use an image card that is already on the board as a texture.

1. Switch the model card to PBR mode.
2. Hover over the image card.

   A socket <img src="../img/icons/socket.webp" alt="socket on the edge of a card" height="22"> appears on its left edge.

3. Press the left mouse button on the socket and, without releasing the button, move the cursor toward the model card.

   A list of the model's materials appears next to the model card. If the model has only one material, the slots of that material appear immediately.

4. With the button still down, hover over a material.

   The slots of that material replace the list.

5. Release the mouse button over the slot that you want.

   A thread connects the image card to the model card, and the slot uses the file of this image.

To disconnect the image, drag the end of the thread away from the model card, or delete the image card. You can connect one image to several slots and to several model cards.

## Nodes in renders and projects

Nodes that are shown on the board also appear in rendered images. They are saved with the board.

## See also

- [Textures and slots](textures.md)
- [UV channels and UDIM](uv.md)
- [Text, marks, and images](../board/notes.md)

---

[← Find textures for a model](../materials/texture-search.md) | [Contents](../README.md) | [UV channels and UDIM →](../materials/uv.md)
