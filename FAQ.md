- #### Are Mobile / Edge / ARM supported?

    ONNX model supports Mobile / Edge / ARM cases (16000 Hz sampling rate only)

- #### Are sampling rates other than 8000 Hz and 16000 Hz supported?

    JIT model supports both `8000` and `16000` Hz, ONNX model supports `16000` Hz only. Although other values are not directly supported, multiply of `16000` (e.g. `32000` or `48000`) are casted to `16000` inside models! 
![image](https://user-images.githubusercontent.com/36505480/146921845-ff5a60d8-257a-4aa5-9b6a-bfb510891162.png)