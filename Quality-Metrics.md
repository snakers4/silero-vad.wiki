## Silero VAD quality metrics

- [General Information](#info)
    - [Test Dataset](#test-dataset)
    - [Probability](#probability)
    - [Threshold](#threshold)
    - [Method](#method)
- [Metrics](#metrics)
    - [VS other](#vs-other-available-solutions)
    - [VS old Silero VAD](#vs-old-silero-vad)
    - [Sample rate comparison](#sample-rate-comparison)
    - [Chunk size comparison](#chunk-size-comparison)
### Info

#### Test Dataset

>**Some Test Dataset stats**:
>- 2200 audio with an average duration of 7 seconds.
>- 30+ languages
>- different speech audibility (from clear studio to background speech)
>- different noise levels
>- manually annotated whole audio (is there a speech), *not short chunks*
>- 55% of test audio is speech.

#### Probability

>Modern Voice Activity Detectors output speech **probability** (float between 0 and 1) of an audio chunk of a desired length using:
>- sound external features
>- parameters obtained during training
>- previous chunk state

#### Threshold

> **Threshold** is the user selectable value that distinguishes speech in audio. If **speech probability** of an audio chunk is higher than the set threshold, we assume it is speech. Depending on the desired result threshold should be tailored for a specific data set.

#### Method
We assume that certain VAD algorithm predicted speech **for the whole audio** if its chunk predictions contain a sequence of probabilities **above a certain threshold** and **longer than 250 milliseconds**

So test method can be described as follows:

- Get raw model predictions (sequence of speech probabilities between 0 and 1) for each audio in the test set.
- Use raw predictions with different thresholds to calculate if there is a speech in the whole audio
- Calculate recall/precision/accuracy/zero class recall for each threshold
- Draw [Precision-Recall curve](https://en.wikipedia.org/wiki/Precision_and_recall)

### Metrics

#### Vs other available solutions

Parameters: `16000 sample rate`, `30 milliseconds (512 samples)`.

WebRTC VAD algorithm is extremely fast and pretty good at separating noise from silence, but poor at separating speech from noise.

Picovoice VAD is good overall, but we were able to surpass it in quality.

![Vs_competitors](https://user-images.githubusercontent.com/36505480/144837984-0aa571b0-f4a9-42c4-8f30-21905f2d0e5f.png)

#### Vs old Silero VAD

Parameters: `16000 sample rate`, `100 milliseconds (1536 samples) for new VAD models, 250 milliseconds (4000 samples) for the old one`.

As you can see, there was a huge jump in the model's quality. **Silero Big model** is not publicly available, please contact us if you are interested in it.

![Vs_old](https://user-images.githubusercontent.com/36505480/144838172-cd0c5a8d-b338-468a-a2b1-2b3ad4aefe27.png)

#### Sample rate comparison

![Diff_sr](https://user-images.githubusercontent.com/36505480/144838253-ba348f5f-051b-41ff-86b1-783d626a9edc.png)

#### Chunk size comparison

![Diff_chunk_size](https://user-images.githubusercontent.com/36505480/144838279-cabbfcaa-f028-46f2-8410-4c229bf2a10d.png)