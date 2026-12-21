---
title: Santa Hat
share-description: "AI Overview: Fractional-LP + exact-rounding zome solve. Santa hat GLB target, scale s5.1, beauty w_norm=1, asymmetric a=2. 235 boundary nodes (235 solver nodes), 232 merged panels, 465 boundary struts, fit 0.0867, sign flips 105/555, mean normal deviation 15.73 degrees, Euler 2. Panels colored from the target diffuse texture: red dome, white brim and pompom (97 red / 135 white merged faces; preview shows the merged panels). The pompom flops to brim level in the target, so it reads as a small white knob partly merged into the brim. Two pinch vertices; no bad edges or self-intersections."
image: https://xdkaplan.github.io/vzome-sharing/2026/12/21/16-36-56-000Z-Santa-Hat/Santa-Hat.svg
layout: design
---

  <vzome-viewer style="width: 100%; height: 60dvh"
        src="https://xdkaplan.github.io/vzome-sharing/2026/12/21/16-36-56-000Z-Santa-Hat/Santa-Hat.vZome" >
    <img  style="width: 100%"
        src="https://xdkaplan.github.io/vzome-sharing/2026/12/21/16-36-56-000Z-Santa-Hat/Santa-Hat.svg" >
  </vzome-viewer>

<div style="color: gray;">
  <p><strong>AI Overview</strong></p>
  <p>Fractional LP guide, then exact 0/1 rounding. Santa hat GLB target, scale s5.1, beauty w_norm=1, asymmetric a=2. 235 boundary nodes (235 solver nodes), 232 merged panels, 465 boundary struts, fit 0.0867, sign flips 105/555, mean normal deviation 15.73 degrees, Euler 2. Panels colored from the target diffuse texture: red dome, white brim and pompom (97 red / 135 white merged faces; preview shows the merged panels). The pompom flops to brim level in the target, so it reads as a small white knob partly merged into the brim. Two pinch vertices; no bad edges or self-intersections.</p>
  <p>Preview (<code>Santa-Hat.shapes.json</code>, loaded automatically by the viewer) renders typed balls at merged-face boundary vertices, boundary struts only (no internal struts inside merged faces), and the 232 merged panels colored red/white from the target texture, in the same shapes format as the Zimmer bunny. The <code>.vZome</code> source is a generic mesh import, so its own connectors render tiny.</p>
</div>

[Source folder](<https://github.com/xdkaplan/vzome-sharing/tree/main/2026/12/21/16-36-56-000Z-Santa-Hat/>)
