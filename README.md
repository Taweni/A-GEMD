# A-GEMD: Adaptive Generalized Exploiting Modification Directions

A-GEMD is an adaptive spatial-domain image steganography algorithm designed to improve the balance between embedding capacity, image quality, and statistical detectability. The implementation evaluates A-GEMD against established methods, including EMD, GEMD-8, and EGEMD configurations, using image-quality metrics, embedding efficiency measurements, statistical steganalysis, machine-learning-based detection, and parameter sensitivity analysis.

## Running the Experiments

**Google Colab is the recommended execution environment.**

1. Download `A_GEMD_Algorithm.ipynb` from this repository.
2. Open [Google Colab](https://colab.research.google.com/).
3. Select **File → Upload notebook** and upload the downloaded notebook.
4. Ensure that the runtime has internet access and sufficient RAM. A GPU runtime is recommended for the deep-learning steganalysis experiments.
5. Execute the notebook sequentially, starting with the first cell. Do not skip cells because later experiments depend on variables and functions initialized earlier.
6. When prompted, allow the notebook to install its required Python dependencies and download the BOSSbase dataset through KaggleHub. The experiments are configured to use 300 images resized to \(512\times512\) pixels.
7. Allow the experiments to complete. Some machine-learning and deep-learning experiments may require considerable execution time.
8. The generated experimental tables, statistical results, configuration files, and figures are saved in `/content/results/`. The notebook also generates `agemd_results.zip`, which can be downloaded directly or saved to Google Drive.

**Important:** For reproducibility, retain the configured random seed (`2026`) and the generated experimental configuration file.
