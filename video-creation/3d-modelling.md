# 3D: building, matching and lighting

All seen in our own models unless linked.

## Detail
- **Don't model what nobody can see.** Removing hidden inner walls and spreading points better cut 63% of the triangles (410,202 to 149,984); the stills look the same. The render was only 24% faster, so do it for file size and building time.
- **Limits by Khronos, the group behind glTF.** [Publishing targets](https://github.com/mlimper/3DC-Asset-Creation/blob/main/asset-creation-guidelines/full-version/sec99_PublishingTargets/PublishingTargets.md)

| Used for | Triangles | File size |
|---|---|---|
| Phone and web, one product | 150,000 | 3 MB |
| Room-planning tools | 40,000 | 1 MB |
| Ad banners | 30,000 | 500 KB |

## Clean surfaces
- **Ripples in reflections usually come from uneven triangles.** Put points close together across a bend and farther apart along it.
- **A bump in a reflection is a sudden change in the bend.** Measure it from point to point. One simple curve beats many small corrections.
- **Round each edge once.** Automatic rounding on edges that are already round makes tiny spikes.
- **Real gaps between parts look made; one smooth lump looks fake.**
- **Fill a hollow inside with one plain black shape,** then look for places where it pokes through, mostly thin corners.

## Matching a real product
- **Collect several photos:** front three-quarter, side, top, rear, close-ups. One good angle hides errors in the others.
- **Judge the whole shape before small defects,** and check left and right early. We got both wrong once.
- **Work out the camera position from the photo,** then compare side by side and laid on top. Without it you can't tell a wrong shape from a wrong camera.

## People and clothes
- **Drop clothes onto the body as simulated cloth.** Leave more slack sideways (9%) than downward (1%): equal slack gave two round belly bulges.
- **Keep a gap between body and seat** in the simulation and let the cushion hide it.
- **Sculpt fine, then cut the triangles once.** Half of them were not visible.

## Ready-made shapes
- **Look at [Poly Haven](https://polyhaven.com/license) before modelling furniture and everyday things.** Free for any use (CC0).
- **For a clay stage take only the shape:** the 1k glTF and its `.bin`, without materials and pictures. Bob loads it directly.

## Light and colour
- **Test light on a plain grey version first.**
- **Black plastic is dark grey** (#24262B to #282A30), not pure black.
- **A room by day needs a brighter garden behind its window,** or it looks like dusk. A lamp on the garden only, plus large soft light from the open front, fixed it.
- **Colour view:** Blender's AgX is made for photo-like results. [Blender manual](https://docs.blender.org/manual/en/latest/render/color_management/displays_views.html) On a brightly printed label it looked washed out and ACES was better. Render one still in each.
- **A browser 3D view is not the final look.** Its light is simpler; judge only the shape there.
