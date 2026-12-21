# <img src="logoOpenmodels_store.svg" alt="" width="96" align="top" />&nbsp;&nbsp;&nbsp;QuantBONE model store

NIR models that predict collagen yield (%) in archaeological bone, published as an
[openmodels](https://github.com/openmodels-dev/openmodels) model store. The files hold no code, so a model from
this store is read as data and can't run anything when you load it.

The models come from [NIR-Collagen-Prediction](https://github.com/Gnpd/NIR-Collagen-Prediction), a reproduction
of the workflow in:

> Ryder, C. et al. (2026). *Refining near-infrared spectroscopy for collagen quantification: A new predictive
> model for archaeological bone.* **Journal of Archaeological Science**, 185, 106448.

## Models

| Model | Pipeline | Trained on | Performance |
|---|---|---|---|
| `collagen-plsr-2045` | log(1/R) → Savitzky-Golay 2nd deriv. (w31, p3) → 2030–2060 nm → PLSR, 1 LV | 100 reference samples | validation (n=40): R² 0.876, RMSE 1.78% |
| `collagen-rf-2045` | log(1/R) → Savitzky-Golay 2nd deriv. (w31, p3) → 2030–2060 nm → Random Forest, 500 trees | all 140 reference samples | LOO-CV: R² 0.894, RMSE 1.54% |

**Input:** raw reflectance, 350–2500 nm at 1 nm steps (2151 values per spectrum). Each pipeline converts it to
pseudo-absorbance itself. Clip values to be above zero first, for example `np.clip(R, 1e-6, None)`.
**Output:** collagen yield in %.

### Versions

| Model | Version | Notes |
|---|---|---|
| `collagen-plsr-2045` | **1.0.1** (latest) | Refit with scikit-learn 1.9.1 and openmodels 0.4.1. Same model as 1.0.0 (predictions agree to 2e-11), now complete: `transform` works and is verified. |
| | 1.0.0 | Converted from the notebook's original file. `predict` only: that file lacked the scaling attributes `transform` needs. |
| `collagen-rf-2045` | **1.1.0** (latest) | Refit with scikit-learn 1.9.1 and openmodels 0.4.1, same recipe and seed. Its trees differ slightly from 1.0.0 (predictions within 0.1 percentage points). LOO-CV R² 0.894, RMSE 1.54%. |
| | 1.0.0 | Converted from the notebook's original file (trained with scikit-learn 1.7.1). |

The 2030–2060 nm window targets the 2045 nm collagen band and avoids the PVA consolidant bands at 2135, 2250 and
2296 nm.

## Use a model

```bash
pip install openmodels-hub chemotools
openmodels pull gh:QuantBONE/quantbone-store/collagen-plsr-2045          # the latest version
openmodels pull gh:QuantBONE/quantbone-store/collagen-plsr-2045@1.0.0    # a given version
```

The pipelines contain chemotools steps, so register chemotools' estimators when you load a model:

```python
import numpy as np
from openmodels import SerializationManager, SklearnSerializer
from chemotools.utils.discovery import all_estimators

manager = SerializationManager(SklearnSerializer(custom_estimators=all_estimators))
model = manager.load("model.json")
collagen_pct = model.predict(np.clip(reflectance, 1e-6, None)).ravel()   # reflectance: (n, 2151)
```

A complete recorded run of the CLI against this store (adding the store, searching, pulling, inspecting,
verifying, predicting, and the checks that refuse bad input) is in [docs/cli-workflow.md](docs/cli-workflow.md).

## Layout

```text
store.toml                       # the store, and each model's description and license
openmodels-store.json            # written by `openmodels store index`; don't edit it by hand
models/
└── <model-name>/
    └── <version>/model.json     # one file per version
```

## Add a model or a version

Save it with openmodels 0.4 or later into `models/<name>/<version>/`:

```python
from openmodels import SerializationManager, SklearnSerializer
from chemotools.utils.discovery import all_estimators

SerializationManager(SklearnSerializer(custom_estimators=all_estimators)).save(
    model,
    "models/my-model/1.0.0/model.json",
    canonical=True,             # the same model always gives the same file: readable git diffs
    feature_names=wavelengths,  # the input columns, e.g. "350" ... "2500"
    verify=X_check[:3],         # rows stored in the file and rerun on load; use published data only
)
```

For a new model, add a `[models.<name>]` table to `store.toml` with a `description` and a `license`. Then
rebuild the catalog and check it:

```bash
openmodels store index --estimators chemotools.utils.discovery:all_estimators
openmodels store index --check --verify --estimators chemotools.utils.discovery:all_estimators
```

JSON, YAML and msgpack files are accepted; pickle files are refused.

## License

The models are released under [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/). If you use them, please
cite Ryder et al. (2026).
