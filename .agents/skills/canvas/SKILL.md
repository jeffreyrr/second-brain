---
name: canvas
description: >
  Add images, text cards, PDFs, and wiki pages to Obsidian canvas files
  in this folder, with auto-positioning inside zones. Trigger on /canvas,
  "canvas new", "canvas add image", "canvas add text", "canvas add pdf",
  "canvas add note", "canvas zone", "canvas list", "add to canvas", or
  "open canvas". Format questions use the json-canvas skill.
argument-hint: "[new|add|zone|list] ..."
---

# canvas

Read and write canvas JSON for this wiki. The brain root is the directory that contains `CLAUDE.md`. Canvas files live at `wiki/canvases/*.canvas`. Images and PDFs copied or downloaded for a canvas live at `wiki/canvases/attachments/images/` and `wiki/canvases/attachments/pdfs/`. Paths inside the JSON are relative to the brain root. Never write an absolute path.

For a format question, follow `.agents/skills/json-canvas/SKILL.md`. Read `references/canvas-spec.md` before editing JSON. That file holds the coordinate system and the image-size table.

Source: adapted from the `canvas` skill in [AgriciDaniel/claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian) (MIT).

## Default canvas

`wiki/canvases/main.canvas`. Create the folder on first use. Starter file:

```json
{
  "nodes": [
    {
      "id": "title",
      "type": "text",
      "text": "# Visual Reference\n\nDrop images, PDFs, and notes here.",
      "x": -400, "y": -300, "width": 400, "height": 120, "color": "6"
    },
    {
      "id": "zone-default",
      "type": "group",
      "label": "General",
      "x": -400, "y": -140, "width": 800, "height": 400, "color": "4"
    }
  ],
  "edges": []
}
```

## Operations

### open

`/canvas` with no arguments. If `wiki/canvases/main.canvas` exists, count nodes by type and list group labels. If it does not, create the starter file. Tell the user to open it in Obsidian.

### new

`/canvas new [name]`. Slugify the name. Write `wiki/canvases/<slug>.canvas` with the starter structure and the title set to that name. Add a `## Canvases` section to `wiki/index.md` if it is missing, then:

`- [[canvases/<slug>.canvas]] — <one line>  <!-- sources: 0, updated: YYYY-MM-DD -->`

Append `## [YYYY-MM-DD] query    | canvas <name> → wiki/canvases/<slug>.canvas filed` to `wiki/log.md`. Use the real current date.

### add image

Resolve the file into `wiki/canvases/attachments/images/`. A URL is downloaded there. A local file outside the brain root is copied there. A path already inside the brain root is used as-is. Do not modify an existing file under `raw/`.

Size the node from the image dimensions using the table in `references/canvas-spec.md`. If the dimensions cannot be read, use 320 by 240. Place it with the algorithm below. Append the node and report the zone and coordinates.

### add text

A text node, about 300 by 120, color `"4"`, placed with the algorithm below.

### add pdf

Same resolution as an image, into `wiki/canvases/attachments/pdfs/`. Size is 400 by 520.

### add note

Find the wiki page by name. The node is `"type": "file"` with `file` set to the path from the brain root, about 300 by 100. A web URL is `"type": "link"` with `url`, not a file node.

### zone

`/canvas zone [name] [color]`. Read the canvas. `y` is 60 pixels below the lowest node, or 280 when the canvas is empty. The group is x `-400`, width `1000`, height `400`. Colors are `"1"` red, `"2"` orange, `"3"` yellow, `"4"` green, `"5"` cyan, `"6"` purple. Default color is `"3"`.

### list

List `wiki/canvases/*.canvas` with a node count by type for each file.

## Placement

Read the file before writing. Never reuse an id. A safe id is `[type]-[slug]-[unix-timestamp]`. If that id exists, append `-2`, `-3`, and so on.

```python
def next_position(canvas_nodes, target_zone_label, new_w, new_h):
    zone = next((n for n in canvas_nodes
                 if n.get("type") == "group"
                 and n.get("label") == target_zone_label), None)
    if zone is None:
        max_y = max((n["y"] + n.get("height", 0) for n in canvas_nodes), default=-140)
        return -400, max_y + 60
    zx, zy, zw, zh = zone["x"], zone["y"], zone["width"], zone["height"]
    inside = [n for n in canvas_nodes
              if n.get("type") != "group"
              and zx <= n["x"] < zx + zw
              and zy <= n["y"] < zy + zh]
    if not inside:
        return zx + 20, zy + 20
    next_x = max(n["x"] + n.get("width", 0) for n in inside) + 40
    if next_x + new_w > zx + zw:
        row_bottom = max(n["y"] + n.get("height", 0) for n in inside)
        return zx + 20, row_bottom + 20
    return next_x, min(n["y"] for n in inside)
```

The target zone is `General` unless the user names another label.

## Writes

Validate the JSON before saving: unique ids, edges point at nodes, and file paths stay relative. Report the path, the zone, and the position after every add.
