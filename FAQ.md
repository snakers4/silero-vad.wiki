- #### Are mobile / edge / ARM supported?

    - ONNX [runtime](https://github.com/microsoft/onnxruntime) should have [mobile](https://github.com/microsoft/onnxruntime/tree/master/js/web) / edge / ARM builds (16 kHz sampling rate only for now)
    - PyTorch has `lite` builds for mobile
    - According to users, running ONNX runtime on ARM is easier than PyTorch
    - Also according to users on Android:

      ![image](https://user-images.githubusercontent.com/56832974/145385246-fde47825-f0cb-42c1-bc2e-8608a879848c.png)

   - On Linux x86_64:

      ![image](https://user-images.githubusercontent.com/56832974/146005331-de451488-c1ef-4975-bf5f-f26f212f63d5.png)

- #### Are sampling rates other than 8000 Hz and 16000 Hz supported?

    JIT model supports both `8000` and `16000` Hz, ONNX model supports `16000` Hz only. Although other values are not directly supported, multiples of `16000` (e.g. `32000` or `48000`) are cast to `16000` inside of the JIT model! 

    ![image](https://user-images.githubusercontent.com/36505480/146921845-ff5a60d8-257a-4aa5-9b6a-bfb510891162.png)

- #### How to tune the hyper parameters?

    Though for majority of use cases no tuning is necessary by design, a good start would be to plot probabilities, select the `threshold`, `min_speech_duration_ms`, `window_size_samples` and `min_silence_duration_ms`. See thus [discussion](https://github.com/snakers4/silero-vad/discussions/141) and docstrings for examples.

- #### Which sampling rate and chunk size to choose from?
    
     [This](https://github.com/snakers4/silero-vad/wiki/Quality-Metrics) should give you some idea. Also please see the docstring for some base values. typically anything higher than 16 kHz is not required for speech. The model most likely will have problems with extremely long chunks.

- #### Do models keep state, should chunks be sent sequentially?

     Yes. Though the models were designed for streaming, they can also be used to process long audios. Please see the provided utils, the `jit` model for example has method `model.reset_states()`.

- #### Tensorflow or Tensorflow Lite

     [Link](https://github.com/snakers4/silero-vad/discussions/47).

- #### Papers, datasets, training code, etc
    
     As of this moment, we have not published any of those for lack of time and motivation. For citations and further reading please see links in the README.

- #### Why is JIT model so "large"?

     The JIT model actually contains two separate models in one package, one for 8 kHz, one for 16 kHz. Yes, we tried all of the sensible model sharing variants and arrived at this one after a lot of experiments.

- #### Why are JIT and ONNX model not quantized?

     ONNX supports out-of-the-box [quantization](https://t.me/snakers4/2818), you can just try it. As for JIT - there always were some problems in running the quantized models on ARM / mobile, so we decided to drop quantization support until the ecosystems mature a bit.

- #### Why 8 and 16 kHz?

      8 kHz is standard phone quality, while 16 kHz is usually used for ASR purposes. Theoretically, voice has very few frequencies that cannot be covered by 16 kHz audio, though for TTS 24 kHz or 48 kHz audio still sounds better. 32 kHz and 48 kHz can be easily downsampled to 16 kHz by averaging or omitting some samples.

- #### Why is ONNX model faster? Can your VAD be as fast as WebRTC?

       This is due to ONNX runtime itself. We noticed too that for small input tensors for small models there is a visible speed boost, i.e. 30 - 60%. Our JIT models do not contain modules that can be easily "merged together" (like `ConvBnRelu` for example), so this is kind of unavoidable. As for WebRTC speed, the ONNX model is already at least the same order of magnitude (< 1 ms per chunk), albeit still slower.