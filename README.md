# videofeedback

A mobile-friendly visual feedback studio that uses your device camera to create and record live video loops.

## Live demo

👉 **https://rapjackautomation.github.io/videofeedback/**

## Open it on your phone

The camera API requires a secure context, so serve this page over HTTPS (for example, with GitHub Pages) rather than opening the HTML file directly.

To publish with GitHub Pages, open the repository's **Settings → Pages**, choose **Deploy from a branch**, select the default branch and its root folder, then save. Once published, visit the Pages URL from your phone and allow camera access.

## Use

- Tap **Start camera** and allow the browser's camera permission prompt.
- The camera is **Cam 1**. **Cam 2** blends Cam 1 with Cam 2's own previous frames; **Cam 3** blends Cam 2 with Cam 3's own previous frames. The display and recording show Cam 3.
- Tilt (roll) your device to rotate how Cam 2 re-samples its image (allow motion access on iOS; adjust with the roll slider).
- Each path has its own filter and color shift.
- Use the switch-camera button to choose the front or rear camera.
- Adjust feedback, loop scale, filters, and color shifts while the preview is live.
- Tap **Record**, then **Stop & save** to download the video to your device.

The camera feed is processed locally in your browser and is not uploaded.
