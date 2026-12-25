# Blender Object Replacer · Tripo

**English** · [繁體中文](README.zh-TW.md) · [Setup guide](SETUP.en.md) · [Download ZIP](https://github.com/yixuanzona/Blender-Object-Replacer-Tripo/archive/refs/heads/main.zip)

**Replace objects in your open Blender scene with AI-generated 3D models.** Give Codex a reference image, name the objects to replace, and tell it what to keep. Tripo Studio generates textured models. Through Blender MCP, Codex imports each model and matches its position, scale and rotation to the object it replaces.

You can swap a rough blockout for a finished model, replace an earlier AI result, or build a new scene from a single image. Codex handles the export from Tripo and import into Blender, so you can review the result in your own scene without moving files by hand.

![Blender viewport demo showing the reconstructed scene from several angles](examples/demo.webp)

[Watch the full demo in MP4](https://raw.githubusercontent.com/yixuanzona/Blender-Object-Replacer-Tripo/main/examples/demo.mp4) · 16 seconds · 1600 × 1152 · 7 MB

## What you control

- **Replace only what you choose.** Keep your camera, lights and effects. Once the replacement passes inspection, Codex hides the original in both the viewport and the render so you can bring it back.
- **Review before spending credits.** Check each image, adjust the model and face target, then approve one test or a batch. Approving a cutout alone never starts generation.
- **Edit each object separately.** Move one model, change its material or regenerate just that piece. Matching objects can share one mesh.

## Example · Rebuilding a washbasin scene

| Original illustration | Blender render |
| :---: | :---: |
| ![A tiled washbasin surrounded by flowers, with two goldfish in the water](examples/reference.png) | ![Blender reconstruction from the reference camera angle](examples/blender.png) |

In this example, the basin, flowers and fish are separate assets. You can replace the basin while keeping the water and light flecks in the scene. These are three of the images prepared for generation.

| Basin and faucet | Rear flowers | Goldfish |
| :---: | :---: | :---: |
| ![Basin with the hidden interior filled in](examples/basin.png) | ![A cluster of blue flowers and trailing leaves](examples/flowers.png) | ![A single orange goldfish isolated from the illustration](examples/goldfish.png) |

The flowers hide part of the rim in the reference. Filling that gap in the basin image lets you move the flowers later without leaving a flower-shaped patch on the sink. The two fish use one model, duplicated and rotated in Blender.

## Try your first replacement

1. Download and unzip the repository. Copy [`skills/blender-object-replacer-tripo`](skills/blender-object-replacer-tripo/) into `~/.agents/skills/`. Check that `~/.agents/skills/blender-object-replacer-tripo/SKILL.md` exists.
2. Follow the [setup guide](SETUP.en.md) to connect Codex to Tripo Studio and Blender through MCP. Open your target scene in Blender.
3. Attach a reference image in Codex. In this **example prompt**, replace `Chair_01` with an object name from your Blender Outliner.

> Use $blender-object-replacer-tripo to replace Chair_01 in my open Blender scene with the chair in this image. Keep the table, camera and lights unchanged. Show me the cutout and settings before uploading. Test one chair only and leave the file unsaved.

Already have a 3D model? Provide the file and ask Codex to skip generation. For cutouts alone, you only need Codex and a compatible image editor. Type `Start $blender-object-replacer-tripo` to see all six modes.

## How a replacement works

1. **Check the scene.** Codex shows generation defaults alongside your changes, checks the connections and identifies the target object. It records the original placement and what must stay untouched.
2. **Review the image.** Codex isolates the object at the original angle and fills areas hidden by other objects. Compare it with the reference, then approve it or request changes.
3. **Approve the job.** Check the exact input file, model, face target, texture size, job count and any available cost estimate. Tripo generation and export may use credits. Only explicit approval starts the upload.
4. **Inspect the replacement.** Codex exports the generated model, imports it into the open scene and aligns it. Check the result from several angles before approving more objects. Blender changes stay unsaved by default.

## Settings and practical tips

| Goal | What to try |
| --- | --- |
| Keep the illustrated look | Start with 8K textures, delighting off and PBR off. If shadows look too dark, compare the texture with the lit render. The same shadow may appear in both. |
| Keep the scene responsive | Start with single-image H3.5 HD and detailed geometry. Set face targets per object. Reduce texture size to 2K or 4K for distant props. Check actual triangle counts after import. |
| Keep moving parts editable | By default, part generation and quad output are off. If a door needs to open, prepare the door and frame as separate objects. The default export is USDZ. GLB is an alternative. |

**Test one object before a batch.** Pick a feature that needs to stay open, such as a mug handle. Rotate the model in Blender. Can you see through the handle from the side? If the hole is filled in, check the cutout before generating the rest.

**Check hidden surfaces.** A single image gives no direct view of the back or underside. Inspect those areas before animating the camera. If you resume later, ask Codex to check existing Tripo task IDs before submitting another job.

See the [full settings](skills/blender-object-replacer-tripo/SKILL.md) for MCP fields and limitations. The skill targets private visibility and AI completion off. If either is essential, ask Codex to verify it before upload.

## Contributors

[@yixuanzona](https://github.com/yixuanzona) · Project creator, workflow design and Blender demo
