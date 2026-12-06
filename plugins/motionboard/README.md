# Motionboard plugin for Claude Code

Motionboard turns Claude Code into a launch-film editor. The plugin adds the `motionboard` skill: 120 shot recipes (match cut, logo reveal, kinetic typography, liquid glass, film grain and more) rebuilt in HyperFrames, where each shot is an HTML page animated with GSAP and rendered to MP4. Ask for a launch video for your product and the skill picks shots for each position in the film (opening, reveal, features, close), adapts them to your product and joins the renders with music and sound effects.

Each recipe downloads its source files from motionboard.app when it is used, so the plugin itself is small. The films, posters and the full recipe library are at https://motionboard.app.

## Install

```
/plugin marketplace add krisyangdev/motionboard
/plugin install motionboard@motionboard
```

Rendering needs Node.js 22+, FFmpeg and the HyperFrames CLI (`npx hyperframes`).

## Licence

MIT. The source repository is https://github.com/krisyangdev/motionboard.
