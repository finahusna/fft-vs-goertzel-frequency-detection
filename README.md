# Comparative Analysis of FFT and Goertzel Algorithms for Dominant Frequency Detection in Smartphone Notifications

## Project Overview

This project presents a comparative analysis of two digital signal processing algorithms, **Fast Fourier Transform (FFT)** and **Goertzel**, for detecting dominant frequencies in smartphone notification audio.

Real audio recordings from various smartphone notification sounds are analyzed to identify their dominant frequency components. The project applies audio preprocessing, noise analysis, frequency-domain transformation, and dominant frequency detection using both algorithms.

The analysis covers single-tone and multi-tone audio signals, including original recordings and recordings with three times the original duration. The comparison focuses on frequency detection results, computational efficiency, and detection stability for potential real-time and embedded system applications.

## Objectives

- Analyze the frequency characteristics of real smartphone notification audio.
- Apply audio preprocessing techniques before frequency analysis.
- Implement FFT for frequency spectrum analysis and dominant frequency detection.
- Implement the Goertzel algorithm to evaluate selected frequency components.
- Compare dominant frequency detection results obtained using FFT and Goertzel.
- Examine the behavior of both algorithms on single-tone and multi-tone signals.
- Investigate the suitability of both algorithms for real-time and embedded applications.

## Dataset

The dataset consists of real audio recordings of smartphone notifications collected for digital signal processing analysis.

**Dataset Source:** [Smartphone Notification Audio Dataset – Google Drive](https://drive.google.com/drive/folders/1h161L4bbqjxrkkpoqsg7zv3I81iVQfcX?usp=drive_link)

### Audio Categories

The project analyzes ten types of smartphone notification audio:

| No. | Audio Signal |
|---:|---|
| 1 | Beep |
| 2 | WhatsApp Notification |
| 3 | Battery Notification |
| 4 | IP Chat Notification |
| 5 | Shopee Notification |
| 6 | Ringtone |
| 7 | Samsung Calendar |
| 8 | Timer |
| 9 | WhatsApp Call |
| 10 | Alarm |

Each audio category is analyzed in two versions:

- **1x:** Original audio recording.
- **3x:** Audio recording with three times the original duration.

## Methodology

### 1. Audio Loading and Preprocessing

The audio recordings are loaded and prepared for further analysis.

The preprocessing stages include:

- Loading audio files.
- Converting stereo audio into mono.
- Amplitude normalization.
- Examining audio duration and sampling rate.
- Checking and handling potential noise.
- Estimating signal energy, noise energy, and Signal-to-Noise Ratio (SNR).
- Visualizing audio waveforms.

### 2. Fast Fourier Transform (FFT)

FFT is applied to transform time-domain audio signals into the frequency domain.

The implementation includes:

- Computing the FFT spectrum using NumPy.
- Calculating corresponding frequency values.
- Extracting positive frequency components.
- Computing the magnitude spectrum.
- Identifying dominant frequency peaks using `find_peaks`.
- Visualizing the frequency spectrum and dominant frequencies.

### 3. Goertzel Algorithm

The Goertzel algorithm is implemented to evaluate the magnitude of selected frequency components.

The implementation evaluates the following target frequencies:

- 200 Hz
- 400 Hz
- 500 Hz
- 600 Hz
- 800 Hz
- 1000 Hz
- 1500 Hz
- 2000 Hz

The algorithm calculates the magnitude of each target frequency and identifies the frequency with the highest magnitude among the evaluated candidates.

### 4. Algorithm Comparison

The dominant frequency results obtained from FFT and Goertzel are compared for each audio recording.

The comparison considers:

- Dominant frequency detection results.
- Differences between detected frequency values.
- Behavior on single-tone and multi-tone signals.
- Detection consistency between original and three-times-duration recordings.
- Potential computational efficiency for real-time and embedded applications.

## Implementation Results

The following table presents representative frequency detection outputs from the original 1x notebooks.

| Audio Signal | FFT (Hz) | Goertzel (Hz) |
|---|---:|---:|
| Beep | 1000.00 | 1000 |
| WhatsApp Notification | 588.24 | 600 |
| Battery Notification | 327.47 | 600 |
| IP Chat Notification | 2113.75 | 2000 |
| Shopee Notification | 777.78 | 800 |
| Ringtone | 1246.58 | 800 |
| Samsung Calendar | 650.00 | 800 |
| Timer | 1470.47 | 1500 |
| WhatsApp Call | 424.80 | 400 |
| Alarm | 1395.83 | 600 |

**Note:** These values represent outputs recorded in the provided notebooks. Goertzel results are selected from predefined target frequencies, whereas FFT identifies peaks from the calculated frequency spectrum. Therefore, differences between the two results do not necessarily indicate detection errors.

## Technologies and Libraries

- Python
- NumPy
- Pandas
- Librosa
- SciPy
- Matplotlib
- SoundDevice
- IPython
- Google Colab / Jupyter Notebook

## Repository Contents

The repository contains 20 Jupyter Notebooks organized into two main folders:

### Source Code 1x

Contains ten notebooks for analyzing the original smartphone notification audio recordings.

### Source Code 3x

Contains ten notebooks for analyzing the corresponding audio recordings with three times the original duration.

Each notebook includes audio preprocessing, waveform visualization, noise analysis, FFT implementation, Goertzel implementation, frequency spectrum visualization, and comparison of dominant frequency results.

## Conclusion

This project investigates the application of FFT and the Goertzel algorithm for dominant frequency detection in real smartphone notification audio.

FFT provides a frequency spectrum that allows the identification of dominant frequency peaks across a range of frequencies. In contrast, Goertzel evaluates selected frequency components, making it suitable for applications where only specific frequencies need to be monitored.

The comparison demonstrates that detected frequency values may differ depending on frequency resolution and the target frequencies evaluated by each algorithm.

Further computational benchmarking and quantitative stability testing are necessary to establish their relative performance in terms of execution time and suitability for real-time and embedded applications.

## Dataset and Reproducibility

The audio dataset is available through the Google Drive link provided above. The Jupyter Notebooks contain the implementation and analysis for the corresponding audio recordings.

## Authors

**Digital Signal Processing Project**

1. Fina Nihayatul Husna
2. Alya Nabila Tamam

**Study Program:** Data Science  
**University:** Universitas Negeri Surabaya (UNESA)
