# 👋 Alexander Haritonov

**Algorithm & Software Engineer | Computer Vision, 3D, Geometry | Evaluation & Benchmarking** 

---

## 🧪 Projects

 ### ⭐ Mask2PolyMin (released on PyPI)
   [Mask2PolyMin](https://github.com/AlexanderHaritonov/Mask2PolyMin) is inner step of an energy minimization that stitches neighboring polygons into topological maps and B-reps. It turns noisy segmentation masks' contours into clean polygons with a minimal number of segments and sub-pixel corners and returns the 'Energy'.  
   Benchmarked against OpenCV's `approxPolyDP`: comparable IoU and Hausdorff distance, without corner-cutting bias.  
   `pip install mask2polymin`  
   If you find it useful, a star helps others discover it!

![GitHub stars](https://img.shields.io/github/stars/AlexanderHaritonov/Mask2PolyMin?style=social)

### OpenCV: faster `convexHull` via a measured sort dispatcher
`cv::convexHull` spent most of its time in `std::sort` (O(n log n)), even though the hull algorithm itself is linear. A mentee from Kamatech replaced it with a bucket sort; I extended that into a dispatcher that picks the fastest method for each input:

- **Counting sort** when the coordinate range is small relative to the point count
- **Radix sort** (stable, 8-bit digits) when there are enough points per pass
- **`std::sort`** otherwise

| Input | Speedup vs. `std::sort` |
|---|---|
| Noisy closed contours, 16–50,000 points | up to 6.4x |
| Dense random points, up to 50,000 | up to 66x |
| Tiny contours (16–32 points) | ~1x (no regression beyond noise) |

   [Issue #28846](https://github.com/opencv/opencv/issues/28846)  
   [PR #28868](https://github.com/opencv/opencv/pull/28868) Mentee's bucket sort; fixes and improvements by me.
   [PR #30196](https://github.com/opencv/opencv/pull/30196) My follow-up: dispatcher, radix sort, float support     
   [PR #31395](https://github.com/opencv/opencv/pull/31395) Port to Opencv 5.x - Merged

### Depth evaluation: stereo vs. mono vs. LiDAR (KITTI)

How far can you trust camera-based depth? I compared stereo (OpenCV SGBM) and monocular depth (Depth Anything V2) against LiDAR ground truth on KITTI drives.
Built during the [3D Ascension](https://www.thinkautonomous.ai/) program by Think Autonomous.
- **[bev_from_depth](https://github.com/AlexanderHaritonov/bev_from_depth):** bird's-eye occupancy maps from each source, scored by IoU per distance band. Stereo reaches 0.59 IoU at 0–20 m but drops to 0.23 at 40–70 m; mono stays below 0.25.
- **[mono_vs_stereo_vs_lidar](https://github.com/AlexanderHaritonov/mono_vs_stereo_vs_lidar):** per-frame RMSE and nearest distance per detected person or car, compared with LiDAR.

---

## 🚀 Highlights

- 📊 Expertise in **computer vision, 3D/depth, computational geometry, combinatorics, graph and route planning**  
- 💡 Worked on Excel Copilot at Microsoft (2024–25)
- 🏆 Winner of **RWTH Aachen Programming Competition for Students** (sponsored by Sun Microsystems)  

---



## 🛠️ Tech Stack

- **Languages:** Python, C, C++, C#, TypeScript  
- **Domains:** Computer Vision, 3D/Stereo Depth, Computational Geometry, Graph Algorithms, Maps
- **Frameworks & Tools:** OpenCV, NumPy, PyTorch, Depth Anything, YOLO, pytest, Docker, Linux, Git

---

## 📫 Connect with Me

- 💼 [LinkedIn](https://www.linkedin.com/in/alexanderharitonov/)
