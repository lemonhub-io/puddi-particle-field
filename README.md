# Puddi Particle Field

An interactive particle field you can steer, reshape, slow down, or pause. [Open the live showcase](https://lemonhub-io.github.io/puddi-particle-field/)

## Run locally

Install [Puddi v0.1.2](https://github.com/puddi-lang/puddi/releases/tag/v0.1.2) and Node.js, then run from this checkout.

```sh
node build.mjs
python3 -m http.server --bind 127.0.0.1 --directory target/browser 8000
```

Open [Particle Field on localhost](http://127.0.0.1:8000/). The builder uses `pud` on `PATH` or the executable set in `PUD`. The GitHub Pages workflow builds and publishes `target/browser` on pushes to `main`.

## Rendering

Puddi generates deterministic seeds in Wasm linear memory. The page reads the particle budget with `app.callPuddi` during setup and uploads the seed buffer to WebGL once per graphics context. Each frame calls a numeric Wasm export that blends the shape and camera state and returns six floats. A vertex shader positions the particles in one draw call.

The field draws up to 32,768 particles and halves the count on compact canvases. It caps drawing-buffer resolution and stops scheduling frames when paused, offscreen, or in a hidden tab. Reduced-motion mode starts with a static field. A static illustration covers browsers without WebGL 2.

The package dependency is pinned by `pud.lock`. The checked-in `web/puddi-web.mjs` is the matching adapter from [Puddi Web v0.2.0](https://github.com/puddi-lang/puddi-web/releases/tag/v0.2.0). The showcase was originally published as an [example in Puddi Web](https://github.com/puddi-lang/puddi-web/tree/ba3300b/examples/particle-field).

## License

Available under either the [MIT License](LICENSE-MIT) or the [Apache License 2.0](LICENSE-APACHE).
