# Silero VAD quality metrics

- [General Information](#info)
    - [Test Dataset](#test-dataset)
    - [Probability](#probability)
    - [Threshold](#threshold)
- [Metrics](#metrics)
    - [VS other](#Silero-VAD-vs-Other-Available-Solutions)
    - [VS old Silero VAD](#Silero-VAD-Vs-Old-Silero-VAD)
## Info

### Test Datasets

| Dataset          | Duration, hours | Domain |
|------------------|-----------------|--------|
| [ESC-50](https://github.com/karolpiczak/ESC-50)           | 2.7 | Environmental noise|
| [AliMeeting test](https://www.openslr.org/119/)  |               43 | Far/near meetings speech |
| [Earnings 21](https://github.com/revdotcom/speech-datasets/tree/main/earnings21)      | 39 | Calls |
| [MSDWild](https://github.com/X-LANCE/MSDWILD)| 80 | Noisy speech |
| [AISHELL-4 test](https://www.openslr.org/111/)   | 12.7 | Meetings |
| [VoxConverse test](https://github.com/joonson/voxconverse/tree/master) | 43.5 | Noisy speech |
| [Libriparty test](https://drive.google.com/file/d/1--cAS5ePojMwNY5fewioXAv9YlYAWzIJ/view) |  4 | Noisy speech |
| Private noise    | 0.5 | Noisy calls without speech|
| Private speech   | 3.7 | Speech |
| **Multi-Domain Validation** | **17** | **Multi** |

> **Multi-Domain Validation Set** was used for main testing and model comparison. Multi-Domain Validation Set includes 2 random hours (if any) of data from **each** dataset mentioned above. Total duration - 17 hours.
 
### Probability

> Modern Voice Activity Detectors output speech **probability** (a float between 0 and 1) of an audio chunk of a desired length using:
>- Some pre-trained model;
>- Some function of its state or some internal buffer;

### Threshold

> **Threshold** is a value selected by the user that determines if there is speech in audio. If **speech probability** of an audio chunk is higher than the set threshold, we assume it has speech. Depending on the desired result threshold should be tailored for a specific data set or domain.

## Metrics

### [ROC-AUC](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.roc_auc_score.html) score

> The ROC-AUC score is calculated on segments 31.25 milliseconds long

> Datasets containing only non-speech data are not included in the ROC-AUC calculations


| **Model** | AliMeeting test | Earnings 21 | MSDWild | AISHELL-4 test | VoxConverse test | Libriparty test | Private speech | Multi-Domain Validation |
|-----------|-----------------|-------------|---------|----------------|------------------|-----------------|----------------|-------------------------|
| Webrtc    |            0.82 |        0.86 |    0.62 |           0.74 |             0.65 |            0.79 |           0.86 |                    0.73 |
| Silero v4 |            0.89 |        0.95 |    0.77 |           0.83 |             0.91 |            **0.99** |           0.97 |                    0.91 |
| Silero v3 |            0.85 |        0.95 |    0.78 |           0.89 |             0.93 |            0.93 |           **0.98** |                    0.92 |
| Unnamed commercial VAD|            0.91 |        0.87 |    0.76 |           0.87 |             0.92 |            0.96 |           0.95 |                    0.93 |
| Silero v5 |            **0.96** |        0.95 |    **0.79** |           0.94 |  **0.94** |            0.97 |           **0.98** |                    0.96 |
| TenVad    |            0.91 |        0.95 |    0.77 |           0.92 |  0.92 |            0.92 |           **0.98** |                   0.93 |
| FireRed Streaming VAD    |            0.93 |        0.95 |    0.77 |           0.93 |  0.91 |            0.95 |           0.97 |                   0.93 |
| FireRed VAD    |            0.93 |        **0.97** |    0.78 |           **0.96** |  0.91 |            0.96 |           **0.98** |                   0.94 |
| Silero v6 |            **0.96** |        0.95 |    **0.79** |           0.94 |  **0.94** |            0.97 |           **0.98** |                    **0.97** |                   **0.97** |

### Accuracy score

> A certain **threshold** is required to calculate model accuracy. The optimal threshold for each model was found by validation on the Multi-Domain Validation Dataset. These thresholds were further used for accuracy calculation on the rest of datasets.

> We use two methods of calculating accuracy depending on whether both class labels are present in the dataset or only one:
> - If **both** class labels are present, accuracy is calculated over 31.25 millisecond audio chunks (like ROC-AUC score)
> - If **only one** class label is present (**ESC-50** and **Private noise** datasets), then the accuracy is calculated over the entire audio, i.e if the vad alghorithm predicts at least 100 milliseconds of speech in a row, then the entire audio is marked as speech.

**Speech datasets - 31.25 ms chunk accuracy**
| Model  | AliMeeting test | Earnings 21 | MSDWild | AISHELL-4 test | VoxConverse test | Libriparty test | Private speech | Multi-Domain Validation |
|-----------|-----------------|-------------|---------|----------------|------------------|-----------------|----------------|-------------------------|
| Webrtc    |   0.82 |        0.89 |    0.83 |           0.57 |             0.84 |            0.80 |0.86 |                    0.74 |
| Silero v4 |   0.83 |        0.90 |    0.85 |           0.49 |             0.90 |        **0.96** |0.93 |                    0.85 |
| Silero v3 |   0.73 |    **0.92** |    0.85 |           0.61 |             0.91 |            0.89 |0.94 |                    0.84 |
| Unnamed commercial VAD    |  0.84 |        0.80 |    0.84 |           0.75 |             0.90 |            0.92 |0.89 |                    0.87 |
| Silero v5 |**0.91** |    **0.92** | **0.86**|       **0.85** |         **0.93** |            0.92 |**0.95** |                0.91 |
| TenVad    |0.83     |    0.9      | 0.85    |       0.75     |         0.9      |            0.83 |0.94 |                0.87 |
| FireRed Streaming VAD    |0.89     |    0.9      | 0.86    |       0.76     |         0.89      |            0.86 |0.92 |                0.87 |
| FireRed VAD    |0.87     |    0.91      | 0.86    |       0.75     |         0.91      |            0.86 |0.93 |                0.88 |
| Silero v6 |**0.91** |    **0.92** | **0.86**|       **0.85** |         **0.93** |            0.92 |**0.95** |                **0.92** |

**Noise datasests - entire audio accuracy**
| Model               | ESC-50 | Private noise |
|------------------------|--------|---------------|
| Webrtc                 |      0 |          0.15 |
| Silero v4              |   0.51 |          0.24 |
| Silero v3              |   0.51 |          0.06 |
| Unnamed commercial VAD |   0.53 |          0.18 |
| Silero v5              |   0.61 |          0.44 |
| TenVad              |   0.42 |          0.47 |
| FireRed Streaming VAD              |   0.39 |          0.49 |
| FireRed VAD              |   0.6 |          0.67 |
| Silero v6              |   **0.87** |         **0.71** |

### Silero VAD vs Other Available Solutions

Parameters: `16000 Hz` sampling rate.

WebRTC VAD algorithm is extremely fast and pretty good at separating noise from silence, but pretty poor at separating speech from noise.

Added new VAD to the chart:

![image](https://github.com/user-attachments/assets/dfd29c4f-226a-4687-8bea-e8faaaee0287)

Unnamed commercial VAD is good overall, but we were able to surpass it in quality (2024).
![image](https://github.com/user-attachments/assets/f2940867-0a51-4bdb-8c14-1129d3c44e64)

### Silero VAD Vs Old Silero VAD

Parameters: `16000 Hz` sampling rate.

As you can see, there was a huge jump in the model's quality.

![image](https://github.com/user-attachments/assets/c485da29-5814-409d-9a94-e5b0f582da17)
