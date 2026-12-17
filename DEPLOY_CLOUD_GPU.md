# Deploy this ProPainter branch to a Hugging Face Space

This branch prepares the repository's existing SAM 2.1 + ProPainter Gradio interface for a Hugging Face Gradio Space.

## Branch

Use `cloud-gpu-deploy` when creating the Space. The `main` branch is unchanged.

## Create the Space from Android

1. Sign in at https://huggingface.co.
2. Open https://huggingface.co/new-space.
3. Choose a Space name, select **Gradio** as the SDK, and create the Space.
4. In the Space settings, connect/import the GitHub repository `remynopse-del/ProPainter` and select branch `cloud-gpu-deploy` if the GitHub import flow offers branch selection. If it only imports the default branch, use the Space's **Files** page / Git instructions to push this branch to the Space repository.
5. Confirm the Space hardware is a ZeroGPU-compatible free option, if offered. ZeroGPU availability, daily quota, queueing and eligibility can change; do not select paid hardware unless you deliberately choose to pay.
6. Wait for the Space build to finish, then open its app.

The root README contains the Gradio Space metadata and points to the existing app at `web-demos/hugging_face/app.py`. Root `requirements.txt` includes the app's Gradio, SAM 2.1 and PyTorch dependencies.

## Process the clip

1. Upload the MP4 and press **Load Video**.
2. On the preview frame, click the flare-covered region; add enough positive clicks to cover the bright area and the parts of the people that must be removed.
3. Press **Add Mask**, then **Step 3: Video Segmentation** to propagate the mask.
4. Inspect the propagated mask across the clip. Correct it if it misses flare regions or eats too much of the people.
5. Run **Step 4: Video Inpainting** and download the result.

The app rejects videos longer than 500 frames. The supplied clip is about 450 frames, so it is within that frame-count limit.

## Important limitations

- This app uses ProPainter to fill masked pixels from temporal context. It does not guarantee faithful generative reconstruction of body parts that are completely obscured.
- The app's README notes that outputs are saved without audio. The original audio must be muxed back into the result afterward.
- Free ZeroGPU capacity is shared and may be queued, unavailable, or subject to changing quotas. A successful GitHub commit does not mean the Space has built or processed a video.
- Model checkpoints are downloaded at runtime/build time and require network access from the Space.
- This deployment configuration has not yet been built or tested on a live Hugging Face Space.

## License

Review the upstream NTU S-Lab license and the SAM 2 license before redistribution or public hosting. This branch does not change those licenses.
