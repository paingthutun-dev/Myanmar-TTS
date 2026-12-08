# Myanmar-TTS

Myanmar text-to-speech in the browser — no server, no account.

Type Myanmar text, pick a voice, listen, and download WAV.

## How it works

- Voice model: **Nara Mini v1** by Nara Audio (YeeNyunn) — Kokoro-82M fine-tuned for Burmese + English, Apache 2.0. https://huggingface.co/YeeNyunn/nara-mini-v1
- Browser engine: **SagaPyaw** by kowinhtike — Burmese TTS that runs entirely in the browser, ONNX + WASM, Apache 2.0. https://github.com/kowinhtike/SagaPyaw
- Runtime: **ONNX Runtime Web** by Microsoft (MIT), loaded from jsDelivr CDN.
- Voices: Shoon, Thazin, Ko Banyar, Htet Myat — each 181 MB (encoder + decoder), downloaded once from Hugging Face and cached on the device, then works offline.

## Live site

GitHub Pages: https://paingthutun-dev.github.io/Myanmar-TTS/

First use needs Wi-Fi — one voice is 181 MB. After that, it is cached.

## Credits

- Nara Mini v1 — Nara contributors, https://naraaudio.app
- SagaPyaw — kowinhtike
- Kokoro-82M — hexgrad
- ONNX Runtime Web — Microsoft
- Original idea / reference: NC Voice (Next Chapter, Ko Nay) — https://voice.nextchapterkonay.io/
