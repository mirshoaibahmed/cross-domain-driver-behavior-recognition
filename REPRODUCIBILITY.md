# Reproduction guide (draft)

The notebooks retain their Kaggle-specific paths and original source. This is not yet a portable, one-click workflow. Do not run a notebook without authorized data access and review of its cells.

## Environment
The manuscript reports TensorFlow 2.20.0, NVIDIA Tesla T4, image size 224 x 224 and batch size 32 for training. `requirements.txt` records observed imports; exact package versions other than TensorFlow are not verified. Capture an environment lock from the original Kaggle sessions if available.

## Execution order
1. Obtain authorized access to the original five-class State Farm directory and MCDBID directory. Verify the mapping and exact counts. No raw-to-unified preprocessing script is confirmed complete in the supplied notebooks.
2. Run training/evaluation pairs for seeds 42, 123, 293 (notebooks 01/02, 03/04, 05/06). Investigate split discrepancies first. Attach the corresponding model outputs to the subsequent evaluation notebook using the expected Kaggle paths or explicitly documented local equivalents.
3. Notebook 07 loads the seed-123 models and evaluates FPR/FNR on full MCDBID; it also builds a separate fixed 20/10/70 split for adaptation and tests all three models on the same held-out subset.
4. Notebook 08 loads seed-123 model artifacts and benchmarks compiled inference with batch size 1, 50 warmups, 300 runs and GPU synchronization. The earlier uncompiled benchmark is not the reported result.
5. Grad-CAM source is retained in archive notebooks 01 and 02. Figure 6 provenance and the failed MCDBID CBAM Grad-CAM cell require resolution. Do not publish generated driver images without permission.

The model loading notebooks include compatibility workarounds for Lambda layers. Use only trusted, locally generated models; review deserialization code before execution. Re-run in clean kernels after obtaining permissions, record seeds, package versions, split manifests and exact checkpoints. Do not overwrite original saved outputs. Report discrepancies rather than silently changing results.
