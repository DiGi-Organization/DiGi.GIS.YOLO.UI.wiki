# Running a County

The standing order for producing Year Built predictions for one county. Scope is **one county — all of its polygon parts — per run**, which is what the runner and the tray task are built for.

This page is the operator entry point. [[Using-the-ConsoleApp]] is the reference for every option and exit code; this page says what to run, in what order, and how to know it worked.

> [!IMPORTANT]
> **This page describes the pipeline as it stands today** — the tray application shelling out to a runner it finds beside itself, and steps 1 and 4 driven by hand. [DiGi.GIS.YOLO.UI#7](https://github.com/ZiolkowskiJakub/DiGi.GIS.YOLO.UI/issues/7) is deciding how the tray app drives the runner and will exercise the tray task on a deployed host for the first time. **This page is due a full review when that issue closes.**

---

## 1. Why there is an order at all

The regressor reads **all 172 of its features from `building_data`** and never from the detections the run has just parsed. Different runs fill different parts of that table, and a feature group that is wholly absent or wholly default is *a run that has not happened* — which the scorer cannot tell apart from a sparse feature. It reads both as the type default and returns an ordinary looking year.

That is not hypothetical. Słupski was scored for 44 492 buildings with **108 of 172 features at zero**, and exited `0`.

`Query.UnpopulatedColumnNames` is the guard. A county whose detection or population group is wholly empty is now **refused**, with the run that fills it named in the message; a partially empty group is a warning. It is structural rather than a percentage on purpose — roughly 40 of the 90 detection columns are legitimately near-constant per county, and *which* 40 varies, so a percentage bound would have to be loosened until it stopped detecting anything.

| Feature group | Columns | Filled by |
|---|---:|---|
| base | 31 | *Update building data* — `General`, `Database`, `Occupancy` |
| grid cell coverage | 25 | *Update building data* — `General` |
| radial ratio | 8 | *Update building data* — `RadialRatios` |
| population | 18 | *Update building data* — `Statistical` |
| detection | 90 | **this pipeline**, pass 1 with `UpdateDetections` |
| **total** | **172** | |

---

## 2. The order

| # | Where | What | Cost |
|---|---|---|---|
| **0** | PowerShell | `CheckBuildingDataColumns.ps1 -CountyId <id> -Group` | seconds |
| **1** | Tray app → *Update building data* | `General`, `Database`, `Occupancy`, `RadialRatios`, `Statistical` | minutes to hours |
| **2** | Console app, **pass 1** | export imagery, run the detector, write the 90 detection columns | hours — dominated by inference |
| **3** | Console app, **pass 2** | score from the detections on disk, write `year_built_data` and the column | minutes |
| **4** | Tray app → *Update building data* | `PredictedYearBuilt` only — **skip when step 3 ran with `UpdatePredictedYearBuilt`** | minutes |

Steps 2 and 3 are split deliberately. A single combined pass does work — `UpdateDetections` runs before the feature read inside the same loop — but it makes the dependency incidental rather than explicit, and a detection write that half-fails then scores the county against partly-default features.

---

## 3. Step 0 — is the county ready?

```powershell
PowerShell -ExecutionPolicy Bypass -File "DiGi.Maintenance/Scripts/CheckBuildingDataColumns.ps1" -CountyId 104106 -Group
```

A prepared county (104106, m. Świnoujście) against one that has never been swept (73485, part of słupski):

```text
  base                    31 /  31   fully filled:  29        base                    31 /  31   fully filled:  29
  grid cell coverage      25 /  25   fully filled:  25        grid cell coverage      25 /  25   fully filled:  25
  detection               90 /  90   fully filled:   0        detection               90 /  90   fully filled:   0
  population              18 /  18   fully filled:  16        population              18 /  18   fully filled:   0
  radial ratio             8 /   8   fully filled:   8        radial ratio             8 /   8   fully filled:   8
              104106 — ready                                              73485 — not ready
```

> [!WARNING]
> **`detection … fully filled: 0` is normal, including on a fully prepared county.** The left column above is 104106 — 5 538 buildings scored and written — and it still reads `0`. Detection columns are sparse by nature: a building is not detected in every year, so no per-year column is full for every row. Do not read that line as "no detections".
>
> The readiness signal is the **population** row (`16/18` versus `0/18`) plus the pipeline's own refusal. The `x / y` figure on the left is *existence in the catalogue*, which is global — it is the same for every county and says nothing about this one.

Call this **sequentially**, never against several counties at once: concurrent coverage calls exhaust the connection pool and the host answers `500` on every terrain endpoint until the service is restarted.

---

## 4. Step 1 — Update building data

Tray application (`DiGi.GIS.PostgreSQL.UI`) → **Update building data**, scoped to the county, with these update types selected:

`General` · `Database` · `Occupancy` · `RadialRatios` · `Statistical`

This is 82 of the 172 features, and it is the step słupski never got. `Statistical` needs a populated `unit` and `statistical_data_collection` hierarchy; without one it writes nothing, and the run now reports that as an unfulfilled update type rather than as success.

Doing this for every county is [DiGi.GIS.PostgreSQL#61](https://github.com/ZiolkowskiJakub/DiGi.GIS.PostgreSQL/issues/61).

---

## 5. Step 2 — pass 1: imagery, detector, detection columns

Both passes ship as committed templates beside the runner. Copy one, drop the `.template` suffix, put your county identifiers in:

```powershell
Copy-Item "YearBuiltPredictionPipelineOptions.Detections.json.template" "YearBuiltPredictionPipelineOptions.Detections.json"
```

Then run from the runner's own folder, so relative paths resolve against it:

```powershell
.\DiGi.GIS.YOLO.UI.ConsoleApp.exe "YearBuiltPredictionPipelineOptions.Detections.json"
```

```json
{
  "CountyIds": [ 104106 ],
  "ScratchDirectory": "scratch",
  "ModelPath": "user files/YOLO/models/model.pt",
  "PythonPath": null,
  "WorkingDirectory": null,
  "Confidence": 0.1,
  "Years": null,
  "Radiuses": null,
  "MaxConcurrentRequests": 8,
  "BatchSize": 5000,
  "ReferenceBatchSize": 10000,
  "Resume": true,
  "ExportImages": true,
  "RunPrediction": true,
  "Score": false,
  "UpdateDetections": true,
  "UpdateYearBuiltData": false,
  "UpdatePredictedYearBuilt": false
}
```

`Score` is **off**, so the run stops after the detection write and does not need the regressor at all.

What lands on disk, per county identifier:

```
<ScratchDirectory>/<countyId>/images/<reference>_<year>.jpeg
<ScratchDirectory>/<countyId>/results.bbrf
```

**Cost.** Measured over słupski, both polygon parts: 417 034 images, 372 347 detections over 44 492 buildings, with the export taking **30.5 minutes**. Inference dominates the rest at **11.9–12.8 ms/image** on CUDA — roughly 85 minutes for that county. On CPU it is about fifteen times slower and not worth starting.

**Re-running is cheap.** With `Resume: true` a second pass skipped the whole export in **4.5 seconds**, and the detector reproduced `results.bbrf` byte for byte, so the frozen detector is demonstrably deterministic over the same imagery.

---

## 6. Step 3 — pass 2: score and store

```powershell
Copy-Item "YearBuiltPredictionPipelineOptions.Score.json.template" "YearBuiltPredictionPipelineOptions.Score.json"
.\DiGi.GIS.YOLO.UI.ConsoleApp.exe "YearBuiltPredictionPipelineOptions.Score.json"
```

```json
{
  "CountyIds": [ 104106 ],
  "ScratchDirectory": "scratch",
  "ModelPath": "user files/YOLO/models/model.pt",
  "PythonPath": null,
  "WorkingDirectory": null,
  "Confidence": 0.1,
  "Years": null,
  "Radiuses": null,
  "MaxConcurrentRequests": 8,
  "BatchSize": 5000,
  "ReferenceBatchSize": 10000,
  "Resume": true,
  "ExportImages": false,
  "RunPrediction": false,
  "Score": true,
  "UpdateDetections": false,
  "UpdateYearBuiltData": true,
  "UpdatePredictedYearBuilt": true
}
```

With `RunPrediction` off the run reads `results.bbrf` straight off disk, so this is minutes rather than hours. A successful run prints its tallies:

```text
 Buildings: 5538      Images: 55366      Detections: 52675
 Predictions: 5538
 Building Data updated: 5538      Year Built Data updated: 5538
```

**Want a read-only dry run first?** Take the same file and set `UpdateYearBuiltData` and `UpdatePredictedYearBuilt` to `false`. It scores and reports without storing anything.

> [!CAUTION]
> A read-only dry run is **pass 2, never pass 1**. On a county whose detection columns have not been written, `Score` is refused with exit code `4` and both missing groups named — which is the guard working, not a failure to configure. Write the detections first.

---

## 7. Step 4 — re-project the column (usually skip)

Tray application → *Update building data* with **`PredictedYearBuilt` only**. This rebuilds `building_data."Predicted year built"` from the stored `year_built_data` history.

It is **redundant** when step 3 ran with `UpdatePredictedYearBuilt: true`, which writes the column from the same merged data. Use it when the column needs re-projecting on its own — after a history correction, or for a county predicted before the column existed.

---

## 8. Verifying the run

Through `api.digiproject.uk`, **sequentially**, never against a local `.conf` — a `.conf` reaches a partial development database.

| Check | How |
|---|---|
| The column exists | `GET gis/buildingdata/columns` — `Predicted year built` is in the catalogue |
| Features filled | `CheckBuildingDataColumns.ps1 -CountyId <id> -Group` again; the population group full and the detection group no longer wholly default |
| History written | `GET gis/yearbuiltdata/itemsbyreferences` — each reference carries a `PredictedYearBuilt` stamped with the run timestamp |
| No stranded rows | reference count in equals stored object count out, none duplicated |
| Labels preserved | references that carried a `UserYearBuilt` still carry it — the run adds to the history, it does not replace it |
| Idempotent | run step 3 again: same object count, two run stamps, labels intact, column overwritten rather than duplicated |

One stamp per run: `PredictedYearBuilt.Source` is `Prediction_{ticks}` and the stored datum keys on it, so a re-run adds one history entry per county rather than one per building.

---

## 9. Exit codes

| Code | Meaning | First thing to check |
|---:|---|---|
| `0` | Succeeded | — |
| `1` | Configuration | Options file found? `CountyIds` positive? `ScratchDirectory` non-empty? **Identifiers, not codes?** |
| `2` | Environment preflight | Python 3.9+ with `ultralytics` and `torch`, or the `.mlnet` model beside the runner |
| `3` | Authorization | `GIS_WebAPI_Client.conf` **beside the runner** — see §10 |
| `4` | Pipeline failure | Read the `[NOTE]` lines: an unresolvable county, or a refused feature group naming the run that fills it |
| `5` | Cancelled | `Ctrl+C`. Written rows stay committed, scratch files stay on disk, re-run to continue |

Anything other than `0` means no run finished. The tallies of a cancelled or killed run are not a record of what was stored.

---

## 10. Traps

1. **County identifiers, never four-character codes.** `2212` is a code; słupski is the two rows `73482` and `73485`. Eighteen counties have disconnected territory and BDOT10k stores each part as its own row, so a multi-part county needs **every part listed** in `CountyIds`. `Query.UnknownCountyIds` refuses a code up front and prints the identifiers it maps to — before this guard existed, a run scoped to `2212` exported nothing, wrote nothing and exited `0`.
2. **Leave `Years` and `Radiuses` `null`.** They decide which columns the feature projection asks for. A range narrower than the one the model was trained on hands it defaults instead of features and scores without failing — [DiGi.GIS.ML#6](https://github.com/ZiolkowskiJakub/DiGi.GIS.ML/issues/6). `Years` is a range object (`{ "Min": 2008, "Max": 2025 }`), not a list.
3. **There are two `GIS_WebAPI_Client.conf` files.** The tray application authorizes with its own; the runner authorizes with the one beside its own executable. An exit `3` from a tray-started run is almost always the runner's file, not the one the tray app uses.
4. **Host flags gate every write.** `AllowUpdateBuildingData` and `AllowUpdateYearBuiltData` are read with no default, so an absent flag is `false` and every write returns `401` however valid the key is.
5. **Misspelt options are dropped silently.** Deserialization ignores unknown properties, so a typo means the default, not an error. Check casing against `YearBuiltPredictionPipelineOptions.json.template`.
6. **Only detected buildings are scored.** A building the detector never fired on has no per-year confidence series — the feature the regressor is built around — so it is skipped rather than scored on a blank vector. The pipeline therefore predicts for fewer buildings than the deprecated file-based workflow, which scored every row of its table.
7. **Started from the tray app, paths behave differently.** The two processes do not share a working directory, so the tray task makes `ScratchDirectory` and `WorkingDirectory` absolute before handing them over, and writes the options it used into the scratch directory as `YearBuiltPredictionPipelineOptions.json`. `ModelPath` is deliberately left relative — the weights sit beside the runner.
8. **Stopping the tray task kills the run.** The whole process tree goes, detector included, so a batch being written may be half written. Every step is idempotent and a stopped run is re-runnable, but its tallies are not a record of what was stored.

---

## 11. What a good result does and does not mean

The deployed model was trained on 20 241 rows over 172 features from counties `5`, `75125`, `80328` and `104106` — the only ones carrying `year_built_data`. Held out, it scores **0.476 MAE / 1.217 RMSE / R² 0.894**.

Scoring one of those four counties measures fit and the write path, **not generalisation**. Whether the figures transfer beyond four counties is [DiGi.GIS.ML#4](https://github.com/ZiolkowskiJakub/DiGi.GIS.ML/issues/4), which also records that the model wins on RMSE and R² but loses on MAE to a ten-line *first detection year* heuristic.

---

## Related

* [[Using-the-ConsoleApp]] — every option, sample configurations, diagnostics
* [[Home]] — wiki landing page
* [Year Built Prediction Pipeline](https://github.com/ZiolkowskiJakub/DiGi.YOLO/wiki/Year-Built-Prediction-Pipeline) — architecture, the two models, checkpoint provenance
* [Training the Year Built Model](https://github.com/ZiolkowskiJakub/DiGi.GIS.ML/wiki/Training-the-Year-Built-Model) — retraining the regressor
* [Running Scripts Manually](https://github.com/ZiolkowskiJakub/DiGi.YOLO/wiki/Running-Scripts-Manually) — the detector outside the pipeline
