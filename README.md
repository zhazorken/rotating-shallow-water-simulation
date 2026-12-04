# Rotating Shallow Water

An interactive, GPU-accelerated 1.5-layer reduced-gravity shallow-water model that runs in the browser (WebGL2). Push the water with the cursor and watch rotation take over: geostrophic adjustment, jets and their instability, Kelvin and Rossby waves, equatorial waves, and wind-driven gyres.

Inspired by Pavel Dobryakov's [WebGL Fluid Simulation](https://github.com/PavelDoGreat/WebGL-Fluid-Simulation); the code here is written from scratch.

## Experiments

1. Gravity waves, no rotation
2. Turn on rotation: geostrophic adjustment
3. A front adjusts into a jet
4. Bickley jet: barotropic instability
5. Coastal Kelvin wave
6. β-plane: eddies drift west
7. Shallow-water turbulence (f-plane, doubly periodic)
8. Equatorial Kelvin and Rossby waves
9. Gill response to equatorial heating
10. Wind-driven gyre
11. Double gyre: an eddying ocean
12. Sandbox

Boundaries: closed basin, channel (periodic in x), doubly periodic (f-plane only), open on all sides, or periodic in x with open north/south. Open boundaries are sponge layers that damp the flow toward rest. Grids can be square or rectangular (up to 2048×512).

Each experiment has a "what to look for" and "try this" card and shows only the controls it needs ("Show all controls" reveals everything). Knobs are labeled in dimensional units using editable scales (c, Δx, H).

## Two-layer page

`two-layer.html` is a sister page with two active layers (light over dense water, free surface, flat bottom). The potential vorticity flux and the thickness fluxes use fifth-order WENO-Z upwind reconstruction (in the spirit of Oceananigans.jl). Experiments:

1. Two kinds of waves: barotropic and baroclinic
2. Baroclinic instability of a front (Phillips problem)
3. Forced baroclinic turbulence: zonal jets
4. Two-layer wind-driven gyres
5. Sandbox

The cursor can act on the upper layer, the lower layer, the whole column (barotropic) or the layers in opposite directions (baroclinic); hold Alt to act on the lower layer. Surface gravity waves are slowed to a few times the internal wave speed so the model runs in real time.

## Model

```
∂h/∂t + ∇·(h u) = −Q − γη
∂u/∂t + (f + ζ) k × u = −∇(g′η + |u|²/2) + (τ/ρ₀h) i − r u + ν ∇²u
h = H + η,   f = f₀ + β (y − L/2)
```

Arakawa C-grid, energy-conserving vorticity scheme (Sadourny 1975), biharmonic hyperviscosity, SSP-RK3 time stepping; dye uses MacCormack advection with a limiter, free-slip walls, optional periodic channel. Internally Δx = H = c = √(g′H) = 1. Speeds are capped at 0.8c and the layer cannot thin below 0.1H as a safety valve for hard cursor forcing.

## Running locally

It is a single `index.html` with no build step. Open it in a browser with WebGL2 and `EXT_color_buffer_float` (any recent desktop Chrome, Firefox, Edge or Safari).

## Controls

- Drag: push the water
- Click: drop a mound; shift-click or right-click: drop a depression
- Space: pause; R: reset

## License

MIT
