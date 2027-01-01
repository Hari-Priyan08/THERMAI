# THERMAI | Peak temperature screening for circuit boards

THERMAI estimates peak temperature rise on simulated circuit boards. A small numerical solver provides a first estimate. Boosted trees and three neural networks learn the residual. The interactive workbench lets electronics students and engineers compare the correction with a direct solver and inspect failures.

## Try it in a browser

Download **index.html**, open it locally and select **Ring example**. No accounts, downloads of model weights or external requests are needed after opening the file. The browser runs inference on prepared features. The raw-board pipeline lives in the source archive.

1. Switch between board materials and the numerical heat map. White outlines mark the heat sources.
2. Compare physics only with the full correction. The map stays fixed because only the peak changes.
3. Select **Largest shortfall** and try half correction. Scenario 221-0 illustrates why smaller errors on average can still hide a low estimate.
4. Compare all four loads on one geometry. Export their estimates, signed errors and reference-based flags as CSV. A flag is a retrospective check, not a safety prediction.

## Source and provenance

Download and extract **THERMAI-source.zip** for training and inference code, the synthetic pilot generator, model weights, evaluation scripts, test results and the same standalone app as THERMAI.html. The full-resolution pilot can be regenerated using experiment/pilot/README.md. The included data are enough for the supplied test audit.

Hari Priyan R developed this project with AI assistance. The computational study was prepared for the NSM AI for Science proposal. This IRYS edition adds the four-load board comparison, per-load navigation, tolerance review and downloadable report. It uses the original locked models and preserves the original test results. No Irys API is required. Code and author-generated data are released under MIT. Dependencies retain their own licences.

## What was evaluated

We model temperature rise in K above a uniform ambient temperature on a steady, square, two-material sheet with insulated edges. In each cell the sum of outgoing conductive fluxes plus surface heat loss equals the generated power. Adjacent cells share a harmonic-mean conductance. This is an idealized PCB surface model. Temperatures are simulated, with no junction or hardware validation.

The input is a 32 by 32 conductance grid, four power maps, side length, sheet thickness and effective cooling. The numerical solver refines the field, iterates 32 times on a 128-grid with preconditioned conjugate gradients and restores the energy-balance mean. It computes 25 features. A gradient-boosted tree ensemble and an average of three neural networks contribute equally to a correction in K/W. Peak rise equals the numerical peak plus power times this correction. Half and quarter modes scale the same shift. The maps shown in the demo come from the 64-grid solve. The model outputs a scalar peak rise and does not locate a learned hotspot.

We fixed model files, input hashes and analysis choices in [protocol.json](experiment/protocol.json) before batch scoring. Grouped model development used 700 cases on 175 geometries. We used 100 validation cases for auditing without changing the fit. Each independent test split has 25 new geometries with four source arrangements each. Familiar-family test boards come from five families seen during training. The ring family appears only in the second test. All masks are distinct up to rotations and reflections. Reference peaks use the finest accepted simulation, from 256 to 1024 cells per side. Their discretization error matters near the 0.10 K research tolerance.

## Findings

The prespecified full correction had MAE 0.03527 K on familiar test boards and 0.02685 K on rings. The optimized 128-grid direct solve had 0.06793 K and 0.04548 K. Across both tests the model reduced MAE 45.2%. The [paired bootstrap](experiment/bootstrap.csv) resampled 25 whole boards with replacement 10,000 times per split. The 95% percentile intervals for improvement in K versus direct 128 were 0.0215 to 0.0454 and 0.0119 to 0.0250, conditional on these synthetic families and fits.

On the two tests combined, the physics-only peak averaged 0.07182 K error. The tree correction alone gave 0.03252 K and the neural mean gave 0.03181 K. The full blend gave 0.03106 K. The learned correction accounts for most of the improvement over physics alone. Differences between the learned models are small.

Full correction underestimated three peaks beyond 0.10 K, in cases 087-2, 220-3 and 221-0. Half correction had zero such misses but 22 high estimates beyond tolerance versus four for full. The independent direct 128 control had zero low misses and 28 high estimates. No policy has a proven safety guarantee. The main model remains the full blend. We did not select a new setting on the test results.

The separate 560-fit warning model used 140 more training cases for calibration. Its two-sided intervals covered all loads for 21/25 familiar test boards and 24/25 rings. Its upper-margin alarm triggered 17 and 15 times and missed the calibrated model's one low error. It cannot be interpreted as an alarm for the full 700-fit predictor. Warning performance requires further work.

Timings use three warm passes per split on an AMD Ryzen AI 7 350. Each includes numerical features and prediction where applicable, excluding loads from disk, compilation, training and visualization. The full model took 1.023 and 1.038 seconds per 100 test cases, respectively. It was faster than direct 128 and slower than numerical 32 alone. These are local batch results. The earlier training-fold speedup used a different baseline.

## Reproduce

Use a writable extracted directory. The reference run used Windows, Python 3.9.14 and GCC 15.2 on PATH. Use the standard interpreter without optimization flags. The compiled numerical library is built locally from pcg.c. The archived code excludes binaries. Execute these commands from the extracted THERMAI directory. Replaying evaluation refreshes the local result tables, including time measurements.

~~~text
python experiment/audit.py
python -m pip install -r experiment/source/requirements.txt
python experiment/evaluate.py
python experiment/audit.py
python experiment/demo_data.py
node experiment/check_demo.js
~~~

The first check uses only the Python standard library. The Node check is optional and uses a simulated document. For a fresh output file containing four peak estimates, use the following example.

~~~text
python experiment/source/deploy.py --predict experiment/source/example_board.npz sample_output.csv --mode full
~~~

Use full, half or warning mode explicitly. To train again, work on a separate copy. Run python experiment/source/fast.py, then python experiment/source/deploy.py --build. These replace the feature and model archives. Archive hashes can change across builds. The locked evaluation checks original file hashes by design. To regenerate the full pilot, follow experiment/pilot/README.md in a clean working directory. The included prepare.py accepts a verified pilot folder and reconstructs the held-out inputs. Earlier development tables inside experiment/source concern only the 700 training cases. Final results are one directory above them.

