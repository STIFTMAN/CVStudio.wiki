**Support:** `minimum`, `maximum`, `median`, `25%_quantile`, `75%_quantile`.

---

## 1) Image grid, stride, and output size

For input size (H×W) and stride (s<sub>y</sub>, s<sub>x</sub>), output indices (r, c) sample input at

<math display="inline">
  <mrow>
    <mi>y</mi><mo>=</mo><mi>r</mi><mo>&#x22C5;</mo><msub><mi>s</mi><mi>y</mi></msub>
    <mo>,</mo>
    <mspace width="0.5em"/>
    <mi>x</mi><mo>=</mo><mi>c</mi><mo>&#x22C5;</mo><msub><mi>s</mi><mi>x</mi></msub>
  </mrow>
</math>

Output size (with padding) is

<math display="inline">
  <mrow>
    <msub><mi>H</mi><mtext>out</mtext></msub>
    <mo>=</mo>
    <mo>&#x2308;</mo>
      <mfrac><mi>H</mi><msub><mi>s</mi><mi>y</mi></msub></mfrac>
    <mo>&#x2309;</mo>
    <mo>,</mo>
    <mspace width="0.5em"/>
    <msub><mi>W</mi><mtext>out</mtext></msub>
    <mo>=</mo>
    <mo>&#x2308;</mo>
      <mfrac><mi>W</mi><msub><mi>s</mi><mi>x</mi></msub></mfrac>
    <mo>&#x2309;</mo>
  </mrow>
</math>

**Where in code:** `ranking(...)`
```python
out_h = (H + sy - 1) // sy
out_w = (W + sx - 1) // sx
```

---

## 2) Kernel, padding, and **arbitrary-shaped masks via `None`**

Let the (odd) kernel have shape kH×kW. Define padding widths

<math display="inline">
  <mrow>
    <msub><mi>p</mi><mi>y</mi></msub><mo>=</mo>
    <mo>&#x230A;</mo><mfrac><msub><mi>k</mi><mi>H</mi></msub><mn>2</mn></mfrac><mo>&#x230B;</mo>
    <mo>,</mo>
    <mspace width="0.5em"/>
    <msub><mi>p</mi><mi>x</mi></msub><mo>=</mo>
    <mo>&#x230A;</mo><mfrac><msub><mi>k</mi><mi>W</mi></msub><mn>2</mn></mfrac><mo>&#x230B;</mo>
  </mrow>
</math>

**Ignoring `None` entries:** every kernel position set to `None` is **excluded** from the neighborhood. This changes the **support** from a full rectangle to an **arbitrary mask** (e.g., disks / rounded windows, rings, sparse patterns). Advantages:
- Improved **isotropy** with circular masks (less directional bias than squares).
- Ability to **omit specific offsets** to reduce artifacts.
- Tailored supports for specific tasks (e.g., annular neighborhoods).

Formally, the **valid offset set** is

<math display="block">
  <mrow>
    <mi>K</mi><mo>=</mo>
    <mo>{</mo>
      <mo>(</mo><mi>i</mi><mo>,</mo><mi>j</mi><mo>,</mo><mi>w</mi><mo>)</mo>
      <mo>&#x007C;</mo>
      <mtext> 0 ≤ i &lt; kH, 0 ≤ j &lt; kW, kernel[i,j] ≠ None, w = float(kernel[i,j]) </mtext>
    <mo>}</mo>
  </mrow>
</math>

and <math display="inline"><mi>N</mi><mo>=</mo><mo>|</mo><mi>K</mi><mo>|</mo></math> is the number of included samples. Note that **K can be non-rectangular**.

**Where in code:** `ranking(...)` builds `valid_offsets` by skipping `None`; padding via `np.pad(..., mode=pad_mode)`.

---

## 3) Rank selection at a single output pixel

For output (r, c) with input sample position  
<math display="inline">
  <mrow>
    <mi>y</mi><mo>=</mo><mi>r</mi><mo>&#x22C5;</mo><msub><mi>s</mi><mi>y</mi></msub><mo>,</mo>
    <mi>x</mi><mo>=</mo><mi>c</mi><mo>&#x22C5;</mo><msub><mi>s</mi><mi>x</mi></msub>
  </mrow>
</math>,
each offset <math display="inline"><mo>(</mo><mi>i</mi><mo>,</mo><mi>j</mi><mo>,</mo><mi>w</mi><mo>)</mo></math> yields a neighborhood sample

<math display="inline">
  <mrow>
    <msub><mi>z</mi><mrow><mi>i</mi><mo>,</mo><mi>j</mi></mrow></msub>
    <mo>=</mo>
    <msub><mi>I</mi><mtext>padded</mtext></msub>
    <mo>(</mo><mi>y</mi><mo>+</mo><mi>i</mi><mo>,</mo><mi>x</mi><mo>+</mo><mi>j</mi><mo>)</mo>.
  </mrow>
</math>

### 3.1 Minimum / Maximum (unweighted)

<math display="block">
  <mrow>
    <msub><mi>O</mi><mrow><mi>r</mi><mo>,</mo><mi>c</mi></mrow></msub>
    <mo>=</mo>
    <mtext>min or max over</mtext>
    <mspace width="0.5em"/>
    <mo>{</mo>
      <msub><mi>z</mi><mrow><mi>i</mi><mo>,</mo><mi>j</mi></mrow></msub>
      <mo>:</mo>
      <mo>(</mo><mi>i</mi><mo>,</mo><mi>j</mi><mo>,</mo><mi>w</mi><mo>)</mo>
      <mo>&#x2208;</mo><mi>K</mi>
    <mo>}</mo>
  </mrow>
</math>

**Where in code:** `_rank_tile_grayscale(...)` with `mode in {"minimum","maximum"}` reduces the **unweighted** neighborhood via `np.minimum` / `np.maximum`.

### 3.2 Median (weighted in this implementation)

We form **weighted** samples  
<math display="inline">
  <mrow>
    <msub><mi>v</mi><mrow><mi>i</mi><mo>,</mo><mi>j</mi></mrow></msub>
    <mo>=</mo><mi>w</mi><mo>&#x22C5;</mo><msub><mi>z</mi><mrow><mi>i</mi><mo>,</mo><mi>j</mi></mrow></msub>
  </mrow>
</math>
and order them <math display="inline"><msub><mi>v</mi><mn>1</mn></msub><mo>&#x2264;</mo>&#x22EF;<mo>&#x2264;</mo><msub><mi>v</mi><mi>N</mi></msub></math>.

- If N is odd:
  <math display="inline">
    <mrow>
      <mtext>median</mtext><mo>=</mo>
      <msub><mi>v</mi>
        <mrow>
          <mo>(</mo><mi>N</mi><mo>+</mo><mn>1</mn><mo>)/</mo><mn>2</mn><mo>)</mo>
        </mrow>
      </msub>
    </mrow>
  </math>

- If N is even:
  <math display="inline">
    <mrow>
      <mtext>median</mtext><mo>=</mo>
      <mfrac>
        <mrow>
          <msub><mi>v</mi><mrow><mi>N</mi><mo>/</mo><mn>2</mn></mrow></msub>
          <mo>+</mo>
          <msub><mi>v</mi>
            <mrow>
              <mi>N</mi><mo>/</mo><mn>2</mn><mo>+</mo><mn>1</mn>
            </mrow>
          </msub>
        </mrow>
        <mn>2</mn>
      </mfrac>
    </mrow>
  </math>

**Where in code:** `_rank_tile_grayscale(...)` builds a stack of **weighted** samples and uses `np.partition` to select the middle value(s).

### 3.3 Quantiles (25% and 75%, weighted)

For <math display="inline"><mi>q</mi><mo>&#x2208;</mo><mo>{</mo><mn>0.25</mn><mo>,</mo><mn>0.75</mn><mo>}</mo></math>, select index

<math display="inline">
  <mrow>
    <mi>k</mi><mo>=</mo>
    <mo>&#x230A;</mo>
    <mi>q</mi><mo>&#x22C5;</mo><mo>(</mo><mi>N</mi><mo>&#x2212;</mo><mn>1</mn><mo>)</mo>
    <mo>&#x230B;</mo>
  </mrow>
</math>

and take <math display="inline"><msub><mi>v</mi><mi>k</mi></msub></math>.

**Where in code:** `_rank_tile_grayscale(...)` with `"25%_quantile"` / `"75%_quantile"` computes `qidx = floor(q*(N-1))` and selects that order statistic from the **weighted** stack.

---

## 4) Multi‑channel optimization

If the first three channels are equal (or nearly equal for floats), compute once for channel 0 and reuse for channels 1 and 2; channels ≥3 are processed individually.

**Where in code:** `_process_rank_output_tile(...)` uses `mono_channels_equal` to copy results.

---

## 5) Parallel tiling & shared memory

Tiles of size `tile × tile` are processed in parallel workers using shared-memory buffers for input and output.

**Where in code:** tiling + executor in `ranking(...)`; per‑tile work in `_process_rank_output_tile(...)` and `_rank_tile_grayscale(...)`.

