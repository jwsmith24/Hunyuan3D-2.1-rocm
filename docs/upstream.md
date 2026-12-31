# The original Hunyuan3D-2.1

What is still useful from Tencent's documentation. For news, benchmarks and community links see
[their repository](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1) and the
[technical report](https://arxiv.org/pdf/2506.15442).

## The models

| Model | What it does | Size | Memory, by upstream's figures |
|---|---|---|---|
| [Hunyuan3D-Shape-v2-1](https://huggingface.co/tencent/Hunyuan3D-2.1/tree/main/hunyuan3d-dit-v2-1) | Picture to shape | 3.3B | 10 GB |
| [Hunyuan3D-Paint-v2-1](https://huggingface.co/tencent/Hunyuan3D-2.1/tree/main/hunyuan3d-paintpbr-v2-1) | Shape and picture to PBR textures | 2B | 21 GB; [less in this fork](amd.md#memory-and-speed) |

![How the two stages fit together](../assets/images/pipeline.png)

## Using it from Python

`demo.py` is the shortest complete example, and `demo_rocm.py` the same with the fast settings for AMD.

## Gradio app

A web page for trying it out. We haven't run it with this fork.

```bash
python gradio_app.py --low_vram_mode     # http://localhost:8080
```

## On NVIDIA cards

Upstream tested Python 3.10 with PyTorch 2.5.1 and CUDA 12.4, and builds two extensions. This fork uses its own
replacements when they aren't built.

```bash
pip install torch==2.5.1 torchvision==0.20.1 torchaudio==2.5.1 --index-url https://download.pytorch.org/whl/cu124
pip install -r requirements.txt
(cd hy3dpaint/custom_rasterizer && pip install -e .)
(cd hy3dpaint/DifferentiableRenderer && bash compile_mesh_painter.sh)
wget https://github.com/xinntao/Real-ESRGAN/releases/download/v0.1.0/RealESRGAN_x4plus.pth -P hy3dpaint/ckpt
```

### Docker

`docker/Dockerfile` is for NVIDIA cards too, and downloads **Tencent's repository, not this fork**. It takes over an hour to
build and more than 70 GB.

```bash
cd docker && docker build -t hunyuan3d21:latest .
docker run -it --name hy3d21 -p 7860:7860 --gpus all hunyuan3d21 python gradio_app.py --port 7860
docker start -a hy3d21     # after the first time
```

## Credits

We would like to thank the contributors to
the [TripoSG](https://github.com/VAST-AI-Research/TripoSG), [Trellis](https://github.com/microsoft/TRELLIS),  [DINOv2](https://github.com/facebookresearch/dinov2), [Stable Diffusion](https://github.com/Stability-AI/stablediffusion), [FLUX](https://github.com/black-forest-labs/flux), [diffusers](https://github.com/huggingface/diffusers), [HuggingFace](https://huggingface.co), [CraftsMan3D](https://github.com/wyysf-98/CraftsMan3D), [Michelangelo](https://github.com/NeuralCarver/Michelangelo/tree/main), [Hunyuan-DiT](https://github.com/Tencent-Hunyuan/HunyuanDiT), and [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) repositories, for their open research and
exploration.

The texture model is built on [RomanTex](https://github.com/oakshy/RomanTex) and
[MaterialMVP](https://github.com/ZebinHe/MaterialMVP/).

## Citing it

```bibtex
@misc{hunyuan3d2025hunyuan3d,
    title={Hunyuan3D 2.1: From Images to High-Fidelity 3D Assets with Production-Ready PBR Material},
    author={Tencent Hunyuan3D Team},
    year={2025},
    eprint={2506.15442},
    archivePrefix={arXiv},
    primaryClass={cs.CV}
}

@misc{hunyuan3d22025tencent,
    title={Hunyuan3D 2.0: Scaling Diffusion Models for High Resolution Textured 3D Assets Generation},
    author={Tencent Hunyuan3D Team},
    year={2025},
    eprint={2501.12202},
    archivePrefix={arXiv},
    primaryClass={cs.CV}
}

@misc{yang2024hunyuan3d,
    title={Hunyuan3D 1.0: A Unified Framework for Text-to-3D and Image-to-3D Generation},
    author={Tencent Hunyuan3D Team},
    year={2024},
    eprint={2411.02293},
    archivePrefix={arXiv},
    primaryClass={cs.CV}
}

@article{feng2025romantex,
  title={RomanTex: Decoupling 3D-aware Rotary Positional Embedded Multi-Attention Network for Texture Synthesis},
  author={Feng, Yifei and Yang, Mingxin and Yang, Shuhui and Zhang, Sheng and Yu, Jiaao and Zhao, Zibo and Liu, Yuhong and Jiang, Jie and Guo, Chunchao},
  journal={arXiv preprint arXiv:2503.19011},
  year={2025}
}

@article{he2025materialmvp,
  title={MaterialMVP: Illumination-Invariant Material Generation via Multi-view PBR Diffusion},
  author={He, Zebin and Yang, Mingxin and Yang, Shuhui and Tang, Yixuan and Wang, Tao and Zhang, Kaihao and Chen, Guanying and Liu, Yuhong and Jiang, Jie and Guo, Chunchao and Luo, Wenhan},
  journal={arXiv preprint arXiv:2503.10289},
  year={2025}
}
```
