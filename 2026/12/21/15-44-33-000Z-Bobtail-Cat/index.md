---
title: Bobtail Cat
share-description: "AI Overview: Fractional-LP + exact-rounding zome solve of a cat mesh. 153 boundary nodes (153 solver nodes), 160 merged panels, 311 boundary struts, fit 0.0984. The tail was lost in exact rounding, hence bobtail."
image: https://xdkaplan.github.io/vzome-sharing/2026/12/21/15-44-33-000Z-Bobtail-Cat/Bobtail-Cat.svg
layout: design
---

  <vzome-viewer style="width: 100%; height: 60dvh"
        src="https://xdkaplan.github.io/vzome-sharing/2026/12/21/15-44-33-000Z-Bobtail-Cat/Bobtail-Cat.vZome" >
    <img  style="width: 100%"
        src="https://xdkaplan.github.io/vzome-sharing/2026/12/21/15-44-33-000Z-Bobtail-Cat/Bobtail-Cat.svg" >
  </vzome-viewer>

<div style="color: gray;">
  <p><strong>AI Overview</strong></p>
  <p>Fractional LP guide, then exact 0/1 rounding. 153 boundary nodes (153 solver nodes), 160 merged panels, 311 boundary struts, fit 0.0984, sign flips 65/366, mean normal deviation 17.1 degrees. The fractional solution almost had the tail; exact closure amputated it.</p>
  <p>Preview (<code>Bobtail-Cat.shapes.json</code>, loaded automatically by the viewer) renders typed balls at merged-face boundary vertices, boundary struts only (no internal struts inside merged faces), and the 160 merged panels, Panel colors are strict vZome orbit colors: pastel of the orbit exactly parallel to the panel normal (blue/red/yellow only when the normal is exactly that axis; green/orange/purple/etc. otherwise, white when no orbit matches), in the same shapes format as the Zimmer bunny. The <code>.vZome</code> source is a generic mesh import, so its own connectors render tiny.</p>
</div>

[Source folder](<https://github.com/xdkaplan/vzome-sharing/tree/main/2026/12/21/15-44-33-000Z-Bobtail-Cat/>)
