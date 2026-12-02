---
load: on-demand
description: Rules for finding coloured or moving regions in footage with Python and OpenCV, then turning them into After Effects layers or a transparent overlay video. Not live, run on demand. The Python helper and its environment, running it from an AE panel without freezing AE, source and time mapping, detection, stable IDs, the JSON sidecar, building keyframed layers and testing with a synthetic clip. Read before writing or changing the analysis script, the sidecar format or the code that builds layers from it.
---

# Footage Analysis Rules

Rules for tools that scan an existing footage file for regions (by colour or by motion), save what they found frame by frame, and draw graphics from it: boxes, markers, lines and labels. The scan runs when the Designer clicks a button, not live. This skill sits on top of `platform/after-effects`, which owns the panel, install, undo, match name and testing rules. The same scan can also draw a transparent overlay video for Premiere or Resolve.

---

**The Python helper has its own environment in the repo**
The analysis code lives in `analysis/` with its own `.venv/` (Homebrew Python, never the system Python or a global install) and a pinned `requirements.txt` (`opencv-python-headless`, `numpy`). Add a `setup.sh` the Designer runs once to create the venv. The AE panel calls the venv's Python by absolute path. It never relies on `python3` being on the PATH, because AE does not load the shell profile. The panel stores the repo location in its settings (`app.settings`) and checks that the venv exists before running, with a plain message if it doesn't.

**A failed response looks like:**
- `system.callSystem("python3 analyse.py ...")`, which picks up whatever Python AE happens to find
- Installing OpenCV globally
- A panel that fails silently when `setup.sh` was never run

---

**Don't freeze AE while the scan runs**
`system.callSystem` blocks AE until the command returns. Start the scan in the background (`nohup ... > log 2>&1 &`), have the script write a small progress file (frames done, total, error), and poll it from the panel with `app.scheduleTask` to update a progress line. The panel builds layers only once the progress file says the scan finished. Quote every path passed to the shell, since footage paths often contain spaces.

**A failed response looks like:**
- AE showing a spinning wheel for a minute with no sign of progress
- Building layers from a half-written sidecar
- A scan that breaks on a file called `Shot 01 final.mov`

---

**Scan the source file and map frames to comp time**
The input is the selected layer's source file (`layer.source.mainSource.file.fsName`). Refuse precomps, solids and layers with time remapping or a time stretch other than 100%, and say why: the scan sees the raw file, so those layers would put graphics in the wrong place or at the wrong time. Ask the Designer to render them out first. Frame `n` of the file lands at comp time `layer.startTime + n / frameRate`, using the footage's frame rate from AE, not the one OpenCV reports. Parent every generated layer to the footage layer and write positions in the footage's own pixel coordinates, so moving or scaling the footage carries the graphics with it. Check with a saved test frame that boxes sit on their regions.

**A failed response looks like:**
- Using OpenCV's reported frame rate when AE interprets the clip differently
- Boxes drifting off their regions once the footage layer is scaled or moved
- Silently scanning a time-remapped layer

---

**Detection is plain OpenCV, scanned at reduced size**
- **Colour:** convert to HSV, threshold around the picked colour with a tolerance (hue wraps around at red), clean up with morphological open and close, then `connectedComponentsWithStats`.
- **Motion:** blur, difference against the previous frame or a background subtractor (`createBackgroundSubtractorMOG2`), threshold, dilate, then find contours.

Scan at a reduced size for speed and scale the results back to full size. Drop regions below a minimum area and keep at most a maximum number per frame. Every threshold, size limit and count is a setting in the panel, passed to the script as arguments, never a constant in the code.

**A failed response looks like:**
- A colour threshold that misses red because hue wrap-around wasn't handled
- Scanning 4K frames at full size when half size finds the same regions
- A minimum area hardcoded in the Python

---

**Regions keep stable IDs and don't jitter**
Match regions from one frame to the next (by overlap or nearest centre) so each tracked region keeps one ID for its life. Drop tracks shorter than a few frames, let a track survive a short gap without a new ID, and smooth positions and sizes (for example, an exponential moving average) so boxes don't shake. IDs are what labels show and what one layer per region is built from, so they must not swap or flicker.

**A failed response looks like:**
- A new box and a new ID label every frame
- Two crossing regions swapping IDs
- Boxes that shake by a few pixels on a still subject

---

**Results go in a versioned JSON sidecar**
The script writes one JSON file per scan: a `version` field, the source path, width, height, frame rate, frame count, every setting used, and per frame the regions with `id`, `x`, `y`, `w`, `h`, centre, area and average colour. Name it from a hash of the source file and the settings, and skip the scan when a matching sidecar already exists, so re-running with the same settings is instant. The AE side reads only this file. It never parses the script's printed output.

**A failed response looks like:**
- Passing results back through stdout
- Rescanning a clip whose sidecar is already up to date
- Changing the sidecar's fields without bumping `version`

---

**Build one keyframed layer per tracked region**
Build one shape layer per track (box, marker) with keyframes set in bulk with `setValuesAtTimes`, not one layer per frame and not one `setValueAtTime` call per key. Show and hide each track with opacity hold keyframes at the frames where it appears and disappears. Labels are text layers whose source text comes from expressions or keyframes. Connection lines are shape paths whose points come from expressions that read the box layers, so they follow the boxes. Style settings (stroke, colour, marker type, label format) sit on one control layer, as `platform/after-effects` requires, so the look can change without re-running the scan. A re-run deletes only the layers the previous run made and builds new ones.

**A failed response looks like:**
- Thousands of layers, one per region per frame
- A build that takes minutes because every keyframe is set with its own call
- Changing the stroke width meaning another full scan

---

**The overlay-video route for other apps**
When the Designer wants the graphics in Premiere or Resolve, the script draws the same boxes, markers, lines and labels with OpenCV and encodes a transparent ProRes 4444 at the footage's size and frame rate with ffmpeg (`-c:v prores_ks -profile:v 4444 -pix_fmt yuva444p10le`). Check ffmpeg is installed (`brew install ffmpeg`) before drawing the first frame. Check the output with `ffprobe` that it has an alpha channel and the right frame count. This route draws from the same sidecar as the AE route, never from a second copy of the detection code.

**A failed response looks like:**
- An overlay video without alpha, which covers the footage in black
- An overlay one frame short of the clip, so the graphics drift by the end
- A second detection pass written just for the video route

---

**Test against a clip with a known answer**
Keep a script that renders a short synthetic clip (coloured squares moving on known paths over a noisy background) and a test that scans it and checks the boxes match the known positions within a few pixels, IDs stay stable through a crossing, and frame times line up. Run it after any change to detection or tracking. Then check the built layers in AE with a saved test frame, as in `platform/after-effects`.

**A failed response looks like:**
- Tuning detection only by eye on the Designer's footage
- A tracking change released without re-running the crossing test
