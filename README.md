# Mini apps

Small single-page tools. No build step: each folder is a self-contained `index.html` you can open in a browser or deploy as a static site.

| Folder | What it is | Live |
|---|---|---|
| [`tuner/`](tuner/) | Guitar tuner: microphone with YIN pitch detection, recording analysis, reference tones, six tunings, A4 425–450 Hz | https://tuner-gitara.netlify.app |
| [`metronome/`](metronome/) | Metronome with common time signatures | — |
| [`chess-clock/`](chess-clock/) | Two-player chess clock in real-time 3D (Three.js): one roof-shaped clock, rolling drum counters, Fischer, delay, Bronstein, time odds. A tuning panel for shape and camera is in the file, off by default (`const TUNE=false`) | https://volodya-chess-clock.netlify.app |

## Deploy

Each folder deploys on its own. On Netlify, set the site's base directory to the folder (for example `tuner`) with no build command.
