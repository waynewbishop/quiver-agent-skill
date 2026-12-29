# Quiver conventions and traps

Hand-written. Each rule below is a mistake that is easy to make with Quiver and has been checked against Quiver 1.8.0. Signatures live in `reference/`; this file explains how to use them correctly.

## Data shapes

- Quiver has no `Vector`, `Matrix`, or `DataFrame` type. A vector is `[Double]`, a matrix or feature table is `[[Double]]` (one row per sample), class labels are `[Int]`, and regression targets are `[Double]`. Do not invent wrapper types. `Panel` is the one columnar container; use it only when the user is working with named columns.
- `[Double] + [Double]` uses Swift's own `+`, which **concatenates** the arrays: `[1, 2] + [3, 4]` is `[1, 2, 3, 4]`. For element-wise math, call `a.add(b)`, `a.subtract(b)`, `a.multiply(b)`, or `a.divide(b)`. Quiver's operators only broadcast a scalar: `vector * 2.0`, `vector + 1.0`.
- `[[Double]].multiply(_:)` is element-wise. The matrix product is `multiplyMatrix(_:)`. A dot product is `dot(_:)`.

## Optionals versus throws

- Statistics that can be undefined return an optional rather than `NaN`: `mean()`, `median()`, `variance()`, `standardDeviation()`, `quartiles()`, `percentile(_:)`, `zScore(of:)`, `correlation(with:)`, `argMin()`, `argMax()`, and others. `nil` means "undefined for this data" (empty input, zero variance), not an error. Unwrap with `guard let` or `if let`, and never with `!`.
- `correlation(with:)` returns `Double?` from 1.2.5 on. A constant vector gives `nil`.
- Fitting a model that solves or iterates throws: `LinearRegression.fit`, `Ridge.fit`, `GradientDescent.fit`, `LogisticRegression.fit`, the `Pipeline.fit` overloads for those models, `inverted()`, and `TrueEffortScore(history:labeledSamples:labels:)`. Call these with `try` inside `do`/`catch`.
- `KMeans.fit`, `KNearestNeighbors.fit`, `KNearestNeighborsRegressor.fit`, `GaussianNaiveBayes.fit`, `BernoulliNaiveBayes.fit`, `PCA.fit`, `StandardScaler.fit`, `FeatureScaler.fit`, and their `Pipeline.fit` overloads do not throw. Neither do `singularValueDecomposed()` and `leastSquares(_:tolerance:)`. Do not wrap them in `try`.
- Every hypothesis test (1.8.0) returns `HypothesisTest?`. The related calls are optional too: `confidenceInterval(level:)` returns `ConfidenceInterval?`, the Cohen's d methods and `rocAUC(actual:)` return `Double?`, and `rocCurve(actual:)` returns `ROCCurve?`. `nil` means the data cannot support the result (fewer than two values, no variation, a non-finite value, mismatched lengths, a table with an empty row). `logLoss(actual:)` returns a plain `Double`.
- When unsure, read the declaration in `reference/`: a `?` on the return type means unwrap, and `throws` means `try`.
- Write examples as top-level script code unless the user's code is inside a function. Quiver code usually runs in a `main.swift`, a playground, or a notebook cell, where `return` is a compile error. Use `if let` and `if`/`else` there, not `guard ... else { return }`.

## Fitting models

- Models are value types created by a static `fit`. There is no `init()` followed by `train()`, and no unfitted state to check. The exceptions: `ResidualModel(model:)` wraps an already-fitted regressor, and `TrueEffortScore` is a mutable model held in a `var` (see below).
- Classifiers take `labels: [Int]`: `KNearestNeighbors`, `GaussianNaiveBayes`, `BernoulliNaiveBayes`, `LogisticRegression`. Regressors take `targets: [Double]`: `LinearRegression`, `Ridge`, `GradientDescent`, `KNearestNeighborsRegressor` (1.8.0). Do not swap them.
- For yes/no features (word endings, keywords, on/off flags), use `BernoulliNaiveBayes` (Quiver 1.7.0 or later), not `GaussianNaiveBayes`. Encode every feature as exactly `0.0` or `1.0`; any other value traps. Do not scale its features, and do not put it in a `Pipeline`. It supports any number of classes. On Quiver 1.6.0 or earlier it does not exist; tell the user rather than substituting `GaussianNaiveBayes`, which becomes near-certain when a flag never fires in one class.
- `KMeans.fit(data:k:seed:)` takes `data:`, not `features:`. Its cluster numbers are arbitrary; never assume cluster 0 is the first group.
- `GradientDescent`, `LogisticRegression`, and `Ridge` are the iterative models where feature scale changes the result. Standardize their inputs: fit `GradientDescent` and `LogisticRegression` through `Pipeline`; `Ridge` has no `Pipeline` overload, so fit a `StandardScaler` on the training features, transform with it, and reuse it at prediction time. Ridge's L2 penalty is also scale-dependent, so unstandardized features are penalized unevenly. The default `learningRate` of `0.01` is deliberately conservative and can hit the 1,000-iteration cap. After fitting any of the three, check `outcome`: `.maxIterationsReached` means the coefficients are not trustworthy. Perfectly separable classes never converge for `LogisticRegression`.
- Predict with the same fitted scaler that transformed the training data, never with a freshly fitted one. `Pipeline` does this for you: `pipeline.predict(rawFeatures)` scales internally (and applies PCA when the pipeline has a reducer).
- `Pipeline.fit(features:targets:)` with no extra arguments resolves to `Pipeline<LinearRegression>`. To get gradient descent, annotate the type: `let model: Pipeline<GradientDescent> = try Pipeline.fit(...)`.
- `Pipeline` exposes `predict` only. For probabilities from a logistic pipeline, transform first, then call the inner model: `pipeline.model.predictProbabilities(pipeline.scaler.transform(rows))`. If the pipeline has a `reducer`, apply `reducer.transform` after the scaler.
- Fit `PCA` on standardized data, or use `Pipeline.fit(features:labels:componentCount:k:)`, which standardizes first. Read `explainedVarianceRatios` to choose `componentCount`.
- From 1.6.0, `KNearestNeighbors` breaks vote ties toward the nearest neighbor's label. Earlier versions could resolve ties differently from run to run.
- `KNearestNeighborsRegressor` (1.8.0) averages the targets of the `k` nearest samples, so it never predicts outside the range of its training targets; say so when the user wants to extrapolate. Like the classifier, it is distance-based, so standardize features that use different units with a `StandardScaler` fitted on the training rows. It has no `Pipeline` overload. `k` must not exceed the number of training rows.
- For a model fit with `intercept: false`, `equation()` is correct from 1.7.0 on (`hasIntercept` tells the renderer). `LogisticRegression.equation(form:)` (1.7.0) prints the log-odds form by default; pass `.probability` for the sigmoid form.

## Splitting and randomness

- When a random or splitting API exposes `seed: UInt64` or a `using:` generator, supply one explicitly; most have no default seed. The array generators (`random`, `randomNormal`, `randomExponential`, `randomBinomial`) also have unseeded overloads, so pick the `using: &rng` overload with a `SeededRandomNumberGenerator` when results must be reproducible. Some APIs take no seed: `KMeans.bestFit` seeds its attempts `0..<attempts` internally, so it is deterministic, and `oversample(labels:)` is not reproducible at all; say so when reproducibility matters.
- For paired features and labels, use `features.stratifiedSplit(labels:testRatio:seed:)`, which returns `trainFeatures`, `testFeatures`, `trainLabels`, and `testLabels` and keeps class balance. Calling `trainTestSplit(testRatio:seed:)` separately on two equal-length arrays with the same seed also produces aligned splits.
- For cross-validation, `kFoldIndices(k:seed:)` returns index folds; index into both arrays with them.
- When several rows come from one subject (a user, a participant, a patient), use `groupedKFoldIndices(groups:k:seed:)` (1.8.0) so a subject's rows never sit in both the training and validation folds. Ordinary k-fold overstates accuracy on such data. Fit scalers and models inside each training fold.

## Evaluation

- Metrics are methods on the predictions: `predictions.confusionMatrix(actual: testLabels)`, `predictions.classificationReport(actual:)`, `fitted.rSquared(actual:)`, `fitted.rootMeanSquaredError(actual:)`.
- `LinearRegression.summary(features:targets:)` (from 1.2.0) gives standard errors, p-values, and confidence intervals. It throws.
- Score probabilities, not labels, with `rocCurve(actual:)`, `rocAUC(actual:)`, and `logLoss(actual:)` (1.8.0): call them on `predictProbabilities` output. The label `1` is positive unless `positiveLabel:` says otherwise. `ROCCurve` is a `Sequence` of points, ready for a Swift Charts line mark. Report AUC and log loss together.

## Hypothesis tests (1.8.0)

- Tests are methods on the data: `sample.tTest(against: 240.0)`, `a.welchTTest(against: b)`, `after.pairedTTest(against: before)`, `x.correlationTest(with: y)`, `[groupA, groupB, groupC].oneWayANOVA()`, `clicks.proportionTest(against: 0.5)` on `[Bool]`, `counts.chiSquaredTest()` on `[Int]`, and `table.chiSquaredTest()` or `table.fisherExactTest()` on a `ContingencyTable`. There is no `TTest` type or `stats.ttest` function.
- Independent groups take `welchTTest(against:)`, which does not assume equal variances; matched measurements of the same subjects take `pairedTTest(against:)`. Do not swap them. For a two-sample or paired test, `alternative: .greater` asks whether the receiver's mean is larger than the argument's. Choose the direction before looking at the data.
- `pairedPermutationTest(against:alternative:iterations:seed:)` needs an explicit `seed`. Use it when paired differences may not be normal and the order of the two conditions was randomized per subject.
- For small expected counts (below about five in a cell), use `fisherExactTest()` on a 2×2 table instead of `chiSquaredTest()`. Neither chi-squared test applies a continuity correction, so results can differ slightly from tools that do.
- Report the size of an effect beside the p-value: `confidenceInterval(level:)` or `pairedConfidenceInterval(against:level:)` for a mean, `cohensD(against:)`, `pairedCohensD(against:)`, or `cohensD(againstMean:)` for a standardized difference, and `omegaSquared()` after `oneWayANOVA()`. `omegaSquared()` can be negative, which reads as no detectable effect; do not clamp it.
- When the code runs many tests, adjust the p-values with `pValues.adjustedPValues(method: .holm)` (any false discovery is costly) or `.benjaminiHochberg` (many tests, some false discoveries acceptable). The adjusted array keeps the input order.
- Read `pValue`, or call `rejectsNullHypothesis(at: 0.05)`, which is true only when `pValue` is strictly below the level. `print(result)` gives a one-line summary.
- On Quiver 1.7.0 or earlier these APIs do not exist. Tell the user, and offer to upgrade or to compute the statistic by hand with `Distributions.t.cdf(x:df:)` and `Distributions.chiSquared.cdf(x:df:)`; do not invent a test method.

## Linear algebra

- `solve(_:)` requires a square matrix and returns `nil` otherwise. For an overdetermined or rank-deficient system, use `leastSquares(_:tolerance:)` (1.8.0), which returns a `LeastSquaresSolution` with `solution`, `rank`, `residualSumOfSquares`, and `isRankDeficient`; when columns are dependent, `solution` is the shortest of many equally good answers.
- `singularValueDecomposed()` (1.8.0) works on any rectangular matrix and stores singular vectors as rows: `leftSingularVectors[k]` and `rightSingularVectors[k]` pair with `singularValues[k]`. Check `converged` before trusting the result. Use `rank(tolerance:)` and `reconstructed(rank:)` for low-rank work; for a symmetric matrix's eigenvalues, `eigenDecomposed()` is still the call.
- From 1.7.0, `luDecomposed()`, `determinant`, `logDeterminant`, and `inverted()` judge singularity relative to the matrix's largest entry, so a matrix with large entries can now throw `MatrixError.singular` where 1.6.0 accepted it.

## Names that changed or are often guessed wrong

- `standardDeviation()`, not `std()` (removed in 1.2.0). Since 1.2.0, `standardDeviation()` and `variance()` default to the sample convention, `ddof: 1`; use `ddof: 0` for the population value.
- `argMin()` and `argMax()` are the current names. `indexOfMinimum` and `indexOfMaximum` do not exist, whatever the 1.1.0 release notes say.
- `quartiles()` returns a `Quartiles` struct (from 1.2.0) with `min`, `q1`, `median`, `q3`, `max`, and `iqr`. There is no `interquartileRange` field.
- `topIndices(k:)` results carry a `rank` field from 1.0.1, so destructure by name, not by position.
- `DistanceMetric` gained cases in 1.6.0 and `MatrixError` gained `.notSymmetric`. Write `switch` statements over Quiver enums with a `default` or `@unknown default` branch. In review, flag a plain `default` that would silently absorb the new metrics. `HypothesisTest.Kind` (1.8.0) is documented to gain cases, so a `switch` over it always needs a `default`.
- From 1.7.0, `Panel` is a `Sequence` of `Panel.Row`: `for row in panel { row[column: "pace"] }` works, and the standard `filter` returns `[Panel.Row]`. Use `filtered(where:)` to get a `Panel` back.

## Persistence

- Models, scalers, pipelines, and result types are `Codable` and `Equatable`. Save with `JSONEncoder().encode(model)` and load with `JSONDecoder().decode(LinearRegression.self, from: data)`. Do not hand-write coefficient serialization.
- `EmbeddingIndex` is not itself `Codable`, because it holds an embedder. Encode `index.snapshot`, then rebuild with `EmbeddingIndex(snapshot, embedder: embedder)`.

## Retrieval (RAG)

- `Chunker` and `Embedder` are protocols, and Quiver ships no concrete chunker or embedder. Write a small conforming struct. A chunker splits the text and hands the pieces to `asChunks()`, which trims, drops empty pieces, and numbers them. An embedder returns `[Double]?`: `nil` when the text cannot be embedded.
- In an app, an embedder usually wraps Apple's NaturalLanguage framework. Quiver itself has no NaturalLanguage dependency, so the conformer lives in the app.
- Use `EmbeddingIndex<Label>` as the vector store, where `Label` is any `Codable & Equatable` payload the app defines. `retrieve(_:k:)` returns a `RetrievalResult`. Check `isAboveGate(floor:outlierZ:)` before trusting the top hit, so a query the corpus does not cover isn't answered from noise.

## True Effort Score

- Hold `TrueEffortScore` in a `var`; `record`, `pause`, `resume`, `finalize`, and `discardRun` are mutating. `TrueEffortScore()` starts a new runner and does not throw. `TrueEffortScore(history:labeledSamples:labels:)` seeds from saved runs and throws `TESError`.
- Call `record(heartRate:pace:cadence:grade:verticalOscillation:altitude:at:)` once per sensor sample with an absolute `Date`. Quiver derives the time deltas; do not track them yourself. Units: bpm, min/km, steps/min, grade in percent (negative is downhill), vertical oscillation in cm, altitude in meters. Set `hrTrust:` below `1.0` when the heart-rate reading is doubtful.
- Set `location = .indoor` before the first sample of a treadmill run. Indoor runs are scored but not folded into history.
- `finalize()` returns `nil` when active time (`timerTime`) is under 60 seconds, and the run is discarded. Always unwrap its result.
- On a first run, `baseline`, `TESResult.meanResidual`, and `TESResult.expectedHeartRate` are `nil`. Treat `baseline == nil` as the cold-start state.
- Present `adjusted` together with `meanResidual` and the session terms; do not reduce a run to one number. Quiver has no readiness or recovery-advice API. Readiness is something an app presents from these results, so do not invent a Quiver call for it.
- Persist the runner by encoding the whole `TrueEffortScore` (it is `Codable`) or its `history: [Workout]`. The classifier is frozen after seeding; never refit it on its own predictions.
- `k` must not exceed `TrueEffortScore.anchorSamples.count`.
