## 1) Absolute value (`absolute.py`)

**Definition (per pixel):**

- Floating point:
  <math display="inline"><mrow><mi>y</mi><mo>=</mo><mo>|</mo><mi>x</mi><mo>|</mo></mrow></math>

- Signed integers (saturating to dtype max):
  <math display="inline">
    <mrow>
      <mi>y</mi><mo>=</mo>
      <mi>min</mi><mo>(</mo><mo>|</mo><mi>x</mi><mo>|</mo><mo>,</mo><msub><mi>T</mi><mtext>max</mtext></msub><mo>)</mo>
    </mrow>
  </math>

- Unsigned integers: identity  
  <math display="inline"><mrow><mi>y</mi><mo>=</mo><mi>x</mi></mrow></math>

**Where in code:** `absolute(img)` (dtype branches, saturation).

---

## 2) Clip to 8-bit (`clip.py`)

**Per-component definition:**

<math display="inline">
  <mrow>
    <mi>y</mi><mo>=</mo>
    <mi>round</mi>
    <mo>(</mo>
      <mi>clip</mi><mo>(</mo><mi>x</mi><mo>;</mo><mn>0</mn><mo>,</mo><mn>255</mn><mo>)</mo>
    <mo>)</mo>
  </mrow>
</math>

Notes: Float NaN→0, −Inf→0, +Inf→255 before clamping; integer/bool clamped to [0,255]; 3‑channel pseudo‑gray preserved.

**Where in code:** `clip(img)`.

---

## 3) Linear contrast stretch (`linear_contrast_stretch.py`)

<math display="block">
  <mrow>
    <msub><mi>f</mi><mtext>out</mtext></msub>
    <mo>(</mo><mi>x</mi><mo>,</mo><mi>y</mi><mo>)</mo>
    <mo>=</mo>
    <mo>(</mo>
      <msub><mi>G</mi><mtext>max</mtext></msub>
      <mo>&#x2212;</mo>
      <msub><mi>G</mi><mtext>min</mtext></msub>
    </mo><mo>)</mo>
    <mo>&#x22C5;</mo>
    <mfrac>
      <mrow>
        <mi>f</mi><mo>(</mo><mi>x</mi><mo>,</mo><mi>y</mi><mo>)</mo>
        <mo>&#x2212;</mo>
        <msub><mi>f</mi><mtext>min</mtext></msub>
      </mrow>
      <mrow>
        <msub><mi>f</mi><mtext>max</mtext></msub>
        <mo>&#x2212;</mo>
        <msub><mi>f</mi><mtext>min</mtext></msub>
      </mrow>
    </mfrac>
    <mo>+</mo>
    <msub><mi>G</mi><mtext>min</mtext></msub>
  </mrow>
</math>

**Where in code:** `linear_contrast_stretch(img_f32)` (affine map to 0..255, rounding/clamping).

---

## 4) Gamma correction (`gamma.py`)

<math display="block">
  <mrow>
    <msub><mi>f</mi><mtext>out</mtext></msub>
    <mo>(</mo><mi>x</mi><mo>,</mo><mi>y</mi><mo>)</mo>
    <mo>=</mo>
    <mo>(</mo>
      <msub><mi>G</mi><mtext>max</mtext></msub>
      <mo>&#x2212;</mo>
      <msub><mi>G</mi><mtext>min</mtext></msub>
    </mo><mo>)</mo>
    <mo>&#x22C5;</mo>
    <msup>
      <mrow>
        <mfrac>
          <mrow>
            <mi>f</mi><mo>(</mo><mi>x</mi><mo>,</mo><mi>y</mi><mo>)</mo>
            <mo>&#x2212;</mo>
            <msub><mi>f</mi><mtext>min</mtext></msub>
          </mrow>
          <mrow>
            <msub><mi>f</mi><mtext>max</mtext></msub>
            <mo>&#x2212;</mo>
            <msub><mi>f</mi><mtext>min</mtext></msub>
          </mrow>
        </mfrac>
      </mrow>
      <mi>&#x03B3;</mi>
    </msup>
    <mo>+</mo>
    <msub><mi>G</mi><mtext>min</mtext></msub>
  </mrow>
</math>

Interpretation: normalize to [0,1], apply exponent <math display="inline"><mi>&#x03B3;</mi></math>, rescale to [G_min,G_max].

**Where in code:** `gamma(img, gamma)` (min/max, `np.power`, rescale by dtype).

---

## 5) Negative (`negative.py`)

<math display="inline">
  <mrow>
    <mi>y</mi><mo>=</mo>
    <mo>(</mo>
      <msub><mi>f</mi><mtext>min</mtext></msub>
      <mo>+</mo>
      <msub><mi>f</mi><mtext>max</mtext></msub>
    <mo>)</mo>
    <mo>&#x2212;</mo>
    <mi>x</mi>
  </mrow>
</math>

**Where in code:** `negative(image)` (finite min/max, channel‑wise for 3D).

---

## 6) Histogram equalization ( CLAHE )

**Where in code:** `clahe(image, clip_limit, tile_grid_size)` (Lab‑L channel for RGB, OpenCV CLAHE).
