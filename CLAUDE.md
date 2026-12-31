# CLAUDE.md

Our fork of Hunyuan3D-2.1 for AMD cards: a picture in, a textured 3D model out. It runs on the
**GPU machine**, a local Windows PC with a 16 GB RX 7800 XT, and a Mac sends it jobs. This page has only what every task needs. Open the rest when it applies.

## Read when

| You are | Read |
|---|---|
| running it, or need its options | `README.md` in the `model-tools` repo (`demo_rocm.py` and `README.md` here, without the server) |
| changing the rasterizer, inpainting, attention or model loading | `docs/amd.md`: what differs from upstream, and how it was checked |
| looking into texture jobs that are slow or out of memory | `docs/texture-memory.md`: what was measured, and the fix to try |
| training, or running it the way Tencent does | `docs/training.md`, `docs/upstream.md` |
| setting up the GPU machine again, or changing its packages | its `SETUP.md` in `model-tools` |

## Rules

- **The server isn't in this repo.** Edit `hunyuan_server.py` in `model-tools`; the GPU machine has a copy. It calls the shape and
  paint pipelines directly. Fixing `api_server.py` or `model_worker.py` here changes nothing we use (`docs/api-server.md` lists what's wrong with them).
- **The Mac can't run the models.** Test logic there with stand-ins, then measure on the GPU machine when `hunyuan health` shows no jobs.
- **Same inputs, same output.** On the GPU machine the same picture and seed gave an identical shape, and the same mesh, picture and seed identical textures. Use that to show a change is harmless.
- **Keep new arguments optional**, with defaults that behave as before: `gradio_app.py` and the demos call the same code.
- **Docs go in `docs/`**, one subject each, linked from the table in `README.md`. Don't repeat one in another.
- **Getting a change onto the GPU machine:** push to `rocm`, then `git pull` there. Each job loads the code afresh, so only a new
  `hunyuan_server.py` needs a restart.
