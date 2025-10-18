# Online Real-Time Splat Viewer with Record Functions
Browser-based viewer for 3D-Gaussian (.splat) and point-cloud (.ply) scenes.
Forked and refined from [Kevin Kwok’s original](https://github.com/antimatter15/splat/tree/main). 

## Get Started
1. Double-click `index.html`
2. Drag & drop your `.ply` or `.splat` file into the window.  
3. Navigate with the shortcuts below; press `C` to bookmark a camera; click **Download** button to export all bookmarks as `cameras.jsonl`.

## Controls
| Key                 | Action                                                      |
| ------------------- | ----------------------------------------------------------- |
| **W A S D**         | Move forward / left / back / right                          |
| **Shift + W / S**   | Fly up / down                                               |
| **↑ ↓**             | Tilt up/down                                                |
| **← →**             | Anti-clockwise/clockwise rotation                           |
| **Q / E**           | Roll counter-clockwise / clockwise                          |
| **C**               | Save current camera pose                                    |
| **U**               | Snap camera up-vector to the nearest world axis (X, Y or Z) |
| **Download button** | Export all saved poses to `cameras.jsonl`                   |

> You can see the real-time camera position and the viewmatrix of the camera on the upper right. 