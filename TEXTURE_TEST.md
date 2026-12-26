# Testing chair upholstery

Use two deliberately different images for the first pass. A numbered checkerboard on the seat and vertical stripes on the back make a swapped assignment easy to spot.

## Prepare the GLB

Assign separate materials to separate meshes in Blender. The viewer reads **material names**. It trims surrounding spaces and ignores case.

| Part | Example material | Matching rule |
| --- | --- | --- |
| Seat | `Seat - Blue` | Starts with `seat -` |
| Back | `Back rest - Gray` | Starts with `back rest - gray` or `back rest - red` |
| Frame | `Frame` | Neither prefix |

Keep the frame separate. In [index.html](index.html), `mount` collects whole meshes when any slot matches. Then `apply` updates every material on each collected mesh. A frame sharing the seat mesh can therefore pick up the seat fabric.

## Check the result

1. Serve this folder with `python -m http.server 8000 --bind 127.0.0.1`. Open http://127.0.0.1:8000/ and choose **Upload / Replace GLB**.
2. Look for **2 targets ready**. If a count is zero, check the exported material names, including spaces around the hyphen.
3. Load the checkerboard and stripes into the same colour set. Apply both together.
4. Inspect the corners and seams. Stretched squares point to uneven UV scale. Upside-down numbers are a cue to inspect UV orientation because the image loader sets `flipY = false`.
5. Switch to the other set with two different images. Confirm that the frame retains its original finish.
