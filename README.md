# R package performance collection

[한국어](README.ko.md)

This collection documents performance changes in ten R package forks. Each package was compared with its original on the same inputs. The Git submodules under `packages/` point to the commits used for the expanded validation.

## Forks

| Package | Operation | Representative large input | Working branch |
|---|---|---:|---|
| [vegan](https://github.com/ACORN0415/vegan) | Bray–Curtis distance | 7.98× with CUDA | `bray-cpu-cuda` |
| [e1071](https://github.com/ACORN0415/e1071) | Naive Bayes probability prediction | 68.16× | `naive-bayes-batch` |
| [irr](https://github.com/ACORN0415/irr) | Krippendorff’s alpha | 288.31× | `kripp-alpha-native` |
| [Hmisc](https://github.com/ACORN0415/Hmisc) | Spearman correlation | 5.90× | `rcorr-openmp` |
| [energy](https://github.com/ACORN0415/energy) | Distance covariance permutation test | 2.33× on CPU | `dcov-openmp-cuda-probe` |
| [randomForest](https://github.com/ACORN0415/randomForest) | Numeric regression prediction | 5.67× | `regression-predict-openmp` |
| [cluster](https://github.com/ACORN0415/cluster) | Silhouette score | 22% slower at eight threads | `silhouette-openmp-experiment` |
| [FNN](https://github.com/ACORN0415/FNN) | kd-tree nearest-neighbor queries | 6.29× | `kd-query-openmp` |
| [dtw](https://github.com/ACORN0415/dtw) | DTW across time-series pairs | 2.32× | `dtwdist-parallel` |
| [psych](https://github.com/ACORN0415/psych) | Correlation confidence intervals | 23.54× | `corr-test-ci-labels` |

Speedups use the original single-thread median divided by the modified median. The parallel CPU paths used eight threads, and dtw used eight R processes. The e1071, irr, and psych modifications used one thread.

## Changes by package

### vegan · Bray–Curtis

- Added FP64 paths for finite, nonnegative dense numeric matrices while retaining R preprocessing and the packed `dist` representation.
- OpenMP distributes independent distance pairs. CUDA computes the pairs on the device and copies results to the host in tiles. The original path is the default, and R options select CPU or GPU acceleration.
- For a 4,500 × 96 input, the original took 1,462.4 ms, OpenMP took 419.5 ms, and CUDA took 183.2 ms including transfers. On the 20-row real `dune` dataset, the original took 0.154 ms and CUDA took 1.345 ms. [Validation details](https://github.com/ACORN0415/vegan#original-vs-modified-validation)

### e1071 · Naive Bayes

- Batched Gaussian density calculations by class and predictor. Probability thresholds, missing observations, and log-score normalization follow the original implementation.
- The initial batched path covers supported numeric models. Categorical models and special inputs use the original path in that version.
- With 24,000 rows and 5% missing observations, prediction went from 6,877.3 ms to 100.9 ms. Probabilities also matched on the real iris and Pima datasets. [Validation details](https://github.com/ACORN0415/e1071#original-vs-modified-validation)

### irr · Krippendorff’s alpha

- Precomputed category indices and accumulated the coincidence matrix in C. Subject and rater-pair traversal, missing-value handling, weights, and symmetric matrix updates follow the original calculation.
- For the interval case with 24 raters, 3,000 subjects, and 12% missing values, time went from 2,390.6 ms to 8.29 ms. [Validation details](https://github.com/ACORN0415/irr#original-vs-modified-validation)

### Hmisc · rcorr

- Parallelized variable pairs in Fortran with OpenMP. Each thread uses its own workspace for removing missing observations and computing Spearman ranks.
- Pairwise summation and ranking were preserved. Correlation coefficients, valid sample counts, and p-values matched.
- The 1,200 × 128 Spearman case went from 965.1 ms to 163.5 ms. On the R 4.1.2 host, validation used the existing R wrapper and Fortran kernel separately. [Validation details](https://github.com/ACORN0415/Hmisc#original-vs-modified-validation)

### energy · Distance covariance permutation test

- The R main thread generates permutations in the original order. OpenMP distributes independent matrix sums and preserves each sum's operation order. Permutation results, p-values, and the final R random number generator state matched.
- The full CPU call for 1,200 rows and 127 permutations went from 384.6 ms to 164.7 ms. The CUDA experiment takes already-centered matrices. [Validation details](https://github.com/ACORN0415/energy#original-vs-modified-validation)

### randomForest · Regression prediction

- Distributed numeric regression prediction rows across threads. Trees are traversed in the original order for each row, with the existing prediction routine writing the assigned output.
- The initial change uses existing paths for classification, categorical prediction, and proximities. Tree-level predictions and terminal nodes were compared against the original.
- With 150 trees and 35,000 prediction rows, time went from 347.1 ms to 61.2 ms. [Validation details](https://github.com/ACORN0415/randomForest#original-vs-modified-validation)

### cluster · Silhouette experiment

- Assigned each output row to a single worker while retaining the per-observation summation order over distances.
- With distances already computed for 4,200 observations, the original took 121.4 ms and the eight-thread experimental version took 148.0 ms. [Validation details](https://github.com/ACORN0415/cluster#original-vs-modified-validation)

### FNN · kd-tree queries

- Moved shared ANN search state into query-local state. Workers share the tree and reuse their own nearest-neighbor candidate queue.
- Neighbor order and distances matched, including ties and duplicates. With 12,000 reference points, 4,000 queries, and 16 dimensions, time including tree construction went from 2,204.1 ms to 350.2 ms. [Validation details](https://github.com/ACORN0415/FNN#original-vs-modified-validation)

### dtw · Time-series pairs

- Distributed batches of target series in the default numeric `dtwDist()` path across independent R processes. Each pair uses the original dynamic program, with output ordering and dimension names preserved.
- An R option enables parallel execution on Unix-like systems. Custom arguments and worker warnings or errors use the original path.
- For 1,344 pairs of length-155 series, time went from 1,637.9 ms to 704.8 ms. The original was faster on the small Nottingham temperature case because of process overhead. [Validation details](https://github.com/ACORN0415/dtw#original-vs-modified-validation)

### psych · Correlation confidence intervals

- Built confidence-interval row names as a vector and applied them in one assignment. Statistical calculations were preserved, and duplicate names use the original handling.
- For a 300 × 135 input with confidence intervals, time went from 1,213.4 ms to 51.5 ms. With intervals disabled, the original and modified timings were 44.0 ms and 47.3 ms. [Validation details](https://github.com/ACORN0415/psych#original-vs-modified-validation)

## Validation data

- Return values, attributes, and warnings matched across **33 real and synthetic cases**.
- Benchmarks ran on a Ryzen 5 5600 with R 4.1.2, and CUDA cases used an RTX 3080. Results are medians of three calls after one warm-up. The synthetic input seed was `20261203`.
- [Complete performance CSV](benchmarks/validation-summary.csv) · [Validation commits](benchmarks/fork-commits.csv)

```bash
git clone --recurse-submodules https://github.com/ACORN0415/r-package-performance.git
```

## Expanded validation

The submodules are pinned to the commits validated for the changes below. The summary table and initial CSV above cover the first round.

| Package | Expanded change |
|---|---|
| vegan | Shared pair traversal and result handling for 22 distance methods, observation repacking, and OpenMP |
| e1071 | Batched mixed and categorical Naive Bayes and class prediction |
| irr | Per-category coincidence counts and quadratic-time ordinal disagreement |
| Hmisc | Reuse of ranks and centered values for complete columns |
| energy | Contiguous centered distance matrices and parallel distance calculation |
| randomForest | Parallel classification tree traversal and voting by row |
| cluster | Direct distance reads and tiled output accumulation |
| FNN | kd-tree workspace reuse for self-queries, entropy, and KL estimates |
| dtw | Removed temporary matrices for unrestricted windows and added a dedicated symmetric2 recurrence |
| psych | Reused Spearman ranks and bulk-assigned `corr.p` confidence-interval row names |

[Expanded commits](benchmarks/expanded-fork-commits.csv) · [Common comparison](benchmarks/expanded-validation.csv) · [Targeted comparison](benchmarks/expanded-targeted.csv) · [vegan](benchmarks/expanded-vegan.csv) · [e1071](benchmarks/expanded-e1071.csv) · [irr](benchmarks/expanded-irr.csv)
