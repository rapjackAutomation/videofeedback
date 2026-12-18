# videofeedback

A mobile-friendly visual feedback studio that uses your device camera to create and record live video loops.

## Live demo

👉 **https://rapjackautomation.github.io/videofeedback/**

## Open it on your phone

The camera API requires a secure context, so serve this page over HTTPS (for example, with GitHub Pages) rather than opening the HTML file directly.

To publish with GitHub Pages, open the repository's **Settings → Pages**, choose **Deploy from a branch**, select the default branch and its root folder, then save. Once published, visit the Pages URL from your phone and allow camera access.

## Use

- The camera permission prompt appears when the page opens. If you decline, the feedback still runs with the sample or loaded images.
- The camera is **Cam 1**. At the bottom of the stage (below the zoom slider and Cam 1 source buttons), pick two inputs (Cam 1, 2 or 3 outputs, including a camera's own previous frame) for **Cam 2** and **Cam 3**, and use the slider between them to mix: far left is all input A, the middle is 50/50, far right is all input B. Inputs are combined by adding pixel colors. Cam 2 and Cam 3 outputs start black, and they read other cameras' previous frame (Cam 1 is live).
- The small text at the top of the stage estimates how long a one-frame image flashed into Cam 1 stays visible on the displayed camera, until it falls to 5% of its peak (ignoring zoom, filters and drift).
- Choose which camera output the display and recording show (default Cam 3).
- Cam 2 and Cam 3 inputs rotate with device roll (allow motion access on iOS with your first tap). The Zoom slider over the stage zooms their inputs (down to 20%). A joystick appears in a stage corner for each input wired to its own camera: up/down sets how fast that image drifts vertically, and left/right spins the camera's summed image (push further for faster; it springs back to center when released and the image stays where you left it). Tap a joystick to shift the image back by the offset it has accumulated; **Recenter** does that for all of them (zoom is left alone).
- The **Splitter** slider acts like a half-silvered beam splitter in the Cam 2 and Cam 3 loops: at 0 every input passes straight through, and as you raise it that share of the light is instead reflected as a horizontally mirrored copy (50 is an even split). The **Tilt** slider below it angles the glass, shifting and rotating the reflected copy (double-tap to center).
- The vertical **Rotate** slider on the left edge, between the left joysticks, adds rotation to the Cam 2 and Cam 3 inputs (double-tap to center).
- Under the stage, **Rotation sensitivity** (default 150%) sets how strongly device roll rotates the Cam 2 and Cam 3 inputs.
- The **Noise 1/2/3** buttons (next to Recenter and Demo) toggle added grain on each camera's output, which then feeds back through the loop.
- The eye button at the top of the stage hides every control except the joysticks (and itself); tap it again to bring them back.
- **Demo** (next to Recenter) starts a play mode that drifts zoom, gains, mixes, rotation, joysticks and filters toward random targets, and occasionally feeds a new source into Cam 1, until you tap it again. It watches the picture's brightness and steers the loop gains (and brings in fresh camera content) to keep the screen from going black or washing out to white.
- **Viewer on another device:** open `view.html` (https://rapjackautomation.github.io/videofeedback/view.html) on a PC or TV browser; it shows a 6-character code. On your phone tap the TV button in the top-right of the stage and enter the code. The image streams peer-to-peer (WebRTC) to the viewer with only the image visible, while the controls stay on your phone. A free public PeerJS broker is used only to exchange the connection handshake.
- Cam 1 (when its source is the camera) is counter-rotated by the device's tilt so it stays upright as you turn the phone.
- Buttons under the stage switch Cam 1's source on the fly (also in full screen). The source can be the camera, Cam 3's previous output, a built-in sample image (pineapple, crystal, shoe) or an image you load (kept for this session only).
- Tap the full-screen button on the stage to view it full screen.
- Each camera has its own filter buttons along the top of the stage (hue spin, acid, neon, invert, sepia, mono, glow); tap one to turn it on (always at full strength). They work in full screen too, and use a built-in color-matrix fallback where the browser's canvas filter is unsupported (Safari). Use the **Gain** sliders (0–300% per camera input) and the mix sliders to keep a full loop from washing out to white.
- Use the switch-camera button to choose the front or rear camera.
- Adjust feedback, loop scale, filters, and color shifts while the preview is live.
- Tap **Record**, then **Stop & save** to download the video to your device.

The camera feed is processed locally in your browser and is not uploaded.

The page asks the browser to lock to portrait; this works on Android Chrome in full screen, but iOS doesn't allow locking, so turn on your device's rotation lock there.
