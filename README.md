# PHYSARUM

A web page with a slime mold living in it. 150,000 agents run in a WebGPU compute shader and grow glowing veins toward the words on the screen, while a generative Web Audio score plays underneath.

**Live: [physarum-theta.vercel.app](https://physarum-theta.vercel.app)** (desktop Chrome, Edge or Safari 26+)

![Glowing blue-white slime-mold veins on black, joining the title PHYSARUM to the four corner labels ORGANISM, BEHAVIOR, SOUND and SOURCE](docs/hero.jpg)

## Try it

Click to wake it, with sound on. Then:

| Do this | The colony |
|---|---|
| Hover a label | Reroutes to feed on it |
| Move the cursor | Follows it; fast moves open the sound's filter |
| Click empty space | Gets a drop of food and swarms it |
| Press and hold | Flees the light |
| Scroll | Shifts colour |

## Run it locally

No dependencies and no build step. Any static server works:

```sh
git clone https://github.com/Takramer/physarum.git
cd physarum
python3 -m http.server 8123
# open http://localhost:8123
```

It needs WebGPU. Without it, the page says so and stays dark.

## How it works

Three files: `index.html`, `main.js` (the simulation, in raw WGSL) and `audio.js`.

```mermaid
flowchart LR
  L["Page labels<br/>and dropped food"] -->|drawn to a 2D canvas| T["Scent texture"]
  T --> A["Agents pass<br/>sense, turn, move, deposit"]
  A --> D["Diffuse and decay pass"]
  D -->|trail| A
  D --> R["Render pass<br/>trail to colour"]
```

1. **Scent.** Each label is drawn, blurred, into a texture the agents can smell: a faint wide glow so they find it from far off, and sharp letters so the veins trace the letterforms. A hovered label grows brighter. Dropped food fades as the colony eats it.
2. **Agents.** Each agent samples the trail, the scent and the cursor at three points ahead of it, turns toward the strongest, moves, and adds to the trail with an atomic write.
3. **Trail.** A second pass blurs the trail over a 3 x 3 neighbourhood and lets it decay, so unused paths fade and busy ones thicken into veins.
4. **Colour.** The render pass maps trail density to a ramp from black through green to near-white, then rotates the hue over time, on scroll and on each click or hold.

The two compute passes run twice per frame. The simulation grid is at most 1,400 cells wide and follows the window size.

**Sound.** Two detuned sawtooth drones and a sine run through a lowpass filter that breathes on a slow LFO. Pentatonic plucks fall at random through a feedback delay. Cursor speed opens the filter; hovering, opening a panel and dropping food each play notes. The sound follows what you do, not the simulation itself.

## Tune it

All behaviour constants live in `writeParams()` in `main.js`: sensor angle and distance, turn speed, agent speed, scent weight, decay. Agent count and grid size sit at the top of the file.

## License

MIT. See [LICENSE](LICENSE).
