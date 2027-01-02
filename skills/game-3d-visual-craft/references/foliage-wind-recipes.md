# Stylized foliage, grass and wind recipes

Source: [KyLove visual cheat sheets volume 4](https://x.com/Kong_Hank/status/2138970278717804911), January 1, 2027. Original artwork not included. Select by symptom; adapt examples to the visual style, engine and measured target-device budget.

| Symptom / search terms | Recipe | Source |
| --- | --- | --- |
| Leaf card seams, cardboard canopy | Blend leaf normals toward a smooth canopy proxy normal per clump (80/20 proxy/original is a test value); normalize in same coordinate space and preserve variation. | [01](https://x.com/Kong_Hank/status/2138970278717804911/photo/1) |
| Grass looks pasted onto terrain | Sample/bake terrain albedo in world XZ and blend root to tip via height mask; blend base normals toward terrain. Check world-coordinate mapping and chunk borders. | [02](https://x.com/Kong_Hank/status/2138970278717804911/photo/2) |
| Wind oscillates in unison | Advect continuous world-space noise along shared wind direction. Weight vertex movement by squared blade height to anchor roots; optional subtle crest tint. Preserve contiguous fields across chunks. | [03](https://x.com/Kong_Hank/status/2138970278717804911/photo/3) |
| Actor passes through static grass | Horizontal distance falloff pushes blade vertices out and down, height weighted. Guard zero-length direction and clamp displacement. For multiple actors, optional bounded fading influence field or nearest actors. Keep visual bending separate from collision. | [04](https://x.com/Kong_Hank/status/2138970278717804911/photo/4) |
| Muddy foliage, leaf glow missing | Tight view/light-angle backlight weighted by thinness mask, warmed by light color; exclude woody trunks. Native transmission when affordable or lightweight approximation; avoid uncontrolled energy. | [05](https://x.com/Kong_Hank/status/2138970278717804911/photo/5) |
| Noisy canopy, weak stylized silhouette | Bold leaf clusters on grouped cards, coherent clump silhouettes, alpha clip or alpha-to-coverage when supported, modest camera-facing orientation. Test overdraw, sorting and moving camera readability. | [06](https://x.com/Kong_Hank/status/2138970278717804911/photo/6) |
| Flat roots, weak ground contact | Height-based colored contact AO, darker root to brighter tip. Disable tiny blade shadow casting only if visually acceptable and performance benefit measured; retain major received shadows. | [07](https://x.com/Kong_Hank/status/2138970278717804911/photo/7) |
| Rubber trunks, synchronized tree motion | Separate low-frequency trunk bend and fast leaf-edge flutter via vertex masks; stable roots, phase offset per tree pivot and shared wind. | [08](https://x.com/Kong_Hank/status/2138970278717804911/photo/8) |
| Visible grass draw-distance wall | Smooth height/density fade in distance band before culling. Pair with root color and distant terrain detail; choose actual target distances. | [09](https://x.com/Kong_Hank/status/2138970278717804911/photo/9) |
| Empty static air or disconnected particles | Sparse world-space pollen/petals using same wind direction, gentle independent drift, near-camera fade, restrained count and depth/tint cues. | [10](https://x.com/Kong_Hank/status/2138970278717804911/photo/10) |

Compare identical scene state and camera under two light angles, moving camera and affected chunk seams. Test moving actor influence and LOD where needed, target renderer, GPU/CPU frame time, overdraw and memory. Keep reduced-motion and low-quality fallback when helpful; preserve editable source and avoid changing gameplay rules for visual effects.
