> **TL;DR:** This module performs **true 2D convolution** (because you provide a **pre-flipped** kernel) with optional **stride**, **zero padding**, **tiling**, **multi-processing**, and automatic **separable-kernel optimization**. It supports both grayscale and color images (channel-wise).

---

## Table of Contents

- [Features](#features)
- [Mathematics (concise)](#mathematics-concise)
- [API](#api)
- [Examples](#examples)
- [Implementation Details](#implementation-details)
- [Complexity & Performance](#complexity--performance)
- [Validation & Minimal Unit Tests](#validation--minimal-unit-tests)
- [References](#references)

---

## Features

- **True convolution:** You already pass the **flipped** kernel, so the operation equals mathematical convolution.  
- **Stride:** Compute responses on a coarser output grid (downsampling).  
- **Zero padding:** Symmetric zero padding of `(kh, kw)` pixels.  
- **Separable filters:** Automatically detects and uses a `ky ⊗ kx` path (horizontal + vertical), with SVD fallback.  
- **Tiling + multiprocessing:** Tile-wise processing via `ProcessPoolExecutor` with `multiprocessing.shared_memory`.  
- **Grayscale or color:** Grayscale path (including a “multichannel gray” detector) or 3‑channel path (independent per channel).  
- **Optional border suppression:** Sets outer responses (width `kh, kw`) to 0 for visualization.  
- **Scaling:** For 1‑channel outputs, optional `convertScaleAbs` to `uint8`.

---

## Mathematics (concise)

Given:
- Image `f ∈ R^{H×W}` (or `H×W×C`)
- **Flipped** kernel `k ∈ R^{kH×kW}` (odd `kH, kW`)
- Stride `sy, sx ∈ N`
- Padded image `f_pad` with `kh = floor(kH/2)`, `kw = floor(kW/2)`

**Convolution (per channel):**
```text
O[i,j] = sum_{u=0}^{kH-1} sum_{v=0}^{kW-1}
         k[u,v] * f_pad[i*sy + u, j*sx + v]
```

**Output size:**
```text
H_out = ceil(H / sy)
W_out = ceil(W / sx)
```

**Separable convolution** if `k[u,v] = ky[u] * kx[v]`:
```text
H[r,c] = sum_{dx=0}^{kW-1} kx[dx] * f_pad[r, c + dx]
O[i,j] = sum_{dy=0}^{kH-1} ky[dy] * H[i*sy + dy, j]
```

**Separable detection (SVD fallback):**
```text
K = U Σ V^T
K1 = sigma1 * (u1 * v1^T)                  # best rank-1 approximation
rel_err = ||K - K1||_F / ||K||_F <= tol_rel
ky = sqrt(sigma1) * u1
kx = sqrt(sigma1) * v1
```

---

## API

### `default(image, kernel, stride=(1,1), edge_filter=False, use_conv_scale=True) -> np.ndarray`

- **Parameters**
  - `image`: `np.ndarray` (`H×W` or `H×W×C`, integer or float; internally cast to `float32`).
  - `kernel`: `list[list[float]]` or 2D `np.ndarray` with **odd** sizes. **Already flipped** so the operation is true convolution.
  - `stride`: `(sy, sx)`, both `>= 1`.
  - `edge_filter`: `bool`. Forces grayscale (e.g., for edge detectors).
  - `use_conv_scale`: `bool`. For 1‑channel output: `True` → `convertScaleAbs` to `uint8`, else `float32`.

- **Returns**
  - Grayscale: `uint8` (if `use_conv_scale=True`) or `float32`.
  - Color: `float32` with 3 channels.

- **Internal constants**
  - `TILE_SIZE = 1024`
  - `KEEP_FREE_CORES = 1`  → `max_workers = max(1, CPU - max(1, KEEP_FREE_CORES))`
  - `SUPPRESS_PADDING_BORDER = False`
  - `tol_rel (separable test) = 1e-6`

---

## Examples

> **Install (typical):**
> ```bash
> pip install numpy opencv-python
> ```

### 1) Simple 2D convolution (grayscale), stride 1
```python
import numpy as np
import cv2

# Grayscale input
img = cv2.imread("input.png", cv2.IMREAD_GRAYSCALE)  # H×W, uint8

# Example 3×3 kernel, provided already flipped (e.g., box filter)
kernel = [
    [1/9, 1/9, 1/9],
    [1/9, 1/9, 1/9],
    [1/9, 1/9, 1/9],
]

from your_module import default  # replace with actual import

out = default(img, kernel, stride=(1,1), edge_filter=True, use_conv_scale=True)
cv2.imwrite("out_box.png", out)
```

### 2) Color input, stride 2 (downsampling)
```python
import numpy as np
import cv2

img = cv2.imread("input_color.png", cv2.IMREAD_COLOR)  # H×W×3, uint8

# 5×5 Gaussian (already flipped)
gauss5 = [
    [2,  4,  5,  4, 2],
    [4,  9, 12,  9, 4],
    [5, 12, 15, 12, 5],
    [4,  9, 12,  9, 4],
    [2,  4,  5,  4, 2],
]
gauss5 = (np.array(gauss5, dtype=np.float32) / np.sum(gauss5)).tolist()

from your_module import default
out = default(img, gauss5, stride=(2,2), edge_filter=False, use_conv_scale=False)
cv2.imwrite("out_gauss_stride2.png", out.astype(np.uint8))
```

### 3) About **true convolution**
Since you **already flip** the kernel, nothing else is required in the call.  
If you ever want **correlation** instead, pass the **unflipped** kernel.

---

## Implementation Details

- **Grayscale path:** Enabled if `edge_filter=True`, the input is 1‑channel, 2‑channel, or detected as “multichannel gray” (variance between first two channels `< 1e-8`).  
- **Tiling:** The **output** is partitioned into tiles (max `1024×1024`); each tile is computed in its worker process.  
- **Shared memory:** Image buffers (`float32`) and output live in `multiprocessing.shared_memory` to avoid cross‑process copies.  
- **Separable path:** First **horizontal** (1D `kx`) into an intermediate buffer `H`, then **vertical** (1D `ky`).  
- **Non‑separable path:** Loop over all kernel offsets `(dy, dx)` with `w != 0`, multiply and accumulate on the stride grid.  
- **Optional border suppression:** Sets the outer `kh` rows / `kw` columns of the output to 0 (to visually suppress padding artefacts).

---

## Complexity & Performance

Let `N_out = H_out * W_out`.

- **Non‑separable:** `O(N_out * kH * kW)`  
- **Separable:** `O(N_out * (kH + kW))`

**Tips:**
- Use the separable path for large, smooth kernels (e.g., Gaussian).  
- For **stride > 1**, apply a **low‑pass** (e.g., Gaussian) first to reduce aliasing.  
- Adjust tile size and `max_workers` to your hardware.  
- Alternative border modes (reflect/replicate) can avoid darkening due to zero padding (if implemented).

---

## Validation & Minimal Unit Tests

1. **Dirac impulse `δ`**
```text
f = δ  (one pixel = 1, rest = 0)  ⇒  O equals the kernel sampled on the stride grid
```

2. **Constant image**
```text
f ≡ c  ⇒  O ≡ c * sum(k)  (for stride 1)
```

3. **Separable vs. full 2D**
```text
For a separable kernel (e.g., Gaussian), both paths should match within tolerance.
```

4. **Stride comparison**
```text
s = (1,1) vs. s = (2,2): visible downsampling; without pre‑smoothing → aliasing.
```

---

## References

- **OpenCV image filtering & correlation behavior**  
  OpenCV documentation on linear image filtering (`filter2D`) and border handling; practical note: `filter2D` computes correlation—flip the kernel to obtain true convolution.

- **OpenCV `convertScaleAbs`**  
  Core API reference: scales, takes absolute values, and converts to 8‑bit unsigned integers.

- **Padding, stride, and cross‑correlation (output‑size intuition)**  
  *Dive into Deep Learning (D2L)*, “Padding and Stride” chapter—definitions, output‑size formulas, and intuition about striding as downsampling.

- **Separable filtering**  
  R. Szeliski, *Computer Vision: Algorithms and Applications*, 2nd ed. (final draft available): linear filtering, separable filters, and efficiency considerations.

- **Best rank‑k approximation (Eckart–Young–Mirsky theorem)**  
  Standard linear algebra result showing SVD yields the optimal low‑rank approximation under the Frobenius norm (see e.g., Golub & Van Loan, *Matrix Computations*, 4th ed.).

- **Convolution vs. correlation in image processing**  
  R. C. Gonzalez & R. E. Woods, *Digital Image Processing* (3rd/4th ed.): spatial filtering fundamentals covering convolution and correlation.

