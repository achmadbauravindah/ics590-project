# Real-image demonstration subset

Eight original PNG image/mask pairs copied from the project archives (not generated or resized on disk). The manifest gives archive member paths, original identifiers, split, dimensions and SHA-256 digests. No clinical metadata beyond lesion category and the BUS-BRA case-prefix grouping proxy is included. BUS-BRA train/validation selections are taken from the original Fold 2 inner partitions, using distinct case prefixes. Images were selected by fixed ordering, category balance and coarse foreground/background occupancy to exercise D2; this is not a random or representative sample. BUSI samples are single-mask benign/malignant cases. Images are resized only at runtime. No patient-level independence across datasets is asserted.

## BUS-BRA
Gómez-Flores W, Gregorio-Calas MJ, de Albuquerque Pereira WC. BUS-BRA: A breast ultrasound dataset for assessing computer-aided diagnosis systems. *Medical Physics* 51, 3110–3123 (2024). https://doi.org/10.1002/mp.16812. Dataset: https://doi.org/10.5281/zenodo.8231412. Original archive permission notice is reproduced in `BUS-BRA_LICENSE.txt` and requires citation. 

## BUSI
Al-Dhabyani W, Gomaa M, Khaled H, Fahmy A. Dataset of breast ultrasound images. *Data in Brief* 28, 104863 (2020). https://doi.org/10.1016/j.dib.2019.104863. The original publication is open access under Creative Commons Attribution; the particular BUSI ZIP provided by the researcher contains no separate license notice. Confirm the applicable image redistribution terms with the original dataset provider before publishing the bundled BUSI PNGs. This copy is supplied to the researcher for review and demonstration; the notebook’s archive mode can load the exact subset locally from separately obtained archives if redistribution is not permitted.

This tiny subset is for software demonstration only, not a clinical benchmark or a reproduction of the paper's results.
