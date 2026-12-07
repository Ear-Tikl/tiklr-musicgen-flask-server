# EarTikl MusicGen API

Give the API a few prompts and it generates a WAV for each one. Flask uploads the files to Cloudinary and returns their URLs.

| Route | What it uses |
| --- | --- |
| `POST /generate/MUSIC_GEN` | [Transformers](app/audio_gen.py) with `facebook/musicgen-small`. Set `token_len` in the query string to change the generation limit. |
| `POST /generate/AUDIO_CRAFT` | [AudioCraft](app/audio_craft.py) with MusicGen `small`. Set `duration` in the query string to choose the clip length in seconds. |

Both routes take `{"prompts": [...]}` and return `{"urls": [...]}`. See [routes.py](app/routes.py) for defaults and the optional `model_name` override.

## Try a prompt

Use Linux, Python 3.10, Git, and FFmpeg. [The dependency list](requirements.txt) includes PyTorch 2.1 and CUDA 12.1 packages. An NVIDIA GPU is useful for inference, and the Transformers route can fall back to CPU. Expect a model download from Hugging Face on the first run.

In a local copy of [app/config.py](app/config.py), read the three Cloudinary settings from the environment variables below. Set `TEMP_DIR` to a writable directory ending in `/`. Use it only for generated audio because the Transformers route clears its files.

```bash
export CLOUDINARY_CLOUD_NAME='<your-cloud-name>'
export CLOUDINARY_API_KEY='<your-api-key>'
export CLOUDINARY_API_SECRET='<your-api-secret>'
python3.10 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
waitress-serve --listen=127.0.0.1:8080 run:app
```

If Spring is using port 8080, use port 8081 here and in the request.

```bash
curl 'http://127.0.0.1:8080/generate/AUDIO_CRAFT?duration=5' \
  -H 'Content-Type: application/json' \
  --data '{"prompts":["Slow jazz piano with brushed drums"]}'
```

`GET /` checks that Flask is listening. Keep the server local because the routes are unauthenticated. Python syntax compilation passed. The setup and request examples come from the source.

## Model and code

The service uses Meta’s [pretrained MusicGen](https://huggingface.co/facebook/musicgen-small). [AudioCraft v1.3.0](https://github.com/facebookresearch/audiocraft/commit/72cb16f9fb239e9cf03f7bd997198c7d7a67a01c) is pinned in the requirements. The upstream [code is MIT](https://github.com/facebookresearch/audiocraft/blob/main/LICENSE) and [weights are CC BY-NC 4.0](https://github.com/facebookresearch/audiocraft/blob/main/LICENSE_weights). The Flask wrapper has no top-level licence file.
