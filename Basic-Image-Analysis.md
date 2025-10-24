## Normalization to [0,1]
- **Formula:** <math><mrow><mi>y</mi><mo>=</mo><mfrac><mrow><mi>x</mi><mo>-</mo><msub><mi>v</mi><mi>min</mi></msub></mrow><mrow><msub><mi>v</mi><mi>max</mi></msub><mo>-</mo><msub><mi>v</mi><mi>min</mi></msub><mo>+</mo><mi>&#x03B5;</mi></mrow></mfrac></mrow></math>
- **Meaning:** Robustly scales intensities/channels to the unit range.
- **Comparison interpretation:** No direct comparison statement; only rescales values.

## Luminance from RGB
- **Formula:** <math><mrow><mi>Y</mi><mo>=</mo><mn>0.2989</mn><mi>R</mi><mo>+</mo><mn>0.5870</mn><mi>G</mi><mo>+</mo><mn>0.1140</mn><mi>B</mi></mrow></math>
- **Meaning:** Perceptual brightness from RGB-like channels.
- **Comparison interpretation:** Interpret indirectly via brightness statistics (e.g., <math><mi>&#x0394;&#x03BC;</mi></math>, quantiles).

## Histogram probability
- **Formula:** <math><mrow><msub><mi>p</mi><mi>i</mi></msub><mo>=</mo><mfrac><msub><mi>h</mi><mi>i</mi></msub><mrow><mo>&#x2211;</mo><msub><mi>h</mi><mi>j</mi></msub></mrow></mfrac></mrow></math>
- **Meaning:** Normalized density per bin.
- **Comparison interpretation:** Compare via <math><mi>JS</mi></math> divergence; larger values mean stronger distribution shift.

## Entropy (bits)
- **Formula:** <math><mrow><mi>H</mi><mo>=</mo><mo>&#x2212;</mo><mrow><mo>&#x2211;</mo><msub><mi>p</mi><mi>i</mi></msub><mo>&#x22C5;</mo><msub><mo>log</mo><mn>2</mn></msub><mo>&#x2061;</mo><msub><mi>p</mi><mi>i</mi></msub></mrow></mrow></math>
- **Meaning:** Disorder/information content of the brightness distribution.
- **Comparison interpretation:** <math><mi>&#x0394;H</mi>&#x003E;0</math> → more variety/details/noisier; <math><mi>&#x0394;H</mi>&#x003C;0</math> → more uniform, possibly smoothing/clipping.

## Otsu – between-class variance and threshold
- **Formula:** <math><mrow><msup><mi>&#x03C3;</mi><mn>2</mn></msup><mo stretchy="false">(</mo><mi>k</mi><mo stretchy="false">)</mo><mo>=</mo><mfrac><mrow><mo>(</mo><mi>&#x03BC;</mi><mi>T</mi><mo>&#x22C5;</mo><mi>&#x03C9;</mi><mi>k</mi><mo>&#x2212;</mo><mi>&#x03BC;</mi><mi>k</mi><mo>)</mo><msup><mo></mo></msup></mrow><mrow><mi>&#x03C9;</mi><mi>k</mi><mo>&#x2062;</mo><mo>(</mo><mn>1</mn><mo>&#x2212;</mo><mi>&#x03C9;</mi><mi>k</mi><mo>)</mo><mo>+</mo><mi>&#x03B5;</mi></mrow></mfrac><mo>,</mo><mspace width="0.5em"/><mi>t</mi><mo>=</mo><mo>argmax</mo><mo>&#x2061;</mo><mi>k</mi><mspace width="0.25em"/><msup><mi>&#x03C3;</mi><mn>2</mn></msup><mo stretchy="false">(</mo><mi>k</mi><mo stretchy="false">)</mo></mrow></math>
- **Meaning:** Automatic thresholding (binarization) via maximum class separation.
- **Comparison interpretation:** <math><mi>&#x0394;t</mi>&#x003E;0</math> → tends brighter/foreground shifts; <math><mi>&#x0394;t</mi>&#x003C;0</math> → darker/background dominance.

## Channel covariance
- **Formula:** <math><mrow><mi>&#x03A3;</mi><mo>=</mo><mi>cov</mi><mo stretchy="false">(</mo><mi>X</mi><mo stretchy="false">)</mo></mrow></math>
- **Meaning:** Spread and coupling between channels.
- **Comparison interpretation:** Larger variances → more contrast per channel; larger off-diagonals → stronger channel dependencies.

## Channel correlation
- **Formula:** <math><mrow><msub><mi>&#x03C1;</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>=</mo><mfrac><msub><mi>&#x03A3;</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mrow><msub><mi>&#x03C3;</mi><mi>i</mi></msub><mo>&#x22C5;</mo><msub><mi>&#x03C3;</mi><mi>j</mi></msub></mrow></mfrac></mrow></math>
- **Meaning:** Dimensionless linear dependence across channels.
- **Comparison interpretation:** Large <math>|&#x0394;&#x03C1;|</math> → channels couple/decouple (e.g., white balance/tint).

## Z-score, skewness, excess kurtosis
- **Formula:** <math><mrow><mi>z</mi><mo>=</mo><mfrac><mi>x</mi><mo>-</mo><mi>&#x03BC;</mi></mfrac><mi>&#x03C3;</mi><mo>,</mo><mspace width="0.5em"/><mi>skew</mi><mo>=</mo><mi>E</mi><mo>[</mo><msup><mi>z</mi><mn>3</mn></msup><mo>]</mo><mo>,</mo><mspace width="0.5em"/><msub><mi>kurt</mi><mi>ex</mi></msub><mo>=</mo><mi>E</mi><mo>[</mo><msup><mi>z</mi><mn>4</mn></msup><mo>]</mo><mo>&#x2212;</mo><mn>3</mn></mrow></math>
- **Meaning:** Shape of the intensity distribution.
- **Comparison interpretation:** Skewness ↑ → brighter outliers; ↓ → darker outliers. Kurtosis ↑ → more extremes/clipping; ↓ → flatter distribution.

## Hasler–Süsstrunk colorfulness
- **Formula:** <math><mrow><mi>CF</mi><mo>=</mo><msqrt><mrow><mi>Var</mi><mo>(</mo><mi>R</mi><mo>-</mo><mi>G</mi><mo>)</mo><mo>+</mo><mi>Var</mi><mo>(</mo><mn>0.5</mn><mo>(</mo><mi>R</mi><mo>+</mo><mi>G</mi><mo>)</mo><mo>-</mo><mi>B</mi><mo>)</mo></mrow></msqrt><mo>+</mo><mn>0.3</mn><mo>(</mo><mi>Std</mi><mo>(</mo><mi>R</mi><mo>-</mo><mi>G</mi><mo>)</mo><mo>+</mo><mi>Std</mi><mo>(</mo><mn>0.5</mn><mo>(</mo><mi>R</mi><mo>+</mo><mi>G</mi><mo>)</mo><mo>-</mo><mi>B</mi><mo>)</mo><mo>)</mo></mrow></math>
- **Meaning:** Image colorfulness (color contrast).
- **Comparison interpretation:** <math>&#x0394;CF&#x003E;0</math> → more saturated/stronger color contrast; <math>&#x0394;CF&#x003C;0</math> → desaturated/more neutral.

## Fourier power spectrum
- **Formula:** <math><mrow><mi>P</mi><mo>(</mo><mi>u</mi><mo>,</mo><mi>v</mi><mo>)</mo><mo>=</mo><mo>|</mo><mi>&#x2131;</mi><mo>{</mo><mi>Y</mi><mo>}</mo><mo>(</mo><mi>u</mi><mo>,</mo><mi>v</mi><mo>)</mo><mo>|</mo><msup><mo></mo><mn>2</mn></msup></mrow></math>
- **Meaning:** Frequency-domain energy of luminance.
- **Comparison interpretation:** Use derived metrics (HF ratio, centroid) for comparison.

## High-frequency energy ratio
- **Formula:** <math><mrow><mfrac><mrow><mo>&#x2211;</mo><msub><mi>P</mi><mtext>HF</mtext></msub></mrow><mrow><mo>&#x2211;</mo><mi>P</mi></mrow></mfrac></mrow></math>
- **Meaning:** Share of high-frequency energy (detail/sharpness).
- **Comparison interpretation:** ↑ → more detail/sharpening/noise; ↓ → smoothing/blur/compression.

## Spectral centroid
- **Formula:** <math><mrow><mfrac><mrow><mo>&#x2211;</mo><mi>P</mi><mo>&#x22C5;</mo><msub><mi>r</mi><mtext>norm</mtext></msub></mrow><mrow><mo>&#x2211;</mo><mi>P</mi></mrow></mfrac></mrow></math>
- **Meaning:** Mean frequency location (radially normalized).
- **Comparison interpretation:** ↑ → finer structures dominate; ↓ → coarser structures.

## Autocorrelation & off-center peak ratio
- **Formula:** <math><mrow><mi>&#x1D6C0;</mi><mo>=</mo><msup><mi>&#x2131;</mi><mo>&#x2212;1</mo></msup><mo>{</mo><mo>|</mo><mi>&#x2131;</mi><mo>{</mo><mi>Y</mi><mo>}</mo><mo>|</mo><msup><mo></mo><mn>2</mn></msup><mo>}</mo><mo>,</mo><mspace width="0.5em"/><mtext>Peak</mtext><mo>=</mo><mfrac><mrow><mo>max</mo><mo>_{</mo><mo>(</mo><mi>i</mi><mo>,</mo><mi>j</mi><mo>)</mo><mo>&#x2260;</mo><mo>(</mo><mn>0</mn><mo>,</mo><mn>0</mn><mo>)}</mo><msub><mi>&#x1D6C0;</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub></mrow><mrow><msub><mi>&#x1D6C0;</mi><mrow><mn>0</mn><mn>0</mn></mrow></msub><mo>+</mo><mi>&#x03B5;</mi></mrow></mfrac></mrow></math>
- **Meaning:** Periodicities/texture; off-center peak relative to the central autocorrelation peak.
- **Comparison interpretation:** ↑ → stronger periodicity/patterns; ↓ → less regular texture.

## Mean delta
- **Formula:** <math><mrow><mi>&#x0394;&#x03BC;</mi><mo>=</mo><msub><mi>&#x03BC;</mi><mtext>after</mtext></msub><mo>-</mo><msub><mi>&#x03BC;</mi><mtext>before</mtext></msub></mrow></math>
- **Meaning:** Brightness shift between images.
- **Comparison interpretation:** <math>&#x003E;0</math> → image became brighter; <math>&#x003C;0</math> → darker.

## Standard deviation delta
- **Formula:** <math><mrow><mi>&#x0394;&#x03C3;</mi><mo>=</mo><msub><mi>&#x03C3;</mi><mtext>after</mtext></msub><mo>-</mo><msub><mi>&#x03C3;</mi><mtext>before</mtext></msub></mrow></math>
- **Meaning:** Absolute contrast change.
- **Comparison interpretation:** <math>&#x003E;0</math> → more contrast; <math>&#x003C;0</math> → less contrast.

## Relative contrast change
- **Formula:** <math><mrow><mfrac><msub><mi>&#x03C3;</mi><mtext>after</mtext></msub><mo>-</mo><msub><mi>&#x03C3;</mi><mtext>before</mtext></msub><mrow><msub><mi>&#x03C3;</mi><mtext>before</mtext></msub><mo>+</mo><mi>&#x03B5;</mi></mrow></mfrac></mrow></math>
- **Meaning:** Relative (scale-robust) contrast change.
- **Comparison interpretation:** Same sign meaning as for <math>&#x0394;&#x03C3;</math>; normalized for robustness.

## Entropy delta
- **Formula:** <math><mrow><mi>&#x0394;H</mi><mo>=</mo><msub><mi>H</mi><mtext>after</mtext></msub><mo>-</mo><msub><mi>H</mi><mtext>before</mtext></msub></mrow></math>
- **Meaning:** Change in information content.
- **Comparison interpretation:** ↑ → more complexity/details/noise; ↓ → more homogeneous, possibly smoothed.

## Quantile deltas
- **Formula:** <math><mrow><mi>&#x0394;q</mi><mo>=</mo><msub><mi>q</mi><mtext>after</mtext></msub><mo>-</mo><msub><mi>q</mi><mtext>before</mtext></msub></mrow></math>
- **Meaning:** Shifts in lower/upper parts (e.g., 5/95&nbsp;%).
- **Comparison interpretation:** <math>&#x0394;q_{0.05}</math> ↑ → lifted shadows; <math>&#x0394;q_{0.95}</math> ↑ → lifted highlights.

## Otsu threshold delta
- **Formula:** <math><mrow><mi>&#x0394;t</mi><mo>=</mo><msub><mi>t</mi><mtext>after</mtext></msub><mo>-</mo><msub><mi>t</mi><mtext>before</mtext></msub></mrow></math>
- **Meaning:** Change in optimal threshold.
- **Comparison interpretation:** ↑ → foreground separates at higher brightness; ↓ → at lower brightness.

## Jensen–Shannon divergence
- **Formula:** <math><mrow><mi>JS</mi><mo>=</mo><mfrac><mn>1</mn><mn>2</mn></mfrac><mi>KL</mi><mo>(</mo><mi>P</mi><mo>&#x2225;</mo><mi>M</mi><mo>)</mo><mo>+</mo><mfrac><mn>1</mn><mn>2</mn></mfrac><mi>KL</mi><mo>(</mo><mi>Q</mi><mo>&#x2225;</mo><mi>M</mi><mo>)</mo><mo>,</mo><mspace width="0.35em"/><mi>M</mi><mo>=</mo><mfrac><mi>P</mi><mn>2</mn></mfrac><mo>+</mo><mfrac><mi>Q</mi><mn>2</mn></mfrac></mrow></math>
- **Meaning:** Symmetric distance between histograms (base 2).
- **Comparison interpretation:** Higher → stronger global shift in brightness/contrast/shape of the distribution.

## Clipping fraction delta
- **Formula:** <math><mrow><mi>&#x0394;c</mi><mo>=</mo><msub><mi>c</mi><mtext>after</mtext></msub><mo>-</mo><msub><mi>c</mi><mtext>before</mtext></msub></mrow></math>
- **Meaning:** Change of clipped pixel fractions (black/white).
- **Comparison interpretation:** <math>&#x0394;c_{black}</math> ↑ → more shadow clipping; <math>&#x0394;c_{white}</math> ↑ → more highlight clipping.

## Vector delta (per channel)
- **Formula:** <math><mrow><mi>&#x0394;</mi><mi>v</mi><mo>=</mo><msup><mi>v</mi><mtext>after</mtext></msup><mo>-</mo><msup><mi>v</mi><mtext>before</mtext></msup></mrow></math>
- **Meaning:** Element-wise difference for mean/var/std/min/max per channel.
- **Comparison interpretation:** Interpret per channel; e.g., <math>&#x0394;&#x03BC;_R&#x003E;0</math> → more red/warmer tint.

## Correlation matrix delta
- **Formula:** <math><mrow><mi>&#x0394;</mi><mi>R</mi><mo>=</mo><msub><mi>R</mi><mtext>after</mtext></msub><mo>-</mo><msub><mi>R</mi><mtext>before</mtext></msub></mrow></math>
- **Meaning:** Change in channel correlations.
- **Comparison interpretation:** Structural changes indicate white balance/tint/color post-processing.

## Frobenius norm of &#x0394;R
- **Formula:** <math><mrow><mo>&#x2225;</mo><mi>&#x0394;</mi><mi>R</mi><mo>&#x2225;</mo><msub><mo></mo><mi>F</mi></msub><mo>=</mo><msqrt><mrow><mo>&#x2211;</mo><msup><mrow><mo>|</mo><msub><mi>&#x0394;</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>|</mo></mrow><mn>2</mn></msup></mrow></msqrt></mrow></math>
- **Meaning:** Overall change magnitude of correlations.
- **Comparison interpretation:** Higher → larger global change in color structure.

## Maximum correlation change
- **Formula:** <math><mrow><mo>max</mo><mo> </mo><mo>|</mo><msub><mi>&#x0394;</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>|</mo></mrow></math>
- **Meaning:** Strongest pairwise change in <math>&#x0394;R</math>.
- **Comparison interpretation:** Identifies the most affected channel pair (local root cause).

## Frequency metric deltas
- **Formula:** <math><mrow><mi>&#x0394;</mi><mtext>HF ratio</mtext><mo>,</mo><mspace width="0.35em"/><mi>&#x0394;</mi><mtext>spectral centroid</mtext><mo>,</mo><mspace width="0.35em"/><mi>&#x0394;</mi><mtext>autocorr peak</mtext></mrow></math>
- **Meaning:** Changes in detail level, frequency location, and periodicity.
- **Comparison interpretation:** ↑ HF/centroid → sharper/noisier; ↓ → smoothed/softer. Autocorr-peak ↑ → more regular textures.

## Flag triggers (examples)
- **Formula:** <math><mrow><mo>|</mo><mi>&#x0394;&#x03BC;</mi><mo>|</mo><mo>&#x003E;</mo><msub><mi>&#x03C4;</mi><mtext>mean</mtext></msub><mo>,</mo><mspace width="0.25em"/><mo>|</mo><mfrac><mi>&#x0394;&#x03C3;</mi><mrow><msub><mi>&#x03C3;</mi><mtext>before</mtext></msub><mo>+</mo><mi>&#x03B5;</mi></mrow></mfrac><mo>|</mo><mo>&#x003E;</mo><msub><mi>&#x03C4;</mi><mtext>stdrel</mtext></msub><mo>,</mo><mspace width="0.25em"/><mo>|</mo><mi>&#x0394;CF</mi><mo>|</mo><mo>&#x003E;</mo><msub><mi>&#x03C4;</mi><mtext>color</mtext></msub><mo>,</mo><mspace width="0.25em"/><mi>JS</mi><mo>&#x003E;</mo><msub><mi>&#x03C4;</mi><mtext>JS</mtext></msub></mrow></math>
- **Meaning:** Logic for warning/notice flags via thresholds <math>&#x03C4;</math>.
- **Comparison interpretation:** Exceeding thresholds triggers the respective flags (e.g., smoothing/sharpening).

---
