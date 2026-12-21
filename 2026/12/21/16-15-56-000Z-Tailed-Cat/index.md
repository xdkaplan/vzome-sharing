---
title: Tailed Cat
share-description: "AI Overview: Fractional-LP + exact-rounding zome solve. Cat mesh at 1.5x scale (s7.65), tail loop preserved. 358 boundary nodes (381 solver nodes), 317 merged panels, 675 boundary struts, fit 0.0804, sign flips 202/897, mean normal deviation 15.32 degrees, Euler 0."
image: https://xdkaplan.github.io/vzome-sharing/2026/12/21/16-15-56-000Z-Tailed-Cat/Tailed-Cat.svg
layout: design
---

  <vzome-viewer style="width: 100%; height: 60dvh"
        src="https://xdkaplan.github.io/vzome-sharing/2026/12/21/16-15-56-000Z-Tailed-Cat/Tailed-Cat.vZome" >
    <img  style="width: 100%"
        src="https://xdkaplan.github.io/vzome-sharing/2026/12/21/16-15-56-000Z-Tailed-Cat/Tailed-Cat.svg" >
  </vzome-viewer>

<div style="color: gray;">
  <p><strong>AI Overview</strong></p>
  <p>Fractional LP guide, then exact 0/1 rounding. Cat mesh at 1.5x scale (s7.65), tail loop preserved. 358 boundary nodes (381 solver nodes), 317 merged panels, 675 boundary struts, fit 0.0804, sign flips 202/897, mean normal deviation 15.32 degrees, Euler 0. At the smaller s5.1 scale exact closure amputated the tail (the Bobtail Cat); at 1.5x the tail tube is wide enough that the genus-1 loop survives, Euler 0 matching the target.</p>
  <p>Preview (<code>Tailed-Cat.shapes.json</code>, loaded automatically by the viewer) renders typed balls at merged-face boundary vertices, boundary struts only (no internal struts inside merged faces), and the 317 merged panels (complete coplanar merge), Panel colors are strict vZome orbit colors: pastel of the orbit exactly parallel to the panel normal (blue/red/yellow only when the normal is exactly that axis; green/orange/purple/etc. otherwise, white when no orbit matches), in the same shapes format as the Zimmer bunny. The <code>.vZome</code> source is a generic mesh import, so its own connectors render tiny.</p>
</div>

[Source folder](<https://github.com/xdkaplan/vzome-sharing/tree/main/2026/12/21/16-15-56-000Z-Tailed-Cat/>)
