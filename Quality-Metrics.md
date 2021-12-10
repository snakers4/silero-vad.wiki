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

>**Test Dataset Description**:
>- 30+ languages;
>- 2,200 utterances with an average duration of 7 seconds;
>- In-the-wild dataset, i.e. vastly different audio domains (calls, user recordings, various audios sourced from the Internet);
>- Various SNR (from crisp studio recordings to DIY recordings with background speech or noise) and noise levels;
>- Whole utterances are annotated with `1/0` labels (i.e. is any speech present), *not short chunks annotated at millisecond level*;
>- 55% of the test set has speech;

Speech and music detection tasks are quite ambiguous in their nature on short chunk level (i.e. 30 - 100 - 250ms), so we chose the simplest definition possible.
 
#### Probability

> Modern Voice Activity Detectors output speech **probability** (a float between 0 and 1) of an audio chunk of a desired length using:
>- Some pre-trained model;
>- Some function of its state or some internal buffer;

#### Threshold

> **Threshold** is a value selected by the user that determines if there is speech in audio. If **speech probability** of an audio chunk is higher than the set threshold, we assume it has speech. Depending on the desired result threshold should be tailored for a specific data set or domain.

#### Method

We assume that a given VAD algorithm predicted speech **for the whole audio**, if its chunk predictions contain at least one uninterrupted sequence of probabilities **above a certain threshold** and **longer than 250 milliseconds**. We allow short silences up to 250ms within this sequence.

So test method can be described as follows:

- Get raw model predictions (sequence of speech probabilities between 0 and 1) for each audio in the test set;
- Use raw predictions with different thresholds to calculate if there is a speech in the whole audio;
- Calculate recall, precision, accuracy, zero class recall for each threshold;
- Draw [Precision-Recall curve](https://en.wikipedia.org/wiki/Precision_and_recall);

### Metrics

#### Silero VAD vs Other Available Solutions

Parameters: `16000 Hz` sampling rate, `30 ms` (512 samples).

WebRTC VAD algorithm is extremely fast and pretty good at separating noise from silence, but pretty poor at separating speech from noise.

Picovoice VAD is good overall, but we were able to surpass it in quality (eof 2021).

![Vs_competitors](https://user-images.githubusercontent.com/36505480/145564194-bb49754e-2cd5-40ad-98f4-b15056c32b57.png)

#### Silero VAD Vs Old Silero VAD

Parameters: `16000 Hz` sampling rate, `100 ms` (1536 samples) for new VAD models, `250 ms` (4000 samples) for the old ones.

As you can see, there was a huge jump in the model's quality. **Silero Big model** is not publicly available, please contact us if you are interested in it.

![Vs_old](https://user-images.githubusercontent.com/36505480/145564236-7344af32-423d-486f-97c1-b7dcd5eb3ebc.png)

#### Sample Rate Comparison

![Diff_sr](https://user-images.githubusercontent.com/36505480/145564266-7b6fb8ed-0cdc-4f06-9a98-aeef14fc1143.png)

#### Chunk Size Comparison

![Diff_chunk_size](https://user-images.githubusercontent.com/36505480/145564274-49f59d5a-ed66-4d46-af09-6668f71e8dfc.png)