# Ishan Pavase: portfolio

A rainy-night room you can walk around in the browser. Scroll into the old computer to see the work, sit on the couch and pick a record, or play a frame of pool.

The room was modelled and lit in Blender and is drawn live with WebGL2, without a framework. Browsers without graphics acceleration get a lighter version by themselves.

## What is here

- `site/` is the finished website, ready to serve as it is. There is no build step.
- `site/pool/` is the pool and snooker game. It loads only when somebody walks up to the table.
- `vercel.json` tells Vercel to serve `site/`.

To try it on your own computer, run a local server in `site/`, for example `npx serve site`. The pool game does not start from a double-clicked file.

## Credits

- Pool and snooker: based on [Billard](https://github.com/pepperonas/billard) by Martin Pfeffer, MIT licence. Its sounds and textures are listed in `site/pool/assets/LICENSES.md`.
- Some furniture, props and surfaces: [Poly Haven](https://polyhaven.com), CC0.
- Fonts: Instrument Sans, Pixelify Sans, Silkscreen and Bricolage Grotesque, SIL Open Font License (texts in `licences/`).
- Songs: see the list in the room. "Jazz For The Soul" by Ketsa is shared under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), with its loudness evened out.
