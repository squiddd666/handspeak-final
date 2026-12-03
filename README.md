# HandSpeak

HandSpeak is a capstone web app for learning and practicing American Sign Language (ASL). Browse visual references for letters, numbers, and common signs, practice with your webcam, or use **Teach A Sign** to add your own examples. Gesture recognition is experimental.

**[Try the live demo](https://handspeak-final.onrender.com/)**

## Quick demo walkthrough

1. Open the [live demo](https://handspeak-final.onrender.com/) and choose **Learn**.
2. Browse the letter and number references or choose a word example to see how it is signed.
3. Select **Practice at camera**, choose **Start camera**, and allow camera access. Try a supported sign and review the suggested result.

## Screenshots

**Learn:** Browse visual references for ASL signs.

![HandSpeak Learn page](docs/screenshots/learn.png)

**Practice:** Open the webcam workspace to try a supported sign. The camera is off in this screenshot.

![HandSpeak webcam practice workspace](docs/screenshots/practice.png)

## Capstone project

HandSpeak is a BSIT-4A capstone project at Cavite State University Imus Campus.

### Objectives

- Give beginners visual references for ASL letters, numbers, and selected words.
- Provide webcam practice with experimental feedback for supported signs.
- Let learners record their own examples using **Teach A Sign**.

### Members

- Narito, Genesis L. (Development)
- Yap, Johnpaul (Paperwork)
- Arenas, Edison (Paperwork)

## Technology stack

- **HTML, CSS, and JavaScript** for the browser interface.
- **MediaPipe** for hand landmark tracking.
- **Python and SQLite** for the web server and default local storage.

## Limitations

HandSpeak is a practice tool, not a full ASL translator. Recognition covers selected signs and may miss or confuse similar gestures. Lighting, framing, and hand visibility can affect results. Review suggestions before relying on them.

## Run locally

Requires Python 3.11 or newer. The default SQLite setup does not require additional Python packages.

```sh
git clone https://github.com/squiddd666/handspeak-final.git
cd handspeak-final
python start.py
```

Open [http://localhost:8000](http://localhost:8000/). Allow camera access when prompted if you want to practice with your webcam. Camera access works on localhost for development and requires HTTPS on a hosted site.

See [DEPLOY.md](DEPLOY.md) for hosting, storage, and configuration instructions.

## License

Original HandSpeak code and documentation are available under the [MIT License](LICENSE). This license does not relicense bundled models, datasets, reference media, or third-party software. See the [vendor notes](app/vendor/README.md), [model notices](app/third_party/hand-landmarks/NOTICE.md), and [media attributions](app/media/signs/README.md) for source and licensing information.
