
- **FAST (Features from Accelerated Segment Test):** A corner detector that classifies a pixel as a corner by comparing intensities on a Bresenham circle around it and applying a rapid segment test for sufficient contrast.

- **Harris (Harris Corner Detector):** A corner detector that scores each pixel using local intensity autocorrelation (structure tensor) to find points with significant gradient changes in orthogonal directions.

- **Hough Circle (Hough Transform for Circles):** A voting‑based method that maps edge pixels into a 3D parameter space (center x, center y, radius) and detects circles as peaks in that space.

- **Hough Lines (Hough Transform for Lines):** A voting‑based method that maps edge pixels into a line parameter space (e.g., ρ–θ) and detects lines where votes accumulate into strong peaks.

- **Hough Rectangle:** An extension of Hough‑style geometric voting that aggregates evidence for four line segments meeting orthogonally, identifying rectangles via consistent peaks across side and angle constraints.

- **ORB (Oriented FAST and Rotated BRIEF):** A fast, rotation‑invariant keypoint and binary descriptor combining FAST keypoints with orientation estimation and a steered BRIEF descriptor for efficient matching.

- **SIFT (Scale‑Invariant Feature Transform):** A robust detector‑descriptor that finds scale‑space extrema and describes local patches with gradient‑orientation histograms, yielding scale and rotation invariance.

- **SURF (Speeded‑Up Robust Features):** A fast, robust detector‑descriptor that uses Hessian‑based keypoints with integral images and Haar‑wavelet responses to approximate SIFT with fewer computations.
