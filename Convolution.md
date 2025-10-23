## 1) Discrete 2D Convolution (general kernel)

**Formula (odd-sized kernel k<sub>H</sub> × k<sub>W</sub>):**

<math display="block">
  <mrow>
    <msub><mi>I</mi><mtext>out</mtext></msub>
    <mo>(</mo><mi>m</mi><mo>,</mo><mi>n</mi><mo>)</mo>
    <mo>=</mo>
    <mrow>
      <msubsup>
        <mo>&#8721;</mo>
        <mrow>
          <mi>i</mi><mo>=</mo>
          <mo>&#x230A;</mo>
          <mo>&#x2212;</mo>
          <mfrac><msub><mi>k</mi><mi>H</mi></msub><mn>2</mn></mfrac>
          <mo>&#x230B;</mo>
        </mrow>
        <mrow>
          <mo>&#x230A;</mo>
          <mfrac><msub><mi>k</mi><mi>H</mi></msub><mn>2</mn></mfrac>
          <mo>&#x230B;</mo>
        </mrow>
      </msubsup>
      <mrow>
        <msubsup>
          <mo>&#8721;</mo>
          <mrow>
            <mi>j</mi><mo>=</mo>
            <mo>&#x230A;</mo>
            <mo>&#x2212;</mo>
            <mfrac><msub><mi>k</mi><mi>W</mi></msub><mn>2</mn></mfrac>
            <mo>&#x230B;</mo>
          </mrow>
          <mrow>
            <mo>&#x230A;</mo>
            <mfrac><msub><mi>k</mi><mi>W</mi></msub><mn>2</mn></mfrac>
            <mo>&#x230B;</mo>
          </mrow>
        </msubsup>
        <mrow>
          <mrow>
            <msub><mi>H</mi><mrow><mi>i</mi><mo>,</mo><mi>j</mi></mrow></msub>
            <mo>&#x22C5;</mo>
            <msub><mi>I</mi><mtext>in</mtext></msub>
            <mo>(</mo>
              <mi>m</mi><mo>+</mo><mi>i</mi><mo>,</mo>
              <mi>n</mi><mo>+</mo><mi>j</mi>
            <mo>)</mo>
          </mrow>
        </mrow>
      </mrow>
    </mrow>
  </mrow>
</math>

- Sliding window with the kernel centered on the current pixel (odd kernel sizes 3×3, 5×5, …).
- **Terminology:** The implementation computes **cross-correlation** (no 180° flip). For strict convolution, flip the kernel beforehand.

**Where in code:**

- General (non-separable) path — correlation without flip  
  Function: `/_convolve_block_gray(...)` (called via `/_worker_convolve_tile(...)` → `default(...)`)
  ```python
  acc = np.zeros((tile_h, tile_w), dtype=np.float32)
  for pos_y, pos_x, w in kernel_positions:
      if w == 0.0:
          continue
      rs = slice(pos_y + i0*sy, pos_y + i1*sy, sy)
      cs = slice(pos_x + j0*sx, pos_x + j1*sx, sx)
      np.add(acc, padded[rs, cs] * w, out=acc)
  out[i0:i1, j0:j1] = acc
  ```

---

## 2) Output size with padding and stride

**General formula (H = input height, W = input width, p = padding, s<sub>y</sub>/s<sub>x</sub> = stride):**

<math display="block">
  <mrow>
    <msub><mi>H</mi><mtext>out</mtext></msub>
    <mo>=</mo>
    <mo>&#x230A;</mo>
      <mfrac>
        <mrow>
          <mi>H</mi><mo>+</mo><mn>2</mn><mi>p</mi><mo>&#x2212;</mo><msub><mi>k</mi><mi>H</mi></msub>
        </mrow>
        <msub><mi>s</mi><mi>y</mi></msub>
      </mfrac>
    <mo>&#x230B;</mo>
    <mo>+</mo><mn>1</mn>
    <mo>,</mo>
    <mspace width="1em"/>
    <msub><mi>W</mi><mtext>out</mtext></msub>
    <mo>=</mo>
    <mo>&#x230A;</mo>
      <mfrac>
        <mrow>
          <mi>W</mi><mo>+</mo><mn>2</mn><mi>p</mi><mo>&#x2212;</mo><msub><mi>k</mi><mi>W</mi></msub>
        </mrow>
        <msub><mi>s</mi><mi>x</mi></msub>
      </mfrac>
    <mo>&#x230B;</mo>
    <mo>+</mo><mn>1</mn>
  </mrow>
</math>

**With zero-padding chosen as p = floor(k/2) and odd kernels, this simplifies to:**

<math display="block">
  <mrow>
    <msub><mi>H</mi><mtext>out</mtext></msub>
    <mo>=</mo>
    <mo>&#x2308;</mo>
      <mfrac><mi>H</mi><msub><mi>s</mi><mi>y</mi></msub></mfrac>
    <mo>&#x2309;</mo>
    <mo>,</mo>
    <mspace width="1em"/>
    <msub><mi>W</mi><mtext>out</mtext></msub>
    <mo>=</mo>
    <mo>&#x2308;</mo>
      <mfrac><mi>W</mi><msub><mi>s</mi><mi>x</mi></msub></mfrac>
    <mo>&#x2309;</mo>
  </mrow>
</math>

**Where in code (after padding):**
```python
# grayscale:
H, W = proc.shape
out_h, out_w = (H + sy - 1) // sy, (W + sx - 1) // sx
out_shape = (out_h, out_w)

# color: analogous with the third channel
```

---

## 3) Boundary handling (zero-padding)

**Definition of padding widths:**

<math display="inline">
  <mrow>
    <msub><mi>p</mi><mi>y</mi></msub>
    <mo>=</mo>
    <mo>&#x230A;</mo>
    <mfrac><msub><mi>k</mi><mi>H</mi></msub><mn>2</mn></mfrac>
    <mo>&#x230B;</mo>
    <mo>,</mo>
    <mspace width="0.5em"/>
    <msub><mi>p</mi><mi>x</mi></msub>
    <mo>=</mo>
    <mo>&#x230A;</mo>
    <mfrac><msub><mi>k</mi><mi>W</mi></msub><mn>2</mn></mfrac>
    <mo>&#x230B;</mo>
  </mrow>
</math>

**Where in code:**
```python
# grayscale:
padded = np.pad(proc, ((kh, kh), (kw, kw)), mode="constant", constant_values=0.0)
# color:
padded = np.pad(proc, ((kh, kh), (kw, kw), (0, 0)), mode="constant", constant_values=0.0)
# where kh = kH//2 and kw = kW//2
```

---

## 4) Strided correlation (s &gt; 1)

No special closed-form equation is required; the stride is applied by stepping over input indices with s. See code slices for how the step is enforced in both axes.

**Where in code:**

`_convolve_block_gray(...)`
```python
rs = slice(pos_y + i0*sy, pos_y + i1*sy, sy)
cs = slice(pos_x + j0*sx, pos_x + j1*sx, sx)
```

`_convolve_block_gray_separable(...)`
```python
rs = slice(dy, dy + tile_h*sy, sy)
```

---

## 5) Separable filters (1D × 1D)

**Separability criterion:**

<math display="inline">
  <mrow>
    <msub><mi>H</mi><mrow><mi>i</mi><mo>,</mo><mi>j</mi></mrow></msub>
    <mo>=</mo>
    <msub><mi>k</mi><mi>y</mi></msub>
    <mo>[</mo><mi>i</mi><mo>]</mo>
    <mo>&#x22C5;</mo>
    <msub><mi>k</mi><mi>x</mi></msub>
    <mo>[</mo><mi>j</mi><mo>]</mo>
  </mrow>
</math>

**Two-stage computation:** first horizontal with k<sub>x</sub>, then vertical with k<sub>y</sub> (more efficient).

**Where in code:**

- Rank-1 (separability) test: `/_try_factor_separable(...)` (row-reference check; SVD fallback within a tolerance).
- Two-stage computation: `/_convolve_block_gray_separable(...)`
  ```python
  # Horizontal pass (kx):
  for dx in range(kW):
      cols = c0_vec + dx
      np.add(H, padded[rows[:, None], cols[None, :]] * kx[dx], out=H)

  # Vertical pass (ky) with stride:
  for dy in range(kH):
      rs = slice(dy, dy + tile_h*sy, sy)
      np.add(acc, H[rs, :] * ky[dy], out=acc)
  ```
- Path selection in `default(...)` via `is_sep`:
  ```python
  is_sep, ky, kx = _try_factor_separable(k, tol_rel=1e-6)
  if is_sep:
      _worker_convolve_tile_separable(...)
  else:
      _worker_convolve_tile(...)
  ```

---

## 6) Convolution vs. correlation (terminology)

- **Convolution:** kernel flipped by 180° before applying.  
- **Correlation:** kernel used as-is (no flip).  
- Implementation defaults to correlation; flip the kernel if you need strict convolution.

