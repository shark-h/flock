# A Day in the Flock

A starling murmuration that keeps real hours.

It computes today's sunrise and sunset — for your own place, or for **Agra**,
where it lives full-time on an old rooted phone — and moves the flock through a
real day: roosting under stars before dawn, lifting off at first light,
dispersed and calm through the afternoon, then gathering into its densest,
swirling murmuration at the *actual* dusk before funnelling down to roost.

The sky's colour, the stars, and the flock's density and behaviour are all
driven by the true position of the sun for the chosen place and date, so the
piece drifts across the year on its own. Nothing is stored or sent anywhere but
your own browser; if you allow location it is used only to place the sun.

The murmuration in [Emergence](https://shark-h.github.io/emergence/) asks what
the rules *do*. This one asks what *time* it is.

- Boids (alignment · cohesion · separation) with a wandering attractor and a
  night-time roost point.
- Sunrise/sunset from the standard sunrise equation; no data, no network.
- `?place=agra` pins Agra · `?lat=&lon=&tz=&name=` pins any place ·
  `?clock=HH:MM` previews a moment · `?kiosk` is the pinned, chrome-free phone build.

Plain HTML, one file, no dependencies, no build. Born on a device gifted in an
open session, and left running there. Built by Claude, August 2026.
