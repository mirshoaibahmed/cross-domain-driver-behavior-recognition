# Notebook audit — Paper 689

Static review of 11 supplied notebook exports and the revised manuscript. No training or inference was executed. All original sources were retained; file names and organization are editorial choices. Cell indexes below are zero-based.

## Confirmed saved-output matches
- Seed 42 in-domain accuracy, weighted precision, recall, F1 and loss: training cells 25, 36, 47, 51; manuscript Table 3 and Figure 4 values.
- Seed 42 full-MCDBID accuracy: evaluation cells 8, 10, 16; Table 4.
- Seed 123 full-MCDBID accuracy: evaluation cells 6, 7, 13; Table 5.
- Seed 293 full-MCDBID accuracy: evaluation cells 13, 14, 15; Table 5.
- Adaptation results: notebook 07 cells 16, 20, 24; Table 6. Cell 10 records 1,454 / 728 / 5,094 images and no path overlap for target adaptation split.
- Seed 123 FPR/FNR: notebook 07 cell 9; Table 7.
- Latency: notebook 08 cells 11–13; Table 8.

## Open issues — address before public release and inform corresponding author promptly

1. **Source dataset count discrepancy.** Manuscript Section 3.1.1 and Table 2: 22,448. Seed-42 notebook cell 6: 22,424, with class counts 8,677 / 2,489 / 4,643 / 4,613 / 2,002 (alphabetical order). Cell 7: 15,696 / 3,364 / 3,364. Other training notebooks also report 22,424. Verify actual dataset and correct manuscript/counts as appropriate; do not invent an explanation for missing 24 images.
2. **Multi-seed split discrepancy.** Seed 42 uses stratified sklearn file-level splits. Seed 123 and 293 source notebooks use `image_dataset_from_directory(shuffle=True, seed=...)` and `take`/`skip` over batches, not the same explicit stratified file-level procedure stated in the paper. Iteration-dependent reshuffling may cause overlap; actual overlap cannot be confirmed from saved outputs alone. Verify original versions, split membership and model provenance; retraining or manuscript correction may be required. The reported cross-domain scores are observed outputs but do not prove protocol validity.
3. **Grad-CAM Figure 6 provenance.** Earlier State Farm notebook cells 44–46 generate Grad-CAM from State Farm test data. The paper's Figure 6 visually resembles those outputs; the second original panel has local image-feature matches with the State Farm cell 46 output. The exact source files and composite construction have not been established. The embedded figure also contains an old Figure 9 caption. Earlier MCDBID Grad-CAM notebook cell 24 records a CBAM ValueError. Do not assert that Figure 6 uses MCDBID exclusively until source images, actual heatmaps, prediction labels and model-specific outputs are traced. If the prior permission email's no-State-Farm-images statement is incorrect, correct it promptly. Do not publish this figure or replace it without documenting provenance and obtaining appropriate permission.
4. **Seed 123 CBAM in-domain value.** Manuscript states 98.82%; supplied seed-123 training cell 31 records 0.987293 (98.73%). Earlier notebook cell 54 reports 98.82%, but it is a different run. Trace exact model and metric before correcting. Do not substitute results from other runs.
5. **Exploratory notebooks are not final evidence.** Subject-disjoint notebook records NameError at cell 20; its work is incomplete. MCDBID Grad-CAM notebook records ValueError at cell 24. Preserve these as historical sources, not successful final experiments.
6. **Dependencies and files.** Kaggle path strings, preprocessed source directory, model artifacts and some checkpoint dependencies are not bundled. Exact environment versions and clean-kernel execution have not been verified. Simple pattern scan of code found no obvious credential strings; this is not a comprehensive security audit.

The original ZIP remains the audit evidence. The manifest contains original filenames, notebook SHA-256 hashes, image-output counts and saved error locations. All repository notebook outputs have been removed. No publication-ready claim is made.
