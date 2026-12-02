# Foodsum — open items

Delete a line when it is done. Suite-wide items live in `../NEXT.md`.

- Four dishes have no image: `green-tea`, `black-tea`, `egg-curry`, `paneer-tikka`. Generate them, then `npm run publish`.
- Look at Health's Diet screen signed in (`http://localhost:3044`, or hosted) and confirm dish strips and meal photos render. This has only been proven by URL checks.
- `npm run check` passes a variant that is missing a whole aspect ladder (e.g. has 4:3 but not 16:9), and Health fails silently on that. Make check flag it (DECISIONS 2026-08-26).
- `Health/foodsum-dump.sh` still targets the retired droplet. Repoint it at the VPS, or delete it in favour of `npm run brief -- --prod`.
- Sal to decide: should the `Rajma / Chana` Food row alias to `rajma`, stay blank, or be split?
- Sal to decide: should variants be by use (a different photo per context) or the same photo cropped? This decides tag vs new URL axis.
