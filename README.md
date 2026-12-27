# Heart Rate Estimation from BCG Signals Using CWT and Autocorrelation

## Project Overview

This project investigates non-invasive heart rate estimation from ballistocardiography (BCG) signals collected through a bed-based sensor system. Continuous Wavelet Transform (CWT) and autocorrelation techniques are applied to extract cardiac activity from BCG signals. Electrocardiography (ECG) measurements are used as reference values to evaluate the estimation performance.

The project explores the application of digital signal processing techniques in physiological monitoring and health technology.

## Dataset

The analysis uses physiological recordings from seven subjects, collected through sensors placed underneath a mattress.

- 7 subjects
- 8 BCG sensor channels
- ECG reference measurements
- Original sampling frequency: 1000 Hz
- Processed sampling frequency: 200 Hz
- Analysis window: 4 seconds

## Methodology

### 1. Signal Preprocessing

- Butterworth low-pass filtering
- Downsampling from 1000 Hz to 200 Hz
- Bandpass filtering between 5 and 35 Hz
- Signal normalization and smoothing

### 2. ECG-Based Heart Rate Estimation

- ECG signal cleaning using NeuroKit2
- R-peak detection
- R-R interval calculation
- Heart rate estimation within 4-second windows

### 3. BCG-Based Heart Rate Estimation

- Continuous Wavelet Transform using the Morlet wavelet
- Wavelet-based signal extraction and smoothing
- Gradient calculation and rolling median filtering
- Autocorrelation-based cardiac periodicity detection
- Heart rate estimation in beats per minute (BPM)

### 4. Performance Evaluation

- Comparison of BCG-derived heart rate with ECG reference measurements
- Median Absolute Error (MedAE) calculation
- Identification of the best-performing sensor channel for each subject
- Visualization of estimated and reference heart rates

## Results

| Subject | Best BCG Channel | MedAE (BPM) |
|---------|------------------|-------------|
| Subject 1 | Film0 | 2.24 |
| Subject 14 | LC_BCG0 | 3.99 |
| Subject 19 | LC_BCG2 | 1.71 |
| Subject 23 | Film0 | 3.92 |
| Subject 26 | LC_BCG1 | 3.48 |
| Subject 3 | LC_BCG2 | 3.00 |
| Subject 33 | Film1 | 3.55 |

The best-performing BCG channels achieved median absolute errors ranging from 1.71 to 3.99 BPM.

The results highlight the potential of BCG-based heart rate estimation for non-invasive physiological monitoring. However, sensor performance varies across individuals due to differences in signal quality, body posture, movement, and sensor placement.

## Technologies and Libraries

- Python
- NumPy
- Pandas
- SciPy
- PyWavelets
- NeuroKit2
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Potential Applications

- Continuous heart rate monitoring
- Sleep and overnight health monitoring
- Non-invasive cardiovascular monitoring
- Remote patient monitoring
- Digital health technologies

## Academic Context

This project was completed as part of the Biosignal Analytics course within the Master's programme in Data Analytics at the University of Turku, using course-provided materials and helper functions.


