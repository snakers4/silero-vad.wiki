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
