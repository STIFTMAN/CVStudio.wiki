## Conventions

- For kernels that are *all ones*, I don't print the whole matrix — I just say `all-ones (h×w)` and give the size.
- For **edge_detection** and **smoothing** filters, `factor` is the multiplicative prefactor for the matrix (taken from `settings.factor`).
- For **rank-order** filters (median, minimum, maximum, quantiles), cells where `disabled: true` in the JSON are shown as **None** (i.e., excluded from the structuring element). Other cells use their `value`.
- Matrices are shown without the prefactor unless noted. Read any line like “apply factor × matrix” as: output = factor · (matrix ⊛ image).

---

## Smoothing

### Mean (3×3)
- **Type:** smoothing
- **Size:** 3×3
- **Factor:** 1/9 = 0.111111...
- **Kernel:** all-ones (3×3); apply **factor** × matrix

### Mean (5×5)
- **Type:** smoothing
- **Size:** 5×5
- **Factor:** 0.04
- **Kernel:** all-ones (5×5); apply **factor** × matrix

### Gauss_s085 (3×3)
- **Type:** smoothing
- **Size:** 3×3
- **Factor:** 1/16 = 0.0625
- **Kernel (before factor):**
  ```
  [ [1, 2, 1],
    [2, 4, 2],
    [1, 2, 1] ]
  ```
  Apply **factor** × matrix.

### Gauss_s085 (5×5)
- **Type:** smoothing
- **Size:** 5×5
- **Factor:** 1/256 = 0.00390625
- **Kernel (before factor):**
  ```
  [ [ 1,  4,  6,  4, 1],
    [ 4, 16, 24, 16, 4],
    [ 6, 24, 36, 24, 6],
    [ 4, 16, 24, 16, 4],
    [ 1,  4,  6,  4, 1] ]
  ```
  Apply **factor** × matrix.

### Laplace_sharpen_low (3×3)
- **Type:** smoothing (unsharp mask style)
- **Size:** 3×3
- **Factor:** 1.0
- **Kernel:**
  ```
  [ [ 0, -1,  0],
    [-1,  5, -1],
    [ 0, -1,  0] ]
  ```

### Laplace_sharpen_high (3×3)
- **Type:** smoothing (unsharp mask style)
- **Size:** 3×3
- **Factor:** 1.0
- **Kernel:**
  ```
  [ [-1,  1, -1],
    [-1,  9, -1],
    [-1, -1, -1] ]
  ```

---

## Edge Detection

> For **edge_detection**, `factor` is also a prefactor (here it's `0.0` in your JSON, meaning no extra scaling beyond the kernel itself).

### Laplace_4 (3×3)
- **Size:** 3×3
- **Factor:** 0.0
- **Kernel:**
  ```
  [ [ 0, -1,  0],
    [-1,  4, -1],
    [ 0, -1,  0] ]
  ```

### Laplace_8 (3×3)
- **Size:** 3×3
- **Factor:** 0.0
- **Kernel:**
  ```
  [ [-1, -1, -1],
    [-1,  8, -1],
    [-1, -1, -1] ]
  ```

### Laplace (5×5)
- **Size:** 5×5
- **Factor:** 0.0
- **Kernel:**
  ```
  [ [ 0,  0, -1,  0,  0],
    [ 0, -1, -2, -1,  0],
    [-1, -2, 16, -2, -1],
    [ 0, -1, -2, -1,  0],
    [ 0,  0, -1,  0,  0] ]
  ```

### Sobel_x (3×3)
- **Size:** 3×3
- **Factor:** 0.0
- **Kernel:**
  ```
  [ [-1, -2, -1],
    [ 0,  0,  0],
    [ 1,  2,  1] ]
  ```

### Sobel_y (3×3)
- **Size:** 3×3
- **Factor:** 0.0
- **Kernel:**
  ```
  [ [-1,  0,  1],
    [-2,  0,  2],
    [-1,  0,  1] ]
  ```

### Prewitt (8 orientations, 3×3 each)
- **Factor:** 0.0
- **deg 0°:**
  ```
  [ [-1, 0, 1],
    [-1, 0, 1],
    [-1, 0, 1] ]
  ```
- **deg 45°:**
  ```
  [ [ 0, -1, -1],
    [ 1,  0, -1],
    [ 1,  1,  0] ]
  ```
- **deg 90°:**
  ```
  [ [-1, -1, -1],
    [  0,  0,  0],
    [  1,  1,  1] ]
  ```
- **deg 135°:**
  ```
  [ [-1, -1,  0],
    [ -1, 0, 1],
    [  0, 1, 1] ]
  ```
- **deg 180°:** same as 0°
- **deg 225°:** same as 45° (rotated)
- **deg 270°:** same as 90°
- **deg 315°:** same as 135°

### Kirsch (8 orientations, 3×3 each)
- **Factor:** 0.0
- **deg 0°:**
  ```
  [ [ 3,  3, -5],
    [ 3,  0, -5],
    [ 3,  3, -5] ]
  ```
- **deg 45°:**
  ```
  [ [ 3, -5, -5],
    [ 3,  0, -5],
    [ 3,  3,  3] ]
  ```
- **deg 90°:**
  ```
  [ [-5, -5, -5],
    [  3,  0,  3],
    [  3,  3,  3] ]
  ```
- **deg 135°:**
  ```
  [ [-5, -5,  3],
    [ -5, 0,  3],
    [  3,  3,  3] ]
  ```
- **deg 180°:**
  ```
  [ [-5,  3,  3],
    [ -5, 0,  3],
    [ -5, 3,  3] ]
  ```
- **deg 225°:**
  ```
  [ [ 3,  3,  3],
    [ -5, 0,  3],
    [ -5, -5,  3] ]
  ```
- **deg 270°:**
  ```
  [ [ 3,  3,  3],
    [  3, 0,  3],
    [ -5, -5, -5] ]
  ```
- **deg 315°:**
  ```
  [ [ 3,  3,  3],
    [  3, 0, -5],
    [  3, -5, -5] ]
  ```

### Scharr_x (3×3)
- **Factor:** 0.0
- **Kernel:**
  ```
  [ [ -3, -10,  -3],
    [  0,   0,   0],
    [  3,  10,   3] ]
  ```

### Scharr_y (3×3)
- **Factor:** 0.0
- **Kernel:**
  ```
  [ [ -3,  0,  3],
    [-10,  0, 10],
    [ -3,  0,  3] ]
  ```

---

## Rank-Order Filters (structuring elements)

> For these, **disabled: true ⇒ None** in the matrix. Values are otherwise `1.0`.  
> Square variants use the full window (no `None`), round variants use a circular mask within a 7×7 grid.

### Median (3×3), Min (3×3), Max (3×3)
- **Type:** median / minimum / maximum
- **Size:** 3×3
- **Structuring element:** all-ones (3×3)

### Median (5×5), Min (5×5), Max (5×5)
- **Size:** 5×5
- **Structuring element:** all-ones (5×5)

### Median (7×7), Max (7×7)
- **Size:** 7×7
- **Structuring element:** all-ones (7×7)

### Median_round (7×7), Min_round (7×7), Max_round (7×7), Quantil_25_round (7×7), Quantil_75_round (7×7)
- **Structuring element mask (7×7)** — `1` means enabled (part of the circular window), `None` means excluded:
  ```
  [ [None, None, 1,    1,    1,    None, None],
    [None, 1,    1,    1,    1,    1,    None],
    [1,    1,    1,    1,    1,    1,    1   ],
    [1,    1,    1,    1,    1,    1,    1   ],
    [1,    1,    1,    1,    1,    1,    1   ],
    [None, 1,    1,    1,    1,    1,    None],
    [None, None, 1,    1,    1,    None, None] ]
  ```

### Quantil_25 (3×3, 5×5, 7×7) and Quantil_75 (3×3, 5×5, 7×7)
- **Type:** 25%_quantile / 75%_quantile
- **Size:** 3×3, 5×5, 7×7
- **Structuring element:** all-ones (window size as stated)

