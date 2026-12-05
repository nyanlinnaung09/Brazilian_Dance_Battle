# Brazilian Dance Battle

A small browser based dance battle game. The app uses your webcam and MediaPipe Pose Landmarker to count each time you bring a wrist close to a shoulder during a 20 second round.

## Play

Open the <a href="https://bdcbraziliandancecounter.vercel.app" target="_blank" rel="noopener noreferrer">live version</a> in a modern browser, allow camera access, and select **Start battle**. Stand far enough back for your upper body to be visible. After the 3–2–1 countdown, bring a fist or wrist near either shoulder as many times as you can. Your total appears when the round ends.

Use **Reset score** to clear the count. The page also includes an optional embedded music video.

## Run locally

The project is a static site and has no build step or package installation. Serve the repository directory with any local web server, then open it in a browser. For example:

```sh
python3 -m http.server 8000
```

Visit <http://localhost:8000>. Camera access generally requires HTTPS or a loopback address such as `localhost`; opening the file directly may prevent camera access.

## How it works

- `index.html` contains the interface, styles, and game logic.
- The browser requests camera video through `getUserMedia`.
- MediaPipe Tasks Vision and its pose model are loaded from public CDNs at runtime.
- A repetition is counted when a visible wrist is within 65% of the shoulder span from either visible shoulder. A short cooldown prevents duplicate counts while holding the pose.
- Camera frames are processed in the browser. The app does not record or upload the video.

An internet connection is needed to load MediaPipe, its model, and the embedded music video. Camera permission is required to play.

## Browser support

Use a modern desktop or mobile browser that supports ES modules, WebRTC camera access, and WebGL. If camera startup fails, check the browser's camera permission and try again over HTTPS or localhost.

## Feedback

The page lists the creator's TikTok and Discord contacts for suggestions or issues.
