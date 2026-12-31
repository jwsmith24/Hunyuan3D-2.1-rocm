# Training

From upstream, and not tried with this fork. The example settings are for NVIDIA cards.

## 1. Prepare the data

Skip this to try training: `hy3dshape/tools/mini_trainset` has 8 prepared shapes, and `hy3dpaint/train_examples` one
textured example.

Rendering needs Blender 4.1, with three packages in Blender's own Python. On a Mac:

```bash
/Applications/Blender.app/Contents/Resources/4.1/python/bin/python3.11 -m pip install OpenEXR Imath opencv-python
```

In `hy3dshape/tools`, set the four variables at the top of `pipeline.sh` (`INPUT_FILE`, `OUTPUT_FOLDER`, `NAME`,
`BLENDER_PATH`) and run `bash pipeline.sh`. It does two things, which you can also run yourself from that folder:

```bash
# Render the pictures the shape model learns from. Without --geo_mode: the views and material maps for textures.
$BLENDER_PATH -b -P render/render.py -- --object $INPUT_FILE --geo_mode --resolution 512 --output_folder $OUTPUT_FOLDER

# Make the mesh watertight and sample points from it
python3 watertight/watertight_and_sample.py --input_obj $INPUT_MESH --output_prefix $OUTPUT_NAME
```

## 2. Train the shape model

Each shape needs this:

```
dataset/preprocessed/{uid}
├── geo_data
│   ├── {uid}_sdf.npz
│   ├── {uid}_surface.npz
│   └── {uid}_watertight.obj
└── render_cond
    ├── 000.png ... 023.png
    ├── mesh.ply
    └── transforms.json
```

In `hy3dshape`, run `bash train_demo.sh`. It expects one machine with 8 cards; the number of cards, the config and the
output folder are set at the top. There are two configs in `configs/`: `mini-overfitting` for a trial on the small set, and
`finetuning`.

## 3. Train the texture model

Each example needs this, and `examples.json` lists them:

```
001/
├── render_tex/                  # for each view, 000, 001, ...
│   ├── 000.png                  # the finished picture
│   ├── 000_albedo.png           # color without light
│   ├── 000_mr.png               # metallic and roughness, in R and G
│   ├── 000_normal.png
│   ├── 000_pos.png              # position
│   └── transforms.json          # cameras
└── render_cond/                 # the same views under different light, at least two kinds
    ├── 000_light_AL.png         # area light
    ├── 000_light_ENVMAP.png     # surroundings
    └── 000_light_PL.png         # point light
```

In `hy3dpaint`:

```bash
python3 train.py --base cfgs/hunyuan-paint-pbr.yaml --name overfit --logdir logs/
```

## What is in the sample files

Everything is `float16`. Points are XYZ, and surface points are XYZ and normal.

| File | Arrays | What they are |
|---|---|---|
| `_surface.npz` | `random_surface`, `sharp_surface` | Points all over the surface, and near sharp edges. |
| `_sdf.npz` | `vol_points`, `vol_label` | Points anywhere in space, and their distance to the surface. |
| | `random_near_points`, `random_near_label` | The same, near the surface. |
| | `sharp_near_points`, `sharp_near_label` | The same, near sharp edges. |

Distances are positive outside, negative inside and zero on the surface.
