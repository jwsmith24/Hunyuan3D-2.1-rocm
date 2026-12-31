# The upstream API server

`api_server.py` is Tencent's HTTP server. **We don't use it: it hung on our Windows machine**, and it ignores most of what
you send. Use `demo_rocm.py`, or call the pipelines from Python. This page is for anyone who wants to repair it.

```bash
python api_server.py --port 8081     # interactive docs at http://localhost:8081/docs
python test_api_server.py            # needs the server running on 8081
```

| Endpoint | What it does |
|---|---|
| `GET /health` | Says it is up. |
| `POST /generate` | Makes a model and answers with the `.glb`. |
| `POST /send` | Starts one in the background and answers with a `uid`. |
| `GET /status/{uid}` | `processing`, `texturing`, or `completed` with the model in `model_base64`. |

The body is JSON, with the picture in `image` as base64. `api_models.py` lists the other fields and their limits.

## Known problems

- **Only `image` is used.** `seed`, `texture`, `octree_resolution`, `num_inference_steps`, `guidance_scale`, `num_chunks`
  and `face_count` are checked and then ignored in `model_worker.py`. Every request is textured.
- **`remove_background` does nothing.** The picture is converted to RGBA just before the check for RGB.
- **`/generate` blocks the whole server** until the model is done, `/health` included.
- **`/send` has no queue.** Two requests run on the card at once, because `--limit-model-concurrency` is never applied.
- **`/status` never reports a failure.** It stays on `processing`, or on `texturing` if the textures failed.
- **Starting it empties its save folder**, `gradio_cache` unless you give `--cache-path`.
