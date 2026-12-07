# EarTikl MusicGen API

Send one prompt or a small batch. For each prompt, the service runs Meta’s pretrained MusicGen, saves a WAV, and uploads it to Cloudinary. The response contains links you can open in a browser. [run.py](run.py) starts the Flask app with Waitress, and [routes.py](app/routes.py) handles requests and uploads.

## Pick a route

| Route | Model and options |
| --- | --- |
| `GET /` | Returns a greeting. Use this to check the server before trying a model download. |
| `POST /generate/MUSIC_GEN` | The [Transformers path](app/audio_gen.py) defaults to `facebook/musicgen-small`. Set `token_len` to change the generation limit. It defaults to 256 new tokens. |
| `POST /generate/AUDIO_CRAFT` | The [AudioCraft path](app/audio_craft.py) defaults to MusicGen `small`. Set `duration` to choose the length in seconds. It defaults to 10. |

Both routes take a JSON `prompts` array and respond with a JSON `urls` array. To try a different model, pass `model_name` in the query string using the model names accepted by that route.

## Set up the server

Use Linux, Python 3.10, Git, and FFmpeg. [requirements.txt](requirements.txt) records the original environment, including PyTorch 2.1 and CUDA 12.1 packages. An NVIDIA GPU makes inference more practical. The Transformers path also has a CPU fallback. The service downloads weights from Hugging Face on the first request unless they’re already cached.

In your local copy of [app/config.py](app/config.py), replace the Cloudinary settings and the `TEMP_DIR` assignment with environment-backed values.

```python
import os

import cloudinary

cloudinary.config(
    cloud_name=os.environ["CLOUDINARY_CLOUD_NAME"],
    api_key=os.environ["CLOUDINARY_API_KEY"],
    api_secret=os.environ["CLOUDINARY_API_SECRET"],
    secure=True,
)
TEMP_DIR = os.environ["EARTIKL_TEMP_DIR"]
```

Use an empty directory just for generated audio. The Transformers path removes files from it before saving new results, and both paths can reuse filenames when prompts match.

```bash
export CLOUDINARY_CLOUD_NAME='<your-cloud-name>'
export CLOUDINARY_API_KEY='<your-api-key>'
export CLOUDINARY_API_SECRET='<your-api-secret>'
export EARTIKL_TEMP_DIR="$PWD/.eartikl-wavs/"
mkdir -p "$EARTIKL_TEMP_DIR"

python3.10 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
waitress-serve --listen=127.0.0.1:8080 run:app
```

If the Spring catalog is already on port 8080, use 8081 here and in the request below. Keep this service on localhost while trying it. The routes don’t require authentication.

## Try a five-second clip

```bash
curl 'http://127.0.0.1:8080/generate/AUDIO_CRAFT?duration=5' \
  -H 'Content-Type: application/json' \
  --data '{"prompts":["Slow jazz piano with brushed drums"]}'
```

Open the first URL in the response to hear the clip. Python syntax compilation passed locally. The environment setup, model request, and upload example were checked against the source.

## Model and code

We use Meta’s [MusicGen Small](https://huggingface.co/facebook/musicgen-small). The requirements pin [AudioCraft v1.3.0](https://github.com/facebookresearch/audiocraft/commit/72cb16f9fb239e9cf03f7bd997198c7d7a67a01c). AudioCraft’s [code is MIT](https://github.com/facebookresearch/audiocraft/blob/72cb16f9fb239e9cf03f7bd997198c7d7a67a01c/LICENSE) and its [weights are CC BY-NC 4.0](https://github.com/facebookresearch/audiocraft/blob/72cb16f9fb239e9cf03f7bd997198c7d7a67a01c/LICENSE_weights). The Flask wrapper has no top-level licence file of its own.
