## 1) Notation & Setup

- Images: a **base** image is transformed by a known warp to produce a **warped** image.
- Transforms evaluated from configuration:
  - **Rotations:** <math><mrow><mi>&#x03B8;</mi><mo>&#x2208;</mo><mtext>config.angles_deg</mtext></mrow></math>
  - **Scales:** <math><mrow><mi>s</mi><mo>&#x2208;</mo><mtext>config.scales_f</mtext></mrow></math>
  - **Translations:** <math><mrow><mo>(</mo><msub><mi>t</mi><mi>x</mi></msub><mo>,</mo><msub><mi>t</mi><mi>y</mi></msub><mo>)</mo><mo>&#x2208;</mo><mtext>config.translations</mtext></mrow></math>
- Per transform we compute metrics for selected features and compare **before** vs **after** test runs.
- Scalar **delta** of any metric <math><mi>v</mi></math>:
  <br/><math><mrow><mi>&#x0394;</mi><mi>v</mi><mo>=</mo><msub><mi>v</mi><mtext>after</mtext></msub><mo>-</mo><msub><mi>v</mi><mtext>before</mtext></msub></mrow></math>
- **Relative drop** (percentage decrease) for counts:
  <br/><math><mrow><mtext>drop</mtext><mo>=</mo><mfrac><mrow><msub><mi>v</mi><mtext>before</mtext></msub><mo>-</mo><msub><mi>v</mi><mtext>after</mtext></msub></mrow><mo>|</mo><msub><mi>v</mi><mtext>before</mtext></msub><mo>|</mo></mfrac></mrow></math>

**Interpretation of deltas:** Sign and magnitude indicate improvement or degradation. Thresholds <math><mi>&#x03C4;</mi></math> (from config)
are used to convert deltas into flags (see §5).

---

## 2) Detectors (Harris, FAST) – Keypoints & Repeatability

### 2.1 Repeatability (re-detection under known warp)
Warp base keypoints to the warped image using the known transform and test if they are re-detected within a tolerance.

- **Affine mapping of points:** for points <math><mi>P</mi></math> and affine matrix <math><msub><mi>M</mi><mrow><mn>2</mn><mo>&times;</mo><mn>3</mn></mrow></msub></math>,
  <br/><math><mrow><mtext>[</mtext><msup><mi>x</mi><mo>'</mo></msup><mo>,</mo><msup><mi>y</mi><mo>'</mo></msup><mtext>]</mtext><mo>=</mo><mtext>[</mtext><mi>x</mi><mo>,</mo><mi>y</mi><mo>,</mo><mn>1</mn><mtext>]</mtext><mo>&#x22C5;</mo><msup><mi>M</mi><mi>T</mi></msup></mrow></math>
- **Hit rule:** <math><mrow>&#x2200;<mi>p</mi><mo>&#x2208;</mo><mi>P</mi><mo>:</mo><msub><mi>d</mi><mtext>min</mtext></msub><mo>(</mo><mi>p</mi><mo>,</mo><mi>D</mi><mo>)</mo><mo>&#x2264;</mo><mi>&#x03C4;</mi></mrow></math>
- **Repeatability:** <math><mrow><mtext>Repeatability</mtext><mo>=</mo><mfrac><mtext>#hits</mtext><mtext>#P</mtext></mfrac></mrow></math>

**Comparison interpretation:** Lower <math><mrow><mi>&#x0394;</mi><mtext>repeatability</mtext></mrow></math> (more negative) → detector less stable.

### 2.2 Keypoint count
- **Counts:** <math><msub><mi>K</mi><mtext>before</mtext></msub></math>, <math><msub><mi>K</mi><mtext>after</mtext></msub></math>
- **Relative drop:** <math><mrow><mtext>drop</mtext><mo>=</mo><mfrac><mrow><msub><mi>K</mi><mtext>before</mtext></msub><mo>-</mo><msub><mi>K</mi><mtext>after</mtext></msub></mrow><mo>|</mo><msub><mi>K</mi><mtext>before</mtext></msub><mo>|</mo></mfrac></mrow></math>

**Comparison interpretation:** Larger drop → fewer corners re-detected (possible blur, illumination change).

---

## 3) Descriptors (SIFT, SURF, ORB) – Matching & Geometry

### 3.1 BF matching norms
- **SIFT/SURF:** <math><mrow><mi>d</mi><mo>(</mo><mi>a</mi><mo>,</mo><mi>b</mi><mo>)</mo><mo>=</mo><mo>&#x2225;</mo><mi>a</mi><mo>-</mo><mi>b</mi><mo>&#x2225;</mo><mn>2</mn></mrow></math>
- **ORB (binary):** <math><mrow><mi>d</mi><mo>(</mo><mi>a</mi><mo>,</mo><mi>b</mi><mo>)</mo><mo>=</mo><mtext>Hamming</mtext><mo>(</mo><mi>a</mi><mo>,</mo><mi>b</mi><mo>)</mo></mrow></math>

### 3.2 Lowe’s ratio test
- **Acceptance:** <math><mrow><msub><mi>d</mi><mn>1</mn></msub><mo>&lt;</mo><mi>&#x03C1;</mi><mo>&#x22C5;</mo><msub><mi>d</mi><mn>2</mn></msub></mrow></math>
  (nearest/second-nearest distances, typical <math><mi>&#x03C1;</mi></math> = 0.75).

**Comparison interpretation:** Smaller <math><mi>&#x03C1;</mi></math> → fewer but cleaner matches.

### 3.3 RANSAC homography and inliers
- **Inlier criterion:** <math><mrow><mi>&#x03B5;</mi><mo>(</mo><mi>x</mi><mo>,</mo><mi>x</mi><mo>'</mo><mo>,</mo><mi>H</mi><mo>)</mo><mo>&lt;</mo><mi>&#x03C4;</mi></mrow></math>
- **Inlier ratio:** <math><mrow><mfrac><mtext>#inliers</mtext><mtext>#good matches</mtext></mfrac></mrow></math>

**Comparison interpretation:** Lower <math><mrow><mi>&#x0394;</mi><mtext>inlier_ratio</mtext></mrow></math> → geometric inconsistency or descriptor instability.

### 3.4 KD repeatability
- Same definition as in §2.1, computed for descriptor-based detections.
- **Comparison interpretation:** Negative <math><mrow><mi>&#x0394;</mi><mtext>repeatability</mtext></mrow></math> beyond threshold → degradation.

*(If available, precision/recall follow the usual definitions and can be analyzed via deltas.)*

---

## 4) Geometric primitives (Hough lines/circles/rectangles)

### 4.1 Line features
- **Angle & center for a segment:**
  <br/><math><mrow><mi>&#x03B8;</mi><mo>=</mo><mo>mod</mo><mo>(</mo><mn>180</mn><mo>/</mo><mi>&#x03C0;</mi><mo>&#x22C5;</mo><mo>atan2</mo><mo>(</mo><msub><mi>y</mi><mn>2</mn></msub><mo>-</mo><msub><mi>y</mi><mn>1</mn></msub><mo>,</mo><msub><mi>x</mi><mn>2</mn></msub><mo>-</mo><msub><mi>x</mi><mn>1</mn></msub><mo>)</mo><mo>,</mo><mn>180</mn><mo>)</mo></mrow></math>
  <br/><math><mrow><msub><mi>c</mi><mi>x</mi></msub><mo>=</mo><mfrac><mrow><msub><mi>x</mi><mn>1</mn></msub><mo>+</mo><msub><mi>x</mi><mn>2</mn></msub></mrow><mn>2</mn></mfrac><mo>,</mo><msub><mi>c</mi><mi>y</mi></msub><mo>=</mo><mfrac><mrow><msub><mi>y</mi><mn>1</mn></msub><mo>+</mo><msub><mi>y</mi><mn>2</mn></msub></mrow><mn>2</mn></mfrac></mrow></math>
- **Similarity (hit ratio):** match if angle within <math><msub><mi>&#x03C4;</mi><mtext>ang</mtext></msub></math> **and** squared center distance within <math><msup><msub><mi>&#x03C4;</mi><mtext>shift</mtext></msub><mn>2</mn></msup></math>.
- **Comparison interpretation:** Higher similarity → line structure preserved.

### 4.2 Circles
- **Match rule:** centers within <math><msup><msub><mi>&#x03C4;</mi><mtext>center</mtext></msub><mn>2</mn></msup></math> and radius difference within <math><msub><mi>&#x03C4;</mi><mtext>radius</mtext></msub></math>.
- **Similarity:** hit ratio; **interpretation:** higher → circular patterns stable.

### 4.3 Rectangles
- **Center tolerance:** <math><mrow>(<mi>&#x0394;</mi><mi>x</mi>)<msup><mo></mo><mn>2</mn></msup>+(<mi>&#x0394;</mi><mi>y</mi>)<msup><mo></mo><mn>2</mn></msup><mo>&#x2264;</mo><msup><msub><mi>&#x03C4;</mi><mtext>center</mtext></msub><mn>2</mn></msup></mrow></math>
- **Angle wrap tolerance:** <math><mrow><mi>&#x0394;&#x03B8;</mi><mo>=</mo><mo>|</mo><mo>(</mo><msup><mi>&#x03B8;</mi><mo>'</mo></msup><mo>-</mo><mi>&#x03B8;</mi><mo>+</mo><mn>90</mn><mo>)</mo><mo> mod </mo><mn>180</mn><mo>-</mo><mn>90</mn><mo>|</mo><mo>&#x2264;</mo><msub><mi>&#x03C4;</mi><mtext>angle</mtext></msub></mrow></math>
- **Relative sides:** <math><mrow><mfrac><mo>|</mo><msup><mi>w</mi><mo>'</mo></msup><mo>-</mo><mi>w</mi><mo>|</mo></mfrac><mo>/</mo><mo>max</mo><mo>(</mo><mi>w</mi><mo>,</mo><mi>&#x03B5;</mi><mo>)</mo><mo>&#x2264;</mo><msub><mi>&#x03C4;</mi><mtext>rel</mtext></msub><mo>,</mo><mspace width="0.5em"/><mfrac><mo>|</mo><msup><mi>h</mi><mo>'</mo></msup><mo>-</mo><mi>h</mi><mo>|</mo></mfrac><mo>/</mo><mo>max</mo><mo>(</mo><mi>h</mi><mo>,</mo><mi>&#x03B5;</mi><mo>)</mo><mo>&#x2264;</mo><msub><mi>&#x03C4;</mi><mtext>rel</mtext></msub></mrow></math>
- **Similarity:** hit ratio; **interpretation:** higher → rectangular structure consistent.

---

## 5) Thresholds → Flags (How metrics drive decisions)

Thresholds are read from configuration and compared to **deltas** or **relative drops**:

- **Detector keypoints drop:** <math><mrow><mtext>drop</mtext><mo>&gt;</mo><mtext>τ_kp_rel_drop</mtext></mrow></math>
- **Detector repeatability drop:** <math><mrow><mi>&#x0394;</mi><mtext>repeatability</mtext><mo>&lt;</mo><mo>-</mo><mtext>τ_repeatability_abs_drop</mtext></mrow></math>
- **KD keypoints drop:** <math><mrow><mtext>drop</mtext><mo>&gt;</mo><mtext>τ_kd_kp_rel_drop</mtext></mrow></math>
- **KD repeatability drop:** <math><mrow><mi>&#x0394;</mi><mtext>repeatability</mtext><mo>&lt;</mo><mo>-</mo><mtext>τ_kd_repeatability_abs_drop</mtext></mrow></math>
- **Matching precision/recall/inlier ratio drop:** <math><mrow><mi>&#x0394;</mi><mtext>m</mtext><mo>&lt;</mo><mo>-</mo><mtext>τ_m_abs_drop</mtext></mrow></math>
- **Primitive count drop:** <math><mrow><mtext>drop</mtext><mo>&gt;</mo><mtext>τ_primitive_count_rel_drop</mtext></mrow></math>
- **Primitive similarity drop:** <math><mrow><mi>&#x0394;</mi><mtext>similarity</mtext><mo>&lt;</mo><mo>-</mo><mtext>τ_primitive_similarity_abs_drop</mtext></mrow></math>

**Outcome:** Each triggered rule appends a machine-readable *flag* and a human-readable *note*. Grouped flags produce
assessment summaries (e.g., “repeatability decreased” or “geometric similarity dropped”).

---

## 6) Quick Interpretation Cheatsheet

- **Repeatability** ↑ → detector/descriptor stable; ↓ → unstable under transforms.
- **#Keypoints** drop ↑ → fewer features detected (blur, illumination, texture loss).
- **Inlier ratio** ↑ → matches geometrically consistent; ↓ → mismatches or non-planarity.
- **Primitive similarity** ↑ → shapes preserved; ↓ → structural changes, detection failures.
- **Tightening Lowe ratio** (<math><mi>&#x03C1;</mi></math> ↓) → fewer, cleaner matches (often improves inlier ratio).

---
