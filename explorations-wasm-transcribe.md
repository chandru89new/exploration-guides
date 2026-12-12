# Packaging audio transcription as WASM to ship in the browser

This note was written on 2026-12-12. It records what I found when I looked for
ways to run audio transcription inside the browser using WebAssembly (WASM).

The short answer is that there are several working ways to do this, and four of
them are documented well enough to build on today.

## How the research was done

The web search tool returned no results for every query, so I read the project
pages directly instead. Every claim below links to the page it came from. Where
I could not find a source, I say so.

## A concrete example first

The shortest working version I found is Transformers.js running Whisper. Its
guide shows this as the whole program
([WebGPU guide](https://huggingface.co/docs/transformers.js/guides/webgpu)):

```js
import { pipeline } from "@huggingface/transformers";

const transcriber = await pipeline(
  "automatic-speech-recognition",
  "onnx-community/whisper-tiny.en",
  { device: "webgpu" },
);
const output = await transcriber(url);
```

If you leave out `device: "webgpu"`, the same code runs on the CPU through
WASM, which is the default in the browser
([Transformers.js docs](https://huggingface.co/docs/transformers.js/index)).

The general pattern is the same across all the options. You ship a small
runtime compiled to WASM, you ship the model weights as a separate large file,
and the audio never leaves the user's machine.

## The four options

| Option | What you ship | Best suited to | Limits stated by the source |
| --- | --- | --- | --- |
| **whisper.cpp WASM** | The C++ Whisper code compiled with Emscripten, plus a model file | Whisper on plain CPU with no other dependencies | Roughly 2 to 3 times faster than real time for `tiny` and `base`, models only up to `small`, audio capped at 120 seconds in the example, and the `tiny` model is 74 MB ([README](https://github.com/ggml-org/whisper.cpp/tree/master/examples/whisper.wasm)) |
| **Transformers.js** | An npm package that runs ONNX models through ONNX Runtime Web | The quickest start, with a choice of WASM or the GPU | WebGPU reached about 85% of users as of March 2026, so you need the WASM path as a fallback ([WebGPU guide](https://huggingface.co/docs/transformers.js/guides/webgpu)) |
| **sherpa-onnx WASM** | A 10 MB `.wasm` file plus a model data file | Live transcription while the person is speaking, with many model families | You build it yourself with Emscripten, and the example model data file is 199 MB ([build page](https://k2-fsa.github.io/sherpa/onnx/wasm/build.html)) |
| **Moonshine** | The `@moonshine-ai/moonshine-wasm` npm package | Low-delay live transcription from the microphone | Speech to text covers only ten languages: English, Spanish, German, Mandarin, Japanese, Korean, Vietnamese, Tagalog, Ukrainian and Arabic ([README](https://github.com/moonshine-ai/moonshine), [quickstart](https://moonshine-voice.readthedocs.io/en/latest/quickstart/)) |

### A fifth route: ONNX Runtime Web with your own model

You can also use ONNX Runtime Web directly with your own model. Its docs say
the WASM backend supports every ONNX operator, while the GPU backends support
only a subset
([ONNX Runtime Web tutorial](https://onnxruntime.ai/docs/tutorials/web/)).
This matters if you have your own trained model, because exporting it to ONNX
is the step that makes it runnable in the browser.

## Notes on each option

### whisper.cpp WASM

- The build uses Emscripten, and the commands are `emcmake cmake ..` followed
  by `make -j`
  ([README](https://github.com/ggml-org/whisper.cpp/tree/master/examples/whisper.wasm)).
- By default the WASM code is embedded inside the main JavaScript file as
  base64 text. Passing `-DWHISPER_WASM_SINGLE_FILE=OFF` produces a separate
  `libmain.wasm` file instead (same README).
- The build needs a browser that supports 128-bit WASM SIMD (same README).
- Only the greedy decoding strategy is supported, and both transcription and
  translation work (same README).
- The model is large enough that the example asks the user to load it into the
  page by hand (same README).

### Transformers.js

- It runs models through ONNX Runtime, and it supports the
  `automatic-speech-recognition` task
  ([docs](https://huggingface.co/docs/transformers.js/index)).
- The `dtype` option picks how much the model weights are compressed. The
  choices include `fp32` (the default on WebGPU), `fp16`, `q8` (the default on
  WASM) and `q4` (same docs).
- The examples repository contains `realtime-whisper-webgpu`,
  `whisper-word-timestamps`, `moonshine-web` and `voxtral-webgpu`
  ([repository](https://github.com/huggingface/transformers.js-examples)).

### sherpa-onnx WASM

- The build script is `./build-wasm-simd-asr.sh`, and the model files are
  placed in `wasm/asr/assets` before building, so the model is packed into the
  output ([build page](https://k2-fsa.github.io/sherpa/onnx/wasm/build.html)).
- The example build produces a 10 MB `.wasm` file, a 90 KB JavaScript file and
  a 199 MB `.data` file that holds the model (same build page).
- The example model handles Chinese and English only, and other models can be
  swapped in from the project's model releases (same build page).
- The project's docs list many model families, including Whisper, Moonshine,
  SenseVoice, Paraformer, NeMo and Vosk
  ([WebAssembly docs](https://k2-fsa.github.io/sherpa/onnx/wasm/index.html)).
  I did not check which of these work in the WASM build specifically.

### Moonshine

- It installs with `npm install @moonshine-ai/moonshine-wasm`, or it can be
  imported straight from a CDN
  ([quickstart](https://moonshine-voice.readthedocs.io/en/latest/quickstart/)).
- The API is a `MicTranscriber` object with `onText` for text that is still
  changing and `onLine` for finished lines (same quickstart).
- The code and most models are under the MIT licence. The exception is the
  older non-streaming models for languages other than English, which are under
  a non-commercial licence
  ([README](https://github.com/moonshine-ai/moonshine)).

## Things to plan for

- **Model size is the main cost.** The runtime is small (10 MB for
  sherpa-onnx), but the weights run from 74 MB to about 200 MB in the examples
  above. Transformers.js recommends smaller compressed versions of a model for
  the browser, and it uses 8-bit weights by default on WASM
  ([docs](https://huggingface.co/docs/transformers.js/index)).
- **Speed on CPU is limited.** The whisper.cpp figure of 60 seconds of audio in
  20 to 30 seconds is for the two smallest models, so larger and more accurate
  models need the GPU path
  ([README](https://github.com/ggml-org/whisper.cpp/tree/master/examples/whisper.wasm)).
- **Multi-threaded WASM needs special server headers.** I am saying this from
  memory and none of the pages I read state it, so please treat it as something
  to check before relying on it.

## Precedents

Each project has a public running demo, which is the closest thing to a
precedent I found.

- whisper.cpp has a live demo at
  [ggml.ai/whisper.cpp](https://ggml.ai/whisper.cpp/).
- sherpa-onnx hosts several demos on
  [Hugging Face Spaces](https://k2-fsa.github.io/sherpa/onnx/wasm/index.html).
- The Transformers.js examples repository contains working apps for Whisper and
  Moonshine
  ([repository](https://github.com/huggingface/transformers.js-examples)).

I did not look through the local projects for earlier attempts, so I cannot say
whether a precedent exists there.

## What I could not confirm

- I tried to read the vosk-browser project twice and got a 404 both times, so I
  cannot say whether it is still available.
- I did not run any of these options myself. The speed and size figures are the
  ones the projects publish.

## Recommendation

I would start with Transformers.js, because it is an npm install, it gives WASM
and GPU from one code path, and it runs Whisper, which covers far more
languages than Moonshine.

I would move to sherpa-onnx if text needs to appear while the person is still
speaking, or if a model family other than Whisper is needed.
