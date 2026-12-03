# HandSpeak

HandSpeak is a capstone web app for learning and practicing American Sign Language (ASL). Browse visual references for letters, numbers, and common signs, practice with your webcam, or use **Teach A Sign** to add your own examples. Gesture recognition is experimental.

**[Try the live demo](https://handspeak-final.onrender.com/)**

## Capstone project

HandSpeak is a BSIT-4A capstone project at Cavite State University Imus Campus.

### Members

- Narito, Genesis L. (Development)
- Yap, Johnpaul (Paperwork)
- Arenas, Edison (Paperwork)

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
