### Dataset Availability

The raw data used in this study is not included in this repository due to GitHub’s file size limits.  
The complete Backblaze Drive Stats dataset is freely available and can be obtained in one of the following ways:

- **From the official Backblaze website** (recommended)  
  Visit the [Backblaze Hard Drive Test Data](https://www.backblaze.com:8443/cloud-storage/resources/hard-drive-test-data) page and navigate to the "Downloading the Drive Stats Dataset" section [7†L6-L7].

- **From the SNIA IOTTA repository**  
  Access the Backblaze Reliability traces here: [https://iotta.snia.org/traces/reliability/36647](https://iotta.snia.org/traces/reliability/36647) [8†L2-L24].

- **Using the direct B2 bucket**  
  Data are published quarterly as zip files containing daily CSV snapshots at [https://f001.backblazeb2.com/file/Backblaze-Hard-Drive-Data/](https://f001.backblazeb2.com/file/Backblaze-Hard-Drive-Data/). For detailed download instructions, see [9†L13-L28].

> **Important**: This research used data from the `Test GroupX` subdirectories within the Backblaze dataset. The `/backblaze/drive_data` archive must be extracted and organized accordingly to replicate our experiments.

#### Sample Data

Due to size constraints, this repository only provides sample excerpts (first 1000 rows) of the original CSV files. These samples reflect the exact schema of the full dataset and are sufficient for testing the data loading and preprocessing pipeline. The naming convention `sample_*.csv` is used to clearly indicate these are partial files.

**License & Use**: The Backblaze Drive Stats dataset is open source. If used, please cite Backblaze accordingly [7†L41-L42].
