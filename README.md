# Paint Along

Give it a subject and watch an AI paint it by hand, stroke by stroke. After each round the painter looks at its own canvas and decides what to add or fix.

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

Live: https://paintalong-mmbm.surge.sh

## How it works
- The model returns strokes (paths, rectangles, circles) as JSON and the page paints them one at a time on a canvas.
- Rounds 2 and up send the canvas back to the model as an image, so it can correct itself.
- Sign in with the Pollinations Connect button. No key is pasted or stored.
- Default model: `openai/gpt-5.4-nano` (free on quest credit).

Single static file, no backend. MIT license.
