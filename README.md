# guide-to-orcasound-sound-files
This is a guide to killer whale and other sound files at orcasound.net and github.com/orcasound

# Orcasound Acoustic Resources & Licensing Guide

A comprehensive, curated index of killer whale vocalization datasets, audio repositories, and machine learning pipelines hosted by Orcasound.net and GitHub. This resource spectrum transitions from isolated reference clips ideal for neophytes to dense, raw data arrays engineered for machine learning applications.

---

## Part 1: The Resource Spectrum

### 1. For Neophytes: Clean, Labeled Reference Calls
*Perfect for basic listening, human auditory training, and familiarization with distinct pod acoustic signatures without heavy background noise or interference.*

* **The "Favorite Calls" Suite**
    * **Description:** Highly curated reference audio clips paired with modern spectrograms identifying the signature stereotypic pulsed calls of Southern Resident Killer Whale (SRKW) pods. Features the high-pitched **S1 call** (J-Pod), the **S16 call** (K-Pod), and the **S19 call** (L-Pod).
    * **Quantity:** 3 Core Audio/Visual Resource Packages
    * **Link:** [Orcasound Pod Favorite Calls Guide](https://www.orcasound.net/learn/learn-the-favorite-calls-of-the-southern-resident-killer-whales-j-k-and-l-pods/)
* **The Southern Resident Click Catalog**
    * **Description:** Isolated acoustic segments cataloging echolocation click trains. Data is categorized by Inter-Click Intervals (ICI) ranging from slow structural navigation clicks to rapid foraging buzzes associated with prey capture.
    * **Quantity:** 20+ Segmented Audio Clips
    * **Link:** [Orcasound SRKW Click Catalog](https://www.orcasound.net/portfolio/srkw-click-catalog/)
* **The "Greatest Hits" Historical Archive**
    * **Description:** A curated selection of high-fidelity historical encounters. Includes specific vocalization examples from Bigg's (Transient) killer whales in Dabob Bay alongside contrasting marine mammal species (e.g., Humpback whales and Harbor seals) to assist beginners in establishing baseline differences.
    * **Quantity:** 10–15 Highly Curated Master Tracks
    * **Link:** [Orcasound Acoustic Learn Center](https://www.orcasound.net/learn/)

### 2. For Intermediate Users: Isolated Experiments & Research Audio
*Ideal for manual signal processing analysis, scripting custom spectrogram visualizations, or practicing digital filtering techniques.*

* **Acoustic Separation Test Files**
    * **Description:** A precise digital testbed comprising one baseline 25-second clean reference clip paired with five experimental variations featuring varying signal-to-noise ratios (SNR). Captured explicitly to bench-test noise-filtering and source-separation algorithms.
    * **Quantity:** 6 Controlled Research Audio Samples
    * **Link:** [Orcasound Separation Research Clips](https://www.orcasound.net/2022/08/08/orca-calls-analysis-for-acoustic-separation-from-ambra/)

### 3. For Machine Learning Experts: Raw Datasets, HLS Streams, & Pipelines
*Engineered for training deep learning architectures (CNNs, LSTMs), implementing active learning pipelines, and processing mass AWS data chunks.*

* **The AI for Orcas Podcast Annotation Data**
    * **Description:** Deep archive ingestion architecture that retrieves real-time HTTP Live Streaming (HLS) `.ts` chunks from Orcasound's open AWS S3 storage layers and converts them into standardized 1-minute `.wav` blocks optimized for ground-truth training and manual annotation.
    * **Quantity:** Hundreds of Sequential 1-Minute `.wav` Audio Blocks
    * **Link:** [GitHub - orcasound/aifororcas-podcast](https://github.com/orcasound/aifororcas-podcast)
* **OrcaAL (Active Learning) Target Datasets**
    * **Description:** Training, testing, and unannotated validation blocks explicitly structured for consumption via Flask API endpoints. Designed to ingest raw `.h5` data matrices and run iterative active learning scripts to reduce human labeling overhead.
    * **Quantity:** Multi-Gigabyte Open S3 Data Blocks / `.h5` Formats
    * **Link:** [GitHub - orcasound/orcaal](https://github.com/orcasound/orcaal)
* **The Core ML Training Architecture (`orca-ml`)**
    * **Description:** The foundational repository for training and validating automated SRKW detection models. Contains programmatic scripts interfacing with the public `oradata` open S3 buckets to feed training partitions directly into local or cloud environments.
    * **Quantity:** Central Model Repository with Public S3 Data Targets
    * **Link:** [GitHub - orcasound/orca-ml](https://github.com/orcasound/orca-ml)
* **Ambient Noise Analysis Pipeline**
    * **Description:** Scripts that process and extract continuous 60-second `.wav` files cross-referenced with Apache Parquet (`.pqt`) logs. Tracks 1/3rd octave band power spectral density (PSD) to help algorithms differentiate structural ambient ocean noise from true bioacoustic signals.
    * **Quantity:** Programmatic Data Pipeline (`.wav` + `.pqt` Batch Export)
    * **Link:** [GitHub - orcasound/ambient-sound-analysis](https://github.com/orcasound/ambient-sound-analysis)

---

## Part 2: Licensing Framework

A distinction must be maintained between the **raw acoustic data/media assets** and the **software tooling/source code** used to process them.

### 1. Audio Media & Acoustic Assets
All sound recordings, segmented clicks, historical archives, and live stream telemetry hosted across Orcasound.net or public AWS S3 data buckets (`oradata`) share an identical, open-access media license:

* **License Type:** Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (**CC BY-NC-SA 4.0**)
* **Permitted Operations:** Downloading, editing, mixing, extracting features, and training machine learning models for non-commercial research or educational endeavors.
* **Enforced Restrictions:**
    * **Attribution (BY):** Proper, visible credit must be attributed to the Orcasound project.
    * **NonCommercial (NC):** Assets cannot be deployed in any scenario intended for commercial advantage or monetary compensation (e.g., ticketed live performances, paid sample libraries, or streaming monetized audio).
    * **ShareAlike (SA):** Any derivative modifications or new datasets built directly on top of these assets must be released under this exact same CC BY-NC-SA 4.0 framework.

### 2. Software Infrastructure & GitHub Repositories
The automation code, server side configurations, and neural network topologies hosted on GitHub are distinct from the media files and use standard software development licenses:

* **`aifororcas-podcast`:** Distributed under the highly permissive **MIT License**, permitting seamless reuse and commercial software integration of the pipeline code.
* **`orcasite` (Core Web Interface):** Distributed under the copyleft **GNU Affero General Public License v3.0 (AGPL-3.0)**, requiring that any web network deployments of modified versions publish their underlying source code.
* **`orca-ml` / `orcaal` / `ambient-sound-analysis`:** Adhere to open data-science conventions specified via root repository license configurations, keeping automated signal extraction tooling fully accessible to global marine conservation scientists.

---

## Creative Applications Summary
* **Non-Commercial Music/Art:** Fully permitted under the standard **CC BY-NC-SA 4.0** license, provided Orcasound is credited and the resulting artistic composition is shared under the same license terms.
* **Commercial Performance/Distribution:** Requires a **written waiver or custom licensing agreement** from the Orcasound coordinators, which can often be established in exchange for direct conservation support (e.g., donating a fixed percentage of ticket sales or streaming royalties back to the hydrophone network maintenance funds).
