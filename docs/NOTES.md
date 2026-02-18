# NOTE

## Dataset

### Huggingface Dataset

- Achilles822/viedata82 
- shunyalabs/vietnamese-speech-dataset 
- dolly-vn/dolly-audio-1000h-vietnamese 
- hungkieu/vietnamese-voices 
- Tinnn-vn/vietnamese-tts-dataset 
- trivitaai/vietnamese-spoken-normalization
- trivitaai/VTVGo_Speech_Dataset 
- trivitaai/VTVGo_Speech_Dataset_2 
- trivitaai/VTVGo_Speech_Dataset_3
- vinhainsec/vlsp2023-vietnamese-asr 
- doof-ferb/fpt_fosd 
- qhuy242/VNAVC
- vinhdq17test/vinhdq17
- minhtien2405/fptu-vovinam-dataset

_Note:_

- To find the URL, please add `https://huggingface.co/datasets/` in front of the dataset name; or using the `load_datasets` function from `datasets` library: 

```python
from datasets import load_dataset

dataset = load_dataset("Achilles822/viedata82")
```

## Fundamental Analysis Plan

### 1. Statistical Overview
- **Duration Distribution**: Histogram of audio lengths (minimum, maximum, mean).
- **Sampling Rate Verification**: Ensure all files match the target SR.
- **RMS Energy**: Measure the average power of clean vs. noisy signals.

### 2. Time-Domain Visualization
- **Waveform Plot**: Compare `audio_clean` and `audio_noisy` side-by-side.
- **Amplitude Envelope**: Smooth the waveform to see the overall volume shape.

### 3. Frequency-Domain Visualization
- **Spectrogram (STFT)**: Visualize how frequency content changes over time.
- **Mel Spectrogram**: Human-centric frequency visualization.
- **Power Spectral Density**: Average frequency components across the whole clip.

### 4. Noise Analysis
- **Noise Masking**: Subtract clean from noisy to isolate the noise profile (if possible).
- **SNR Calculation**: Calculate Signal-to-Noise Ratio for the noisy samples.

### 5. Dataset-Wide Statistics
- **Duration Distribution**: Are most clips short or long? (Crucial for batching).
- **Silent Ratio**: How much of the audio is actually "silence" or background noise vs. speech?
- **Text vs. Audio Correlation**: Plot word count vs. duration. (Helps find mislabeled data).

### 6. Spectral Feature Analysis
- **Mean MFCCs**: Visualizing the "average" vocal signature of the dataset.
- **Zero-Crossing Rate (ZCR)**: Distribution of silence vs. unvoiced speech vs. voiced speech.
- **Spectral Centroid**: Measuring the "brightness" of the audio (higher for noisier data).

### 7. Noise Characterization
- **Global SNR Distribution**: Is the noise level consistent or vary wildly across files?
- **Mean Noise Spectrum**: Averaging the frequency content of the noise across all samples.