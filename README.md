# Implemented **ArUco-based planar tracking and perspective transformation** using OpenCV.

- Detected ArUco markers across multiple predefined dictionaries (4×4 to 7×7).
- Estimated marker-to-image homography from the four marker corners.
- Extrapolated a larger planar region around the marker using a scaling factor of 4.
- Computed a second homography to map the poster onto the detected planar region.
- Applied perspective warping and mask-based image compositing to overlay the poster onto each image.
- Batch-processed images while preserving the poster's original orientation.


<img width="2484" height="3509" alt="Untitled document" src="https://github.com/user-attachments/assets/ee9c8858-8063-4ef8-a323-f94e101e63f4" />
