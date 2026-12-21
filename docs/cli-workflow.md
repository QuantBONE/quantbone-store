# openmodels CLI workflow: QuantBONE collagen models

A full run of the `openmodels` command line against the published store `gh:QuantBONE/quantbone-store`, recorded on 2026-12-21. Every command below was run as shown and its output is reproduced verbatim, except that chemotools' notices about its optional plotting modules are removed and very long outputs are trimmed (marked `...`). Local paths are shortened to `.`.

The run starts from an empty openmodels-hub home (`OPENMODELS_HUB_HOME`), so no store is configured and nothing is cached at the start: the first pull of each file is a real download from GitHub, and later pulls of the same file are served from the cache (`[cached]`) after the same checks.

The collagen pipelines contain chemotools steps, so commands that load a model take `--estimators chemotools.utils.discovery:all_estimators`.

**Contents:** [1. Environment](#1-environment) · [2. Add and search the store](#2-add-and-search-the-store) · [3. Pull models](#3-pull-models) · [4. Inspect and verify](#4-inspect-and-verify) · [5. Predict](#5-predict) · [6. Guardrails](#6-guardrails) · [7. Publisher check](#7-publisher-check) · [8. Clean up](#8-clean-up) · [Summary](#summary)

## 1. Environment

```console
$ openmodels --version
openmodels 0.4.1
```
Exit code **0**

```console
$ python -c "import openmodels_hub, sklearn, chemotools, numpy; from importlib.metadata import version as v; print('openmodels-hub', v('openmodels-hub')); print('scikit-learn', sklearn.__version__); print('chemotools', v('chemotools')); print('numpy', numpy.__version__)"
openmodels-hub 0.1.0
scikit-learn 1.9.1
chemotools 0.5.0
numpy 2.4.6
```
Exit code **0**

## 2. Add and search the store

```console
$ openmodels store list
No stores yet: `openmodels store add gh:owner/repo` adds one.
```
Exit code **0**

A fresh home: no stores yet.

```console
$ openmodels store add gh:QuantBONE/quantbone-store
Added github.com/QuantBONE/quantbone-store as 'quantbone-store': 2 models, published by QuantBONE (https://github.com/QuantBONE).
```
Exit code **0**

```console
$ openmodels store list
ALIAS            LOCATION                              REF  MODELS  OWNER
quantbone-store  github.com/QuantBONE/quantbone-store  -    2       QuantBONE (https://github.com/QuantBONE)
```
Exit code **0**

```console
$ openmodels search collagen
MODEL                                                    VERSION  TASK        DESCRIPTION
github.com/QuantBONE/quantbone-store/collagen-plsr-2045  1.0.1    regression  Collagen yield (%) from NIR reflectance of bone, 350-2500 nm at 1 nm (2151 inputs). log(1/R), Savitzky-Golay 2nd derivative (w31, p3), 2030-2060 nm, PLSR 1 LV. Fit on 100 reference samples; validation (n=40) R2 0.876, RMSE 1.78%. Ryder et al. 2026, J. Archaeol. Sci. 185, 106448
github.com/QuantBONE/quantbone-store/collagen-rf-2045    1.1.0    regression  Collagen yield (%) from NIR reflectance of bone, 350-2500 nm at 1 nm (2151 inputs). log(1/R), Savitzky-Golay 2nd derivative (w31, p3), 2030-2060 nm, Random Forest (500 trees). Fit on all 140 reference samples; LOO-CV R2 0.894, RMSE 1.54%. Ryder et al. 2026, J. Archaeol. Sci. 185, 106448
```
Exit code **0**

```console
$ openmodels search --task regression --store quantbone-store
MODEL                                                    VERSION  TASK        DESCRIPTION
github.com/QuantBONE/quantbone-store/collagen-plsr-2045  1.0.1    regression  Collagen yield (%) from NIR reflectance of bone, 350-2500 nm at 1 nm (2151 inputs). log(1/R), Savitzky-Golay 2nd derivative (w31, p3), 2030-2060 nm, PLSR 1 LV. Fit on 100 reference samples; validation (n=40) R2 0.876, RMSE 1.78%. Ryder et al. 2026, J. Archaeol. Sci. 185, 106448
github.com/QuantBONE/quantbone-store/collagen-rf-2045    1.1.0    regression  Collagen yield (%) from NIR reflectance of bone, 350-2500 nm at 1 nm (2151 inputs). log(1/R), Savitzky-Golay 2nd derivative (w31, p3), 2030-2060 nm, Random Forest (500 trees). Fit on all 140 reference samples; LOO-CV R2 0.894, RMSE 1.54%. Ryder et al. 2026, J. Archaeol. Sci. 185, 106448
```
Exit code **0**

## 3. Pull models

Without a selector `pull` takes the `latest` tag. Each file is checked (size, fingerprint, inspect) against the catalog before anything is built, then loaded to rerun its verification rows.

```console
$ openmodels pull gh:QuantBONE/quantbone-store/collagen-plsr-2045 --estimators chemotools.utils.discovery:all_estimators
From github.com/QuantBONE/quantbone-store, published by QuantBONE (https://github.com/QuantBONE)
github.com/QuantBONE/quantbone-store/collagen-plsr-2045@1.0.1 (sha256:a29cde2d9704...) -> collagen-plsr-2045-1.0.1.json
Verified: the model reproduces its 3 stored rows (predict, transform).
```
Exit code **0**

```console
$ openmodels pull gh:QuantBONE/quantbone-store/collagen-rf-2045 --estimators chemotools.utils.discovery:all_estimators
From github.com/QuantBONE/quantbone-store, published by QuantBONE (https://github.com/QuantBONE)
github.com/QuantBONE/quantbone-store/collagen-rf-2045@1.1.0 (sha256:8c318b351c45...) -> collagen-rf-2045-1.1.0.json
Verified: the model reproduces its 3 stored rows (predict).
```
Exit code **0**

```console
$ openmodels pull gh:QuantBONE/quantbone-store/collagen-plsr-2045@1.0.0 --estimators chemotools.utils.discovery:all_estimators
From github.com/QuantBONE/quantbone-store, published by QuantBONE (https://github.com/QuantBONE)
github.com/QuantBONE/quantbone-store/collagen-plsr-2045@1.0.0 (sha256:e1b61a50184e...) -> collagen-plsr-2045-1.0.0.json
Verified: the model reproduces its 3 stored rows (predict).
```
Exit code **0**

An earlier version, by number.

```console
$ openmodels pull gh:QuantBONE/quantbone-store/collagen-rf-2045@sha256:8c318b351c45c493b16685408e5a63b582a0f0f60141f610ed18a0a4dfdeb56d -o rf-pinned.json --estimators chemotools.utils.discovery:all_estimators
From github.com/QuantBONE/quantbone-store, published by QuantBONE (https://github.com/QuantBONE)
github.com/QuantBONE/quantbone-store/collagen-rf-2045@1.1.0 (sha256:8c318b351c45...) -> rf-pinned.json [cached]
Verified: the model reproduces its 3 stored rows (predict).
```
Exit code **0**

Pinned by content fingerprint: the file is accepted only if its bytes hash to this value.

```console
$ openmodels pull collagen-plsr-2045:latest --store quantbone-store -o plsr-alias.json --estimators chemotools.utils.discovery:all_estimators
From github.com/QuantBONE/quantbone-store, published by QuantBONE (https://github.com/QuantBONE)
github.com/QuantBONE/quantbone-store/collagen-plsr-2045@1.0.1 (sha256:a29cde2d9704...) -> plsr-alias.json [cached]
Verified: the model reproduces its 3 stored rows (predict, transform).
```
Exit code **0**

By store alias and tag.

```console
$ dir /b *.json
collagen-plsr-2045-1.0.0.json
collagen-plsr-2045-1.0.1.json
collagen-rf-2045-1.1.0.json
plsr-alias.json
rf-pinned.json
```
Exit code **0**

## 4. Inspect and verify

`inspect` reads the file without importing or building anything. `verify` loads the model and reruns the rows stored in the file.

```console
$ openmodels inspect collagen-plsr-2045-1.0.1.json --estimators chemotools.utils.discovery:all_estimators
openmodels model, format 4.2 (json); fingerprint a29cde2d9704 (matches)
Pipeline (sklearn) fitted
|-- steps[intensityconversion]: IntensityConversion (chemotools) fitted
|-- steps[savitzkygolay]: SavitzkyGolay (chemotools) fitted
|-- steps[rangecut]: RangeCut (chemotools) fitted
`-- steps[plsregression]: PLSRegression (sklearn) fitted
Input: 2151 features; 350 ... 2500
Output: regression; predict, transform
Verification: 3 rows; predict, transform (not run here: openmodels.verify)
Packages: chemotools 0.5.0, sklearn 1.9.1
Size: 101.3 KB; largest: RangeCut.x_axis 10.1 KB, PLSRegression.x_scores_ 2.5 KB, PLSRegression.y_scores_ 2.5 KB, PLSRegression._x_mean 721 B, PLSRegression.x_loadings_ 680 B
Problems: none found
```
Exit code **0**

```console
$ openmodels inspect collagen-rf-2045-1.1.0.json --estimators chemotools.utils.discovery:all_estimators
openmodels model, format 4.2 (json); fingerprint 8c318b351c45 (matches)
Pipeline (sklearn) fitted
|-- steps[intensityconversion]: IntensityConversion (chemotools) fitted
|-- steps[savitzkygolay]: SavitzkyGolay (chemotools) fitted
|-- steps[rangecut]: RangeCut (chemotools) fitted
`-- steps[randomforestregressor]: RandomForestRegressor (sklearn) fitted
    |-- estimator_: DecisionTreeRegressor (sklearn)
    `-- estimators_: 500 x DecisionTreeRegressor (sklearn) fitted
Input: 2151 features; 350 ... 2500
Output: regression; predict
Verification: 3 rows; predict (not run here: openmodels.verify)
Packages: chemotools 0.5.0, sklearn 1.9.1
Size: 5.7 MB; largest: 500 x DecisionTreeRegressor.tree_ 5.2 MB, RangeCut.x_axis 10.1 KB, RangeCut.wavenumbers_ 156 B, RangeCut.x_axis_ 156 B
Problems: none found
```
Exit code **0**

```console
$ openmodels fingerprint collagen-plsr-2045-1.0.1.json
a29cde2d9704570d9dad6d03c675c37c17a7d27fd615424a4423bb8458de7ca5
```
Exit code **0**

```console
$ openmodels fingerprint collagen-rf-2045-1.1.0.json
8c318b351c45c493b16685408e5a63b582a0f0f60141f610ed18a0a4dfdeb56d
```
Exit code **0**

```console
$ openmodels signature collagen-plsr-2045-1.0.1.json
{
  "fitted": true,
  "inputs": {
    "n_features": 2151,
    "feature_names": [
      "350",
      "351",
      "352",
... (2144 lines omitted) ...
      "2497",
      "2498",
      "2499",
      "2500"
    ]
  },
  "outputs": {
    "task": "regression",
    "methods": [
      "predict",
      "transform"
    ]
  }
}
```
Exit code **0**

The 2151 input names (350 to 2500 nm) are trimmed here.

```console
$ openmodels verify --require collagen-plsr-2045-1.0.1.json --estimators chemotools.utils.discovery:all_estimators
Verified 3 rows (rtol 1e-07):
  predict: ok (max difference 0)
  transform: ok (max difference 0)
```
Exit code **0**

```console
$ openmodels verify --require collagen-rf-2045-1.1.0.json --estimators chemotools.utils.discovery:all_estimators
Verified 3 rows (rtol 1e-07):
  predict: ok (max difference 0)
```
Exit code **0**

## 5. Predict

Test data: the supplementary dataset of Ryder et al. (2026), 140 reference samples and 36 Zafarraya samples, 350–2500 nm reflectance. The pipelines take reflectance and need it above zero, so the spectra are clipped at 1e-6 first, as in the paper's notebook. This prepares the input files:

```python
import pandas as pd
df = pd.read_csv("mmc2.csv")
meta = ["Unnamed: 0", "Country of Origin", "Extraction Technique", "Collagen Yield (%)"]
wl = [c for c in df.columns if c not in meta]
spectra = pd.concat([df["Unnamed: 0"].rename("sample"), df[wl].clip(lower=1e-6)], axis=1)
ref = df["Unnamed: 0"].str.startswith("Reference")
spectra[ref].to_csv("reference.csv", index=False)
spectra[~ref].to_csv("zafarraya.csv", index=False)
df[["Unnamed: 0", "Collagen Yield (%)"]].set_axis(["sample", "measured"], axis=1).to_csv("measured.csv", index=False)
pd.concat([df["Unnamed: 0"].rename("sample"), df[wl]], axis=1)[ref].to_csv("reference_raw.csv", index=False)
print(f"reference.csv: {ref.sum()} rows, zafarraya.csv: {(~ref).sum()} rows, {len(wl)} wavelengths ({wl[0]}-{wl[-1]} nm)")
```

```console
$ python prepare_data.py
reference.csv: 140 rows, zafarraya.csv: 36 rows, 2151 wavelengths (350-2500 nm)
```
Exit code **0**

```console
$ openmodels predict collagen-plsr-2045-1.0.1.json reference.csv --id-column sample --estimators chemotools.utils.discovery:all_estimators
sample,prediction
Reference Sample 1,-0.5391277948761246
Reference Sample 2 ,-0.40543838876232297
Reference Sample 3,-0.6881853385489007
Reference Sample 4,-0.1974069869060795
Reference Sample 5,-0.6058544427483543
Reference Sample 6,-0.1280037282632316
... (134 lines omitted) ...
```
Exit code **0**

Results go to stdout as CSV (first rows shown). With `-o` they go to a file:

```console
$ openmodels predict collagen-plsr-2045-1.0.1.json reference.csv --id-column sample -o plsr_reference.csv --estimators chemotools.utils.discovery:all_estimators
predicted 140 rows with predict: plsr_reference.csv
```
Exit code **0**

```console
$ openmodels predict collagen-rf-2045-1.1.0.json reference.csv --id-column sample -o rf_reference.csv --estimators chemotools.utils.discovery:all_estimators
predicted 140 rows with predict: rf_reference.csv
```
Exit code **0**

```console
$ openmodels predict collagen-plsr-2045-1.0.1.json zafarraya.csv --id-column sample -o plsr_zafarraya.csv --estimators chemotools.utils.discovery:all_estimators
predicted 36 rows with predict: plsr_zafarraya.csv
```
Exit code **0**

```console
$ openmodels predict collagen-rf-2045-1.1.0.json zafarraya.csv --id-column sample -o rf_zafarraya.csv --estimators chemotools.utils.discovery:all_estimators
predicted 36 rows with predict: rf_zafarraya.csv
```
Exit code **0**

```console
$ openmodels predict collagen-plsr-2045-1.0.1.json reference.csv --id-column sample --method transform --estimators chemotools.utils.discovery:all_estimators
sample,plsregression0
Reference Sample 1,0.000311020981356023
Reference Sample 2 ,0.0003026944942116733
Reference Sample 3,0.0003203046318503879
Reference Sample 4,0.0002897378146696714
... (136 lines omitted) ...
```
Exit code **0**

`transform` returns the PLS score (1 latent variable). Fixed in 1.0.1; see section 6.

```console
$ openmodels predict collagen-plsr-2045-1.0.1.json - --estimators chemotools.utils.discovery:all_estimators
prediction
-0.5391277948761246
-0.40543838876232297
```
Exit code **0**

CSV on stdin (header + 2 spectra, without the sample column).

Scoring the CLI outputs against the measured collagen yield:

```python
import pandas as pd
from sklearn.metrics import r2_score, root_mean_squared_error
y = pd.read_csv("measured.csv").set_index("sample")["measured"]
for model in ("plsr", "rf"):
    for data in ("reference", "zafarraya"):
        p = pd.read_csv(f"{model}_{data}.csv").set_index("sample")["prediction"]
        t = y.loc[p.index]
        print(f"{model:4} {data:9} n={len(p):3}  R2={r2_score(t, p):7.3f}  RMSE={root_mean_squared_error(t, p):.3f}")
```

```console
$ python score.py
plsr reference n=140  R2=  0.886  RMSE=1.598
plsr zafarraya n= 36  R2= -1.637  RMSE=2.831
rf   reference n=140  R2=  0.986  RMSE=0.558
rf   zafarraya n= 36  R2= -2.267  RMSE=3.151
```
Exit code **0**

How to read these: the PLSR was trained on 100 of the 140 reference samples, so its reference score mixes training and held-out rows (its held-out validation, n=40, is R² 0.876, RMSE 1.78%). The RF was trained on all 140, so its reference score is a training fit; its leave-one-out estimate is R² 0.894, RMSE 1.54%. The Zafarraya samples are an external site, some treated with PVA consolidant, and here they are unfiltered (the paper's notebook first removes outliers by Hotelling T²); both models do much worse on them.

## 6. Guardrails

Commands that should fail, and do, with a clear message and a non-zero exit code.

```console
$ openmodels pull gh:QuantBONE/quantbone-store/collagen-plsr-2045 -o no-estimators.json
openmodels pull: github.com/QuantBONE/quantbone-store/collagen-plsr-2045@1.0.1: refused before loading: chemotools.IntensityConversion is not registered; 'chemotools' declares no openmodels plugin, so pass it via custom_estimators; chemotools.SavitzkyGolay is not registered; 'chemotools' declares no openmodels plugin, so pass it via custom_estimators; chemotools.RangeCut is not registered; 'chemotools' declares no openmodels plugin, so pass it via custom_estimators
```
Exit code **1** (expected)

Without `--estimators` the chemotools steps aren't registered: refused before loading.

```console
$ openmodels pull gh:QuantBONE/quantbone-store/collagen-plsr-2045@9.9.9 --estimators chemotools.utils.discovery:all_estimators
openmodels pull: github.com/QuantBONE/quantbone-store/collagen-plsr-2045: no version '9.9.9' (versions: 1.0.1, 1.0.0)
```
Exit code **1** (expected)

```console
$ openmodels pull gh:QuantBONE/quantbone-store/collagen-plsr-2045 --estimators chemotools.utils.discovery:all_estimators
openmodels pull: collagen-plsr-2045-1.0.1.json exists; pass --force to overwrite it
From github.com/QuantBONE/quantbone-store, published by QuantBONE (https://github.com/QuantBONE)
```
Exit code **1** (expected)

The file from section 3 is already there.

```console
$ openmodels predict collagen-plsr-2045-1.0.1.json reference.csv --estimators chemotools.utils.discovery:all_estimators
the data doesn't fit the model:
  - X has 2152 features, the model expects 2151
  - unexpected columns: 'sample'
  - columns are different from position 0: 'sample', the model expects '350'
(--no-check skips this check)
```
Exit code **1** (expected)

The `sample` column is read as a feature unless `--id-column` names it.

```console
$ openmodels predict collagen-plsr-2045-1.0.1.json shifted.csv --id-column sample --estimators chemotools.utils.discovery:all_estimators
the data doesn't fit the model:
  - the axis is shifted by +1: 351 to 2501 (2151 points), the model expects 350 to 2500 (2151 points)
(--no-check skips this check)
```
Exit code **1** (expected)

`shifted.csv`: the same spectra labelled 351–2501 nm. The signature check spots the 1 nm shift.

```console
$ openmodels predict collagen-plsr-2045-1.0.1.json reference.csv --id-column sample --method predict_proba --estimators chemotools.utils.discovery:all_estimators
openmodels predict: Pipeline has no usable method 'predict_proba' (available: predict, transform)
```
Exit code **2** (expected)

```console
$ openmodels predict collagen-plsr-2045-1.0.1.json reference_raw.csv --id-column sample -o raw.csv --estimators chemotools.utils.discovery:all_estimators
warning: Reflectance values <= 0 found at indices [[136, 0], [136, 1], [136, 3], [136, 4], [136, 6], [136, 7], [136, 8], [136, 9], [136, 10], [136, 11], [136, 15], [136, 16], [136, 23], [136, 24], [136, 29]]. These will produce inf or nan in the output.
warning: invalid value encountered in log10
openmodels predict: ValueError: predict failed on the data: ValueError: Input X contains NaN.
SavitzkyGolay does not accept missing values encoded as NaN natively. For supervised learning, you might want to consider sklearn.ensemble.HistGradientBoostingClassifier and Regressor which accept missing values encoded as NaNs natively. Alternatively, it is possible to preprocess the data, for instance by using an imputer transformer in a pipeline or drop samples with missing values. See https://scikit-learn.org/stable/modules/impute.html You can find a list of all estimators that handle NaN values at the following page: https://scikit-learn.org/stable/modules/impute.html#estimators-that-handle-nan-values
```
Exit code **1** (expected)

Unclipped data: Reference Sample 137 has reflectance ≤ 0, and log(1/R) fails. Clip the spectra first.

```console
$ openmodels predict collagen-plsr-2045-1.0.0.json reference.csv --id-column sample --method transform --estimators chemotools.utils.discovery:all_estimators
openmodels predict: ValueError: transform failed on the data: AttributeError: 'PLSRegression' object has no attribute '_x_std'
```
Exit code **1** (expected)

Why 1.0.1 exists: 1.0.0 was converted from a file written by openmodels 0.1.0a21, which didn't save `_x_std`, `_y_mean` or `_y_std`, so `transform` fails. 1.0.1 is a refit and verifies `transform`.

## 7. Publisher check

A fresh clone of the published repository, checked the way a store owner would: the catalog must match `store.toml` and the model files, and every model must reproduce its verification rows.

```console
$ git clone --quiet --depth 1 https://github.com/QuantBONE/quantbone-store.git store-clone
```
Exit code **0**

```console
$ openmodels store index store-clone --check --verify --estimators chemotools.utils.discovery:all_estimators
note: models/collagen-plsr-2045/1.0.0/model.json: embeds 3 verification rows; anyone who can read the store can read them
note: models/collagen-plsr-2045/1.0.1/model.json: embeds 3 verification rows; anyone who can read the store can read them
note: models/collagen-rf-2045/1.0.0/model.json: embeds 3 verification rows; anyone who can read the store can read them
note: models/collagen-rf-2045/1.1.0/model.json: embeds 3 verification rows; anyone who can read the store can read them
openmodels-store.json is up to date (2 models, 4 versions).
```
Exit code **0**

## 8. Clean up

```console
$ openmodels store remove quantbone-store
Removed github.com/QuantBONE/quantbone-store.
```
Exit code **0**

## Summary

| # | Section | Command | Exit | Result |
|---|---|---|---|---|
| 1 | Environment | `openmodels --version` | 0 | pass |
| 2 | Environment | `python -c "import openmodels_hub, sklearn, chemotools, numpy; from importlib.metadata import version as v; ...` | 0 | pass |
| 3 | Add and search the store | `openmodels store list` | 0 | pass |
| 4 | Add and search the store | `openmodels store add gh:QuantBONE/quantbone-store` | 0 | pass |
| 5 | Add and search the store | `openmodels store list` | 0 | pass |
| 6 | Add and search the store | `openmodels search collagen` | 0 | pass |
| 7 | Add and search the store | `openmodels search --task regression --store quantbone-store` | 0 | pass |
| 8 | Pull models | `openmodels pull gh:QuantBONE/quantbone-store/collagen-plsr-2045` | 0 | pass |
| 9 | Pull models | `openmodels pull gh:QuantBONE/quantbone-store/collagen-rf-2045` | 0 | pass |
| 10 | Pull models | `openmodels pull gh:QuantBONE/quantbone-store/collagen-plsr-2045@1.0.0` | 0 | pass |
| 11 | Pull models | `openmodels pull gh:QuantBONE/quantbone-store/collagen-rf-2045@sha256:8c318b351c45c493b16685408e5a63b582a0f0...` | 0 | pass |
| 12 | Pull models | `openmodels pull collagen-plsr-2045:latest --store quantbone-store -o plsr-alias.json` | 0 | pass |
| 13 | Pull models | `dir /b *.json` | 0 | pass |
| 14 | Inspect and verify | `openmodels inspect collagen-plsr-2045-1.0.1.json` | 0 | pass |
| 15 | Inspect and verify | `openmodels inspect collagen-rf-2045-1.1.0.json` | 0 | pass |
| 16 | Inspect and verify | `openmodels fingerprint collagen-plsr-2045-1.0.1.json` | 0 | pass |
| 17 | Inspect and verify | `openmodels fingerprint collagen-rf-2045-1.1.0.json` | 0 | pass |
| 18 | Inspect and verify | `openmodels signature collagen-plsr-2045-1.0.1.json` | 0 | pass |
| 19 | Inspect and verify | `openmodels verify --require collagen-plsr-2045-1.0.1.json` | 0 | pass |
| 20 | Inspect and verify | `openmodels verify --require collagen-rf-2045-1.1.0.json` | 0 | pass |
| 21 | Predict | `python prepare_data.py` | 0 | pass |
| 22 | Predict | `openmodels predict collagen-plsr-2045-1.0.1.json reference.csv --id-column sample` | 0 | pass |
| 23 | Predict | `openmodels predict collagen-plsr-2045-1.0.1.json reference.csv --id-column sample -o plsr_reference.csv` | 0 | pass |
| 24 | Predict | `openmodels predict collagen-rf-2045-1.1.0.json reference.csv --id-column sample -o rf_reference.csv` | 0 | pass |
| 25 | Predict | `openmodels predict collagen-plsr-2045-1.0.1.json zafarraya.csv --id-column sample -o plsr_zafarraya.csv` | 0 | pass |
| 26 | Predict | `openmodels predict collagen-rf-2045-1.1.0.json zafarraya.csv --id-column sample -o rf_zafarraya.csv` | 0 | pass |
| 27 | Predict | `openmodels predict collagen-plsr-2045-1.0.1.json reference.csv --id-column sample --method transform` | 0 | pass |
| 28 | Predict | `openmodels predict collagen-plsr-2045-1.0.1.json -` | 0 | pass |
| 29 | Predict | `python score.py` | 0 | pass |
| 30 | Guardrails | `openmodels pull gh:QuantBONE/quantbone-store/collagen-plsr-2045 -o no-estimators.json` | 1 | refused as expected |
| 31 | Guardrails | `openmodels pull gh:QuantBONE/quantbone-store/collagen-plsr-2045@9.9.9` | 1 | refused as expected |
| 32 | Guardrails | `openmodels pull gh:QuantBONE/quantbone-store/collagen-plsr-2045` | 1 | refused as expected |
| 33 | Guardrails | `openmodels predict collagen-plsr-2045-1.0.1.json reference.csv` | 1 | refused as expected |
| 34 | Guardrails | `openmodels predict collagen-plsr-2045-1.0.1.json shifted.csv --id-column sample` | 1 | refused as expected |
| 35 | Guardrails | `openmodels predict collagen-plsr-2045-1.0.1.json reference.csv --id-column sample --method predict_proba` | 2 | refused as expected |
| 36 | Guardrails | `openmodels predict collagen-plsr-2045-1.0.1.json reference_raw.csv --id-column sample -o raw.csv` | 1 | refused as expected |
| 37 | Guardrails | `openmodels predict collagen-plsr-2045-1.0.0.json reference.csv --id-column sample --method transform` | 1 | refused as expected |
| 38 | Publisher check | `git clone --quiet --depth 1 https://github.com/QuantBONE/quantbone-store.git store-clone` | 0 | pass |
| 39 | Publisher check | `openmodels store index store-clone --check --verify` | 0 | pass |
| 40 | Clean up | `openmodels store remove quantbone-store` | 0 | pass |

**40 commands, 0 unexpected result(s).**
