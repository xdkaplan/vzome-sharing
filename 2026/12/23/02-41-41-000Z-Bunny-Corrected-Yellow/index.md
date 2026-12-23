---
title: Bunny (corrected yellow)
share-description: "AI Overview: Fractional-LP + exact-rounding zome solve. Stanford bunny target, scale s5.1, solved with the corrected yellow strut family (the solver yellow was mirrored relative to red/blue; fixing it put yellow at 42% of struts). 229 boundary nodes (235 solver nodes), 249 merged panels, 476 boundary struts, fit 0.0906, sign flips 72/568, mean normal deviation 15.37 degrees, Euler 2. Clean closed manifold, no bad edges or self-intersections. Versus the earlier s5.1 bunny on this site: fit 0.1069 to 0.0906, flips 129/532 to 72/568, normal deviation 21.41 to 15.37 degrees. Caveat: the coverage gate failed (16 uncovered lines, pocket repair dropped 5 faces) even though the mesh is closed."
image: https://xdkaplan.github.io/vzome-sharing/2026/12/23/02-41-41-000Z-Bunny-Corrected-Yellow/Bunny-Corrected-Yellow.svg
layout: design
---

  <vzome-viewer style="width: 100%; height: 60dvh"
        src="https://xdkaplan.github.io/vzome-sharing/2026/12/23/02-41-41-000Z-Bunny-Corrected-Yellow/Bunny-Corrected-Yellow.vZome" >
    <img  style="width: 100%"
        src="https://xdkaplan.github.io/vzome-sharing/2026/12/23/02-41-41-000Z-Bunny-Corrected-Yellow/Bunny-Corrected-Yellow.svg" >
  </vzome-viewer>

<div style="color: gray;">
  <p><strong>AI Overview</strong></p>
  <p>Fractional LP guide, then exact 0/1 rounding. Stanford bunny target, scale s5.1, solved with the corrected yellow strut family (the solver yellow was mirrored relative to red/blue; fixing it put yellow at 42% of struts). 229 boundary nodes (235 solver nodes), 249 merged panels, 476 boundary struts, fit 0.0906, sign flips 72/568, mean normal deviation 15.37 degrees, Euler 2. Clean closed manifold, no bad edges or self-intersections. Versus the earlier s5.1 bunny on this site: fit 0.1069 to 0.0906, flips 129/532 to 72/568, normal deviation 21.41 to 15.37 degrees. Caveat: the coverage gate failed (16 uncovered lines, pocket repair dropped 5 faces) even though the mesh is closed.</p>
  <p>Preview (<code>Bunny-Corrected-Yellow.shapes.json</code>, loaded automatically by the viewer) renders typed balls at merged-face boundary vertices, boundary struts only (no internal struts inside merged faces), and the 249 merged panels. Panel colors are strict vZome orbit colors: pastel of the orbit exactly parallel to the panel normal (blue/red/yellow only when the normal is exactly that axis; green/orange/purple/etc. otherwise, white when no orbit matches), in the same shapes format as the Zimmer bunny. The <code>.vZome</code> source is a generic mesh import, so its own connectors render tiny.</p>
</div>

[Source folder](<https://github.com/xdkaplan/vzome-sharing/tree/main/2026/12/23/02-41-41-000Z-Bunny-Corrected-Yellow/>)
