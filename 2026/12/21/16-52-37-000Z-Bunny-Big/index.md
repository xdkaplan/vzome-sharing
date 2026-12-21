---
title: Bunny
share-description: "AI Overview: Fractional-LP + exact-rounding zome solve. Stanford bunny target, scale s5.1, beauty w_norm=1, asymmetric a=2, M=50, nl=500. 217 boundary nodes (222 solver nodes), 221 merged panels, 436 boundary struts, fit 0.1069, sign flips 129/532, mean normal deviation 21.41 degrees, Euler 2. Clean closed manifold, no bad edges or self-intersections. Thin ears resolved with clipped tips; source target mesh is non-watertight, so fit is rougher than the gyroids."
image: https://xdkaplan.github.io/vzome-sharing/2026/12/21/16-52-37-000Z-Bunny-Big/Bunny-Big.svg
layout: design
---

  <vzome-viewer style="width: 100%; height: 60dvh"
        src="https://xdkaplan.github.io/vzome-sharing/2026/12/21/16-52-37-000Z-Bunny-Big/Bunny-Big.vZome" >
    <img  style="width: 100%"
        src="https://xdkaplan.github.io/vzome-sharing/2026/12/21/16-52-37-000Z-Bunny-Big/Bunny-Big.svg" >
  </vzome-viewer>

<div style="color: gray;">
  <p><strong>AI Overview</strong></p>
  <p>Fractional LP guide, then exact 0/1 rounding. Stanford bunny target, scale s5.1, beauty w_norm=1, asymmetric a=2, M=50, nl=500. 217 boundary nodes (222 solver nodes), 221 merged panels, 436 boundary struts, fit 0.1069, sign flips 129/532, mean normal deviation 21.41 degrees, Euler 2. Clean closed manifold, no bad edges or self-intersections. Thin ears resolved with clipped tips; source target mesh is non-watertight, so fit is rougher than the gyroids.</p>
  <p>Preview (<code>Bunny-Big.shapes.json</code>, loaded automatically by the viewer) renders typed balls at merged-face boundary vertices, boundary struts only (no internal struts inside merged faces), and the 221 merged panels (complete coplanar merge), Panel colors are strict vZome orbit colors: pastel of the orbit exactly parallel to the panel normal (blue/red/yellow only when the normal is exactly that axis; green/orange/purple/etc. otherwise, white when no orbit matches), in the same shapes format as the Zimmer bunny. The <code>.vZome</code> source is a generic mesh import, so its own connectors render tiny.</p>
</div>

[Source folder](<https://github.com/xdkaplan/vzome-sharing/tree/main/2026/12/21/16-52-37-000Z-Bunny-Big/>)
