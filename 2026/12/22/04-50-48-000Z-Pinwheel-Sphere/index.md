---
title: Pinwheel Sphere
share-description: "AI Overview: A sphere built from zome panels. Around each star the panels twist the same way, like a pinwheel. The first version had a few stars where the twist broke; those were repaired, so now every star is clean. 242 panels (180 squares, 20 hexagons, 30 octagons, 12 decagons), 600 struts, 360 balls."
image: https://xdkaplan.github.io/vzome-sharing/2026/12/22/04-50-48-000Z-Pinwheel-Sphere/Pinwheel-Sphere.svg
layout: design
---

  <label>Version:
    <select id="pinwheel-version">
      <option value="https://xdkaplan.github.io/vzome-sharing/2026/12/22/04-50-48-000Z-Pinwheel-Sphere/Pinwheel-Sphere.vZome" selected>vZome colors + zome struts</option>
      <option value="https://xdkaplan.github.io/vzome-sharing/2026/12/22/04-50-48-000Z-Pinwheel-Sphere/Pinwheel-Sphere-Shade.vZome">Shade + vzome 50/50 + zome struts</option>
    </select>
  </label>

  <vzome-viewer id="pinwheel-viewer" style="width: 100%; height: 60dvh"
        src="https://xdkaplan.github.io/vzome-sharing/2026/12/22/04-50-48-000Z-Pinwheel-Sphere/Pinwheel-Sphere.vZome" >
    <img  style="width: 100%"
        src="https://xdkaplan.github.io/vzome-sharing/2026/12/22/04-50-48-000Z-Pinwheel-Sphere/Pinwheel-Sphere.svg" >
  </vzome-viewer>

  <script>
    document.getElementById('pinwheel-version').addEventListener('change', function (e) {
      document.getElementById('pinwheel-viewer').setAttribute('src', e.target.value);
    });
  </script>

<div style="color: gray;">
  <p><strong>AI Overview</strong></p>
  <p>A sphere built from zome panels. Around each star the panels twist the same way, like a pinwheel. The first version had a few stars where the twist broke; those were repaired, so now every star is clean.</p>
  <p>242 panels (180 squares, 20 hexagons, 30 octagons, 12 decagons), 600 struts, 360 balls. Panels that lie in the same plane are joined into one
  panel, and struts run only around panel edges. Panel colors follow
  the usual vZome color for each panel direction. The dropdown above
  also offers a version with panel colors blended half and half with
  plain shading, struts still shown.</p>
</div>

[Source folder](<https://github.com/xdkaplan/vzome-sharing/tree/main/2026/12/22/04-50-48-000Z-Pinwheel-Sphere/>)
