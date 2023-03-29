## Silero VAD quality metrics

- [General Information](#info)
    - [Test Dataset](#test-dataset)
    - [Probability](#probability)
    - [Threshold](#threshold)
- [Metrics](#metrics)
    - [VS other](#vs-other-available-solutions)
    - [VS old Silero VAD](#vs-old-silero-vad)
    - [Sample rate comparison](#sample-rate-comparison)
### Info

#### Test Datasets

>- [Libryparty dataset](https://drive.google.com/file/d/1--cAS5ePojMwNY5fewioXAv9YlYAWzIJ/view) validation dataset contains 4 hours of audio;
>- [AVA Spoken Activity Datasets](https://research.google.com/ava/) validation dataset contains 4 hours of audio as well;
 
#### Probability

> Modern Voice Activity Detectors output speech **probability** (a float between 0 and 1) of an audio chunk of a desired length using:
>- Some pre-trained model;
>- Some function of its state or some internal buffer;

#### Threshold

> **Threshold** is a value selected by the user that determines if there is speech in audio. If **speech probability** of an audio chunk is higher than the set threshold, we assume it has speech. Depending on the desired result threshold should be tailored for a specific data set or domain.

### Metrics

#### [ROC-AUC](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.roc_auc_score.html) score

> SpeechBrain VAD does not support streaming, i.e. it looks at the entire audio context, so we didn't include it in the Precision-Recall curves.

| Model                   | AVA  | LibryParty | Streaming |
|-------------------------|------|------------|-----------|
| Silero v4 (current) 16k | 0.9  | 0.99       |:heavy_check_mark:|
| Silero v4 (current) 8k  | 0.89 | 0.97       |:heavy_check_mark:|
| Silero v3 16k           | 0.87 | 0.93       |:heavy_check_mark:|
| Silero v3 8k            | 0.85 | 0.94       |:heavy_check_mark:|
| SpeechBrain             | 0.85 | 0.99       |:x:|
| WebRTC                  | 0.66 | 0.81       |:heavy_check_mark:|
| Unnamed commercial VAD  | 0.88 | 0.97       |:heavy_check_mark:|

#### Silero VAD vs Other Available Solutions

Parameters: `16000 Hz` sampling rate, `30 ms` (512 samples).

WebRTC VAD algorithm is extremely fast and pretty good at separating noise from silence, but pretty poor at separating speech from noise.

Picovoice VAD is good overall, but we were able to surpass it in quality (eof 2022).

![198051819-60bb084c-a71e-449a-93fc-fbc936b97f4d](https://user-images.githubusercontent.com/12515440/228640066-20391c8b-d745-4ef5-a771-a0ad2561cf26.png)

#### Silero VAD Vs Old Silero VAD

Parameters: `16000 Hz` sampling rate, `30 ms` (512 samples).

As you can see, there was a huge jump in the model's quality.

![Vs_old](https://user-images.githubusercontent.com/36505480/198065998-cb8dbcad-9d04-48f5-94d8-d5a5a1bb6c40.png)

#### Sample Rate Comparison

![Diff_sr](https://user-images.githubusercontent.com/36505480/198058784-e3ad66ef-bbb6-455b-98f8-72b112002aed.png)