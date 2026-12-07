# EarTikl MusicGen API

A standalone Flask prototype for text-to-music inference using Meta's pretrained MusicGen. A request supplies a list of prompts. The service writes WAVs to disk, uploads them to Cloudinary as video resources, and returns their delivery URLs. It has no training loop, catalog writes, model evaluation, or verified end-to-end connection to the player.

## Entry points

[run.py](run.py) creates the Flask app and serves it with Waitress on port 8080. [app/routes.py](app/routes.py) defines the HTTP contract.

| Route | Implementation and defaults |
| --- | --- |
| `GET /` | Returns a greeting. This checks Flask routing only. |
| `POST /generate/MUSIC_GEN` | [Transformers](app/audio_gen.py) loads `facebook/musicgen-small` by default. Query parameters are `token_len` (256 by default, passed as `max_new_tokens`) and `model_name` (Hugging Face model ID). |
| `POST /generate/AUDIO_CRAFT` | [AudioCraft](app/audio_craft.py) loads MusicGen `small` by default. Query parameters are `duration` (10 seconds by default) and `model_name` (an AudioCraft model name). |

Both POST routes take a JSON `prompts` array and return `{"urls": [...]}` after upload. Despite the `AUDIOGEN_MODEL` configuration name, both routes use MusicGen. [app/01_tag_score.py](app/01_tag_score.py) is an independent MIDI-tagging example using MAIDI, which is outside the web service and absent from its requirements.

## Local setup

[requirements.txt](requirements.txt) records a Linux-oriented environment with PyTorch and torchaudio 2.1, CUDA 12.1 packages, Transformers 4.41, AudioCraft, Flask, and Cloudinary. Start with Linux, Python 3.10 as a reproduction baseline, Git, and FFmpeg. For practical inference, use an NVIDIA GPU with a compatible driver and enough memory for the selected model. The Transformers path falls back to CPU when CUDA is unavailable. Model weights and processor files download from Hugging Face on first use unless already cached. The production-sized request limits and performance are unspecified.

Use a dedicated writable directory with a trailing slash. The Transformers path removes existing files from that directory before writing its results. Both generators reuse filenames derived from prompts, so concurrent use of one directory is unsafe.

The checked-in [app/config.py](app/config.py) hardcodes the Cloudinary configuration. In a private local copy, replace that configuration block with the following before starting. Keep the model defaults and other settings.

```python
import os

cloudinary.config(
    cloud_name=os.environ["CLOUDINARY_CLOUD_NAME"],
    api_key=os.environ["CLOUDINARY_API_KEY"],
    api_secret=os.environ["CLOUDINARY_API_SECRET"],
    secure=True,
)
TEMP_DIR = os.environ.get("EARTIKL_TEMP_DIR", "/var/tmp/mugen/")
```

Replace the original `TEMP_DIR` assignment with the line above. Use your own Cloudinary account with upload access.

```bash
python3.10 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt

export CLOUDINARY_CLOUD_NAME='<your-cloud-name>'
export CLOUDINARY_API_KEY='<your-api-key>'
export CLOUDINARY_API_SECRET='<your-api-secret>'
export EARTIKL_TEMP_DIR="$PWD/.eartikl-wavs/"
mkdir -p "$EARTIKL_TEMP_DIR"
waitress-serve --listen=127.0.0.1:8080 run:app
```

Use `127.0.0.1:8081` instead when Spring is already on 8080. In another terminal:

```bash
curl http://127.0.0.1:8080/
curl 'http://127.0.0.1:8080/generate/AUDIO_CRAFT?duration=5' \
  -H 'Content-Type: application/json' \
  --data '{"prompts":["A mellow piano trio with brushed drums"]}'
```

Local Python syntax compilation passed for `app/` and `run.py`. Installation, server startup, inference, and upload are documented from inspection. There are no checked-in tests or deployment workflows. The server has no authentication and allows cross-origin requests broadly.

## Upstream and terms

[Meta AudioCraft](https://github.com/facebookresearch/audiocraft) is pinned to the [v1.3.0 release commit](https://github.com/facebookresearch/audiocraft/commit/72cb16f9fb239e9cf03f7bd997198c7d7a67a01c). Upstream distributes AudioCraft code under [MIT](https://github.com/facebookresearch/audiocraft/blob/72cb16f9fb239e9cf03f7bd997198c7d7a67a01c/LICENSE) and its model weights under [CC BY-NC 4.0](https://github.com/facebookresearch/audiocraft/blob/72cb16f9fb239e9cf03f7bd997198c7d7a67a01c/LICENSE_weights). See the [MusicGen small model card](https://huggingface.co/facebook/musicgen-small) and [MusicGen paper](https://arxiv.org/abs/2306.05284). This repository has no top-level licence file for its Flask wrapper.
