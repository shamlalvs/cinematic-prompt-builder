# 🎬 Cinematic Prompt Builder

A free, open-source tool for planning AI video shots and turning them into a clean, timed prompt for models such as **Seedance**, **Kling** and others.

You fill in a shot list the way a director would (shot size, angle, camera move, lens, lighting, action, dialogue and sound), and the tool writes the prompt for you, with timecodes already worked out.

**▶ Try it live:** https://shamlalvs.github.io/cinematic-prompt-builder/

## Why

AI video models respond best to prompts that are structured like a shot list, but writing timecodes and keeping every shot consistent by hand is slow and easy to get wrong. This tool keeps the structure for you so you can focus on the story.

## Features

- **Shot-by-shot editor**: shot size, angle, camera move, lens, lighting, action, dialogue with delivery notes, and sound effects
- **Automatic timecodes**: change one shot's length and every timecode after it updates
- **Model limits**: warns when the total runs past the model's clip length (15s for Seedance, 10s for Kling)
- **Two output formats**: timed shots, or one flowing paragraph for models that prefer prose
- **Characters and references**: map tags like `@Image1` to names and short descriptions
- **Cinematography presets**: suggestions for shot sizes, moves, lenses, lighting, looks and grades, and you can still type your own
- **Saves automatically** in your browser; export and import projects as JSON
- **Private**: no account, no server, nothing uploaded. It's a single HTML file.

## Example output

```
Style: Photoreal cinematic, Desaturated cold steel, Anamorphic, light grain.
Setting: Empty underground metro platform, late night.
Format: 2.39:1, 15s total, 4 shots.
Characters:
- @Image1 = Ray — Man in his late 20s, costume same as reference image

[00:00–00:04] Shot 1 — Wide shot, Eye level, Slow push-in, 35mm. Lighting: Hard top light, flickering tube. Ray stands alone at the platform edge, hands in pockets, watching the dark tunnel. SFX: A tube light buzzes and flickers.
[00:04–00:07] Shot 2 — Close-up, Eye level, Static, locked off, 85mm portrait. ...
```

## Run it

No install needed.

- **Online:** open the live link above.
- **Offline:** download `index.html` and open it in any modern browser.
- **Local server (optional):** `python3 -m http.server` in the project folder, then open http://localhost:8000

## Roadmap

- [ ] More model profiles (Veo, Runway, Hailuo, Wan)
- [ ] Reusable shot templates (dialogue two-shot, chase, product reveal)
- [ ] Split long sequences into several prompts automatically
- [ ] Storyboard view with a thumbnail per shot
- [ ] Translations of the interface

## Contributing

Issues and pull requests are welcome. Good first contributions: new presets, new model profiles, UI translations, and bug reports with example projects (use **Export JSON** and attach the file).

1. Fork the repo
2. Make your change in `index.html` (the whole app lives in that one file)
3. Open a pull request describing what changed and why

## License

[MIT](LICENSE) © 2026 Shamlal VS
