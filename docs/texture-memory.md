# Texturing and graphics memory

Known and left alone on purpose (31 December 2026): jobs finish fine at the defaults, 6 views at 512. Don't fix it
unless it causes trouble, or the user asks.

## What was measured

Texturing holds more than the card has while it upscales. From the `memory after ...` lines in the job's log, one
texture, 6 views at 512, GB as PyTorch counts them:

| After | Peak so far, held | Peak so far, in use | Held after release |
|---|---|---|---|
| rendering the views | 10.6 | 9.5 | 7.5 |
| painting | 11.2 | 10.0 | 7.6 |
| upscaling | **17.1** | 12.3 | 7.6 |
| baking | 17.1 | 12.3 | 9.1 |

- The 7.6 that stays is mostly the paint model, which upscaling doesn't need.
- `release_memory` between the steps didn't lower the peak. Shapes made earlier in the same job add only about 0.3.

## What to do

**First, compare a new log with this table.** If the peak now comes from painting, as it may with more views or a higher
resolution, the fix below won't be enough.

**The fix to try, not written or tested yet:** in `Hunyuan3DPaintPipeline.__call__` (`hy3dpaint/textureGenPipeline.py`),
move the paint model to the CPU after painting and before `release_memory("painting")`, and back to the card before the
next painting. It is `self.models["multiview_model"]`: both its `.pipeline` and, if it has one, its `.dino_v2`.

- Expected: a peak of about 10 to 11 held, a few seconds more per texture, and about 7 GB of ordinary memory. Check that
  the machine has that free.
- Test with `-n 2`. Forgetting to move it back only breaks the second texture.
- The textures must stay identical: the same mesh, picture and seed gave the same pixels every time on our RX 7800 XT.
- Upscaling in tiles would also save memory, but changes the textures slightly. Keep it as the second choice.
