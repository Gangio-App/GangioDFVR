# GangioDFVR

**Gangio Deep Filter Voice Reducer**: the noise suppression behind the **Enhanced** setting in [Gangio](https://github.com/Gangio-App)'s voice calls. It keeps your voice and drops chewing, typing and background noise. It runs on the user's own device, in the browser and in the desktop app.

> Built on **[DeepFilterNet3](https://github.com/Rikorose/DeepFilterNet)** by Hendrik Schröter and co-authors. The noise removal is their work. See [Credits](#credits).

## How it works

1. **Level matching** gently brings quiet microphones to the loudness the filter works best at, and undoes it afterwards.
2. **DeepFilterNet3** takes the noise out.
3. **A voice gate** listens to what is left and opens only for speech. Chewing is loud and close to the mic, so a gate that looks at volume lets it through. This one asks RNNoise's voice detector instead.

Sound goes through in 10 ms frames at 48 kHz.

## Files

| File | What it is |
| --- | --- |
| `denoise.bin` | The filter and its model, gzipped WebAssembly (11 MB) |
| `denoiser.worklet.js` | The AudioWorklet: level matching, voice gate and speed check |
| `crate/` | The Rust source of `denoise.bin` |
| `NOTICE.md` | Licenses of the open source parts |

## Using it

```js
const packed = await fetch("denoise.bin");
const bytes = await new Response(packed.body.pipeThrough(new DecompressionStream("gzip"))).arrayBuffer();
const module = await WebAssembly.compile(bytes);

const ctx = new AudioContext({ sampleRate: 48000 }); // no other rate works
await ctx.audioWorklet.addModule("denoiser.worklet.js");
const node = new AudioWorkletNode(ctx, "gangio-denoiser", {
  processorOptions: { module },
  outputChannelCount: [1],
  channelCount: 1,
  channelCountMode: "explicit",
});
node.port.onmessage = ({ data }) => console.log(data);
```

Messages from the node:

| `type` | Meaning |
| --- | --- |
| `ready` | It can take sound |
| `voice` | The gate changed, see `open` |
| `speed` | Share of real time in use, see `share` |
| `slow` | This device can't keep up: use a lighter filter |
| `failed` | It didn't start, see `error` |

Send `"stop"` to the port when you're done.

## Rebuilding

Needs git and Rust. A full build took over an hour on an old laptop.

```sh
rustup target add wasm32-unknown-unknown
bash crate/build.sh
```

## Numbers

Measured with recordings from FSD50K: chewing 28 dB quieter, typing 20 dB quieter (filter alone), about 97% of speech kept, about 94% while someone chews at the same time, about 61 ms of added delay.

It is not perfect: chewing *while* talking can partly come through, and other people's voices are not removed.

The Gangio web app ships its own copy of these files in `packages/client/components/rtc/denoise`. After a change here, copy them there.

## Credits

GangioDFVR stands on other people's work. Thank you to everyone below.

| Project | By | Where we use it | License |
| --- | --- | --- | --- |
| [DeepFilterNet3](https://github.com/Rikorose/DeepFilterNet) | Hendrik Schröter, Tobias Rosenkranz, Alberto N. Escalante-B. and Andreas Maier | The noise removal itself: its code (`libDF`) and its trained model are inside `denoise.bin`, called from `crate/src/lib.rs` | MIT or Apache-2.0 |
| [RNNoise](https://gitlab.xiph.org/xiph/rnnoise) | Jean-Marc Valin, Mozilla and the Xiph.Org Foundation | The model that tells the voice gate whether someone is speaking | BSD-3-Clause |
| [nnnoiseless](https://github.com/jneem/nnnoiseless) | Joe Neeman | The Rust version of RNNoise we build in, called from `crate/src/lib.rs` | BSD-3-Clause |
| [tract](https://github.com/sonos/tract) | Mathieu Poumeyrol, Sonos and contributors | Runs the DeepFilterNet3 model inside `denoise.bin` | MIT or Apache-2.0 |
| [FSD50K](https://zenodo.org/records/4060432) | Eduardo Fonseca, Xavier Favory, Jordi Pons, Frederic Font and Xavier Serra, with recordings from [Freesound](https://freesound.org) users | The recordings we tuned and measured with. None of them are in this repository | Creative Commons, per recording |

What we added: the voice gate, the level matching, the speed check and the WebAssembly packaging.

The full license texts and every other library inside `denoise.bin` are in [NOTICE.md](NOTICE.md).

If you use this in research, cite the DeepFilterNet authors:

```bibtex
@inproceedings{schroeter2023deepfilternet3,
  title = {{DeepFilterNet}: Perceptually Motivated Real-Time Speech Enhancement},
  author = {Schröter, Hendrik and Rosenkranz, Tobias and Escalante-B., Alberto N. and Maier, Andreas},
  booktitle = {INTERSPEECH},
  year = {2023},
}
```
