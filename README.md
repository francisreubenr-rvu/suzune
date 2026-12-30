<p align="center">
  <img src="docs/images/banner.webp" alt="suzune. Press a key, speak, and get clean text in any app. You say: um so I think we should ship this on friday actually no monday. It types: I think we should ship this on Monday." width="100%">
</p>

Hold a key, talk, and let go. suzune turns what you said into text on your Mac, tidies it with a small language model that also runs on your Mac, and types it into whichever app you're using. No cloud, no account, no telemetry, no subscription.

<p align="center">
  <img src="docs/images/demo.webp" alt="An animated demo. Spoken words appear in a text editor, the filler words are struck out, and the clean sentence takes their place." width="760">
</p>

## How it works

```mermaid
flowchart LR
  A["Hold the key<br/>and talk"] --> B["Speech to text<br/><i>Parakeet TDT 0.6B v2</i>"]
  B --> C["Your own words<br/><i>optional</i>"]
  C --> D["Cleanup<br/><i>Qwen2.5 1.5B</i>"]
  D --> E["Tone<br/><i>optional</i>"]
  E --> F["Typed into<br/>your app"]
```

Everything in that picture runs on your machine. The only download is the two models, once, on first launch.

**Cleanup** drops fillers and stutters, follows your self-corrections and fixes punctuation. You choose how strict it is, from Butler and Casual to Standard, Formal and Oxford. **Tone** can restyle the result as playful, enthusiastic, direct or dramatic, and is off by default.

## How fast it is

Measured on a MacBook with an M1 Pro and 16 GB of memory:

| Step | Time |
|---|---|
| Transcribing 10 seconds of speech | about 400 ms, on the CPU |
| Cleanup | about 260 ms, median |
| Letting go of the key to text on screen | about 1 second |
| Adding a tone | 250 to 300 ms more |

The loaded models use about 2.3 GB of memory. The raw notes are in [docs/spike-results.md](docs/spike-results.md).

## Build it

You need Rust (stable), [Bun](https://bun.sh) and llama.cpp.

```bash
brew install llama.cpp
git clone https://github.com/francisreubenr-rvu/suzune.git
cd suzune
bun install
bun run tauri build                # the .app
bun run tauri build --no-bundle    # just the binary
```

Build with the Tauri command, not plain `cargo build`, because that step packs in the interface.

> [!NOTE]
> The build signs with a certificate called `suzune Dev Signing`. If you don't have one, change `signingIdentity` in `src-tauri/tauri.conf.json`.

On first launch suzune downloads its models and shows the progress. There is nothing to install by hand.

## Permissions

macOS asks for two: Microphone, to hear you, and Accessibility, to type into the app you're using.

## Settings

Open them from the tray icon.

| Setting | Default | What it does |
|---|---|---|
| `shortcut` | `alt+space` | The key you hold to talk |
| `push_to_talk` | `true` | Hold to talk. Turn it off to press once to start and again to stop |
| `injection_method` | `clipboard` | How text is placed: `clipboard` works almost everywhere, `ax` leaves the clipboard alone but some apps don't support it, `type` types it out |
| `cleanup_enabled` | `true` | Tidy the text with the local model |
| `cleanup_model` | `Qwen2.5-1.5B-Instruct-Q4_K_M.gguf` | Which cleanup model to use, from `models_root` |
| `grammar_level` | `standard` | `butler`, `casual`, `standard`, `formal` or `oxford` |
| `tone` | `neutral` | `neutral`, `playful`, `enthusiastic`, `direct` or `dramatic` |
| `personalization_enabled` | `false` | Learn from the mistakes you correct |
| `input_device` | `null` | Always use one microphone, so a nearby iPhone doesn't take over |
| `models_root` | app data folder | Where the models are kept |

**Learning from corrections** is off until you turn it on. suzune then keeps your recent dictations in memory so you can fix a wrong one. Only what you correct is saved, in plain files on your Mac that you can read or clear from Settings.

## What to expect

suzune is early, but it works. It is built and tested on macOS. The code is written with Windows and Linux in mind, and neither has been tried yet.

## Files

```text
src/             the settings, setup and overlay screens (React)
src-tauri/       the app (Rust)
  crates/        audio, speech, voice detection, cleanup and text placement
landing/         the web page, published by GitHub Pages
spikes/          the experiments that chose the models
docs/            research, results and planning notes
```

## Licence and thanks

MIT, see [LICENSE](LICENSE). The models and libraries keep their own licences, listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md): Parakeet is CC-BY-4.0 © NVIDIA and Qwen2.5 is Apache-2.0 © Alibaba Cloud.

suzune adapts several patterns from [Handy](https://github.com/cjpais/Handy) (MIT, © cjpais), including its recording coordinator and its clipboard save, paste and restore.

It is an independent project, not connected to any company named here. The timings are measurements on the author's own hardware and say nothing about other products.
