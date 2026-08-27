---
name: watercolor-travel-sticker
description: Create or restyle raster illustrations as warm, hand-inked watercolor travel-journal stickers with muted pigment, paper grain, irregular charcoal contours, and transparent cutout backgrounds. Use for landmarks, landscapes, maps, travel objects, destination symbols, and cohesive UI illustration assets; do not use for logos, crisp vector icons, glossy vinyl stickers, or photorealistic scenes.
---

# Watercolor Travel Sticker

Create polished bitmap assets that belong to one quiet vintage travel-journal illustration system. “Sticker” here means an isolated, transparent cutout illustration—not a glossy vinyl decal and not a thick white-bordered emoji.

## Visual language

Preserve these traits across every asset:

- Fine, slightly uneven charcoal or dark sepia ink contours; detailed where the subject needs recognition, never mechanically perfect.
- Layered watercolor washes with visible warm paper grain, soft pigment pooling, restrained tonal variation, and occasional dry-brush texture.
- Muted, sun-faded palette: parchment cream, ochre, tan, sage/olive, dusty blue, charcoal, with sparing postal red when a focal accent helps.
- Flat to shallow dimensionality. Use modest overlap and grounded perspective, not glossy 3D lighting or cinematic realism.
- Calm, sophisticated travel-journal mood. Avoid childish cartoon exaggeration, kawaii styling, clip art, or scrapbook clutter.
- One readable silhouette, centered with comfortable breathing room. Supporting elements should clarify place or story without competing with the main subject.
- A genuinely transparent canvas outside the illustrated contour. The black or blue-gray seen behind some references is only a transparency preview and must not be painted into the result.

Do not add a white die-cut rim unless the user asks for one. Do not add text, labels, borders, shadows, frames, watermarks, or logos unless requested.

## Choose references deliberately

The `assets/` directory contains the approved style anchors. Resolve paths relative to this skill directory and use only the most relevant 1–3 references in a generation call:

- `style-architecture.png`: ornate landmark, period figures, high-detail ink work.
- `style-landscape.png`: lush natural landmark, layered depth, foliage and water.
- `style-land-vignette.png`: compact symbolic terrain vignette.
- `style-ocean-vignette.png`: circular water motif and single red focal object.
- `style-unknown-vignette.png`: atmospheric globe/cloud symbol.
- `style-object.png`: standalone travel object with paper construction and shallow perspective.

Treat these as style references, not edit targets. Do not copy their depicted landmarks, people, geography, envelope, or composition into a new subject unless the user requests those elements. A user-supplied image is an edit target only when they explicitly ask to alter it; otherwise treat it as subject or style reference.

## Generate

Use the built-in image generation tool by default. For a new subject, pass the selected skill assets as `referenced_image_paths`. For an edit, first inspect the local target with `view_image`, then include the target and only the necessary style anchors. Never provide both `referenced_image_paths` and conversation-image inclusion in the same call.

Shape the request into a compact production prompt:

```text
Use case: stylized-concept
Asset type: transparent travel-journal sticker illustration
Primary request: <subject and intended use>
Reference roles: <which images define style; which image, if any, defines subject or must be edited>
Subject fidelity: <recognizable features, geometry, era, species, or geographic facts that must remain accurate>
Composition: isolated centered cutout; readable silhouette; <front/three-quarter/top-down view>; comfortable transparent margin
Style/medium: fine irregular charcoal ink drawing over layered watercolor on warm textured paper; vintage field-journal print character
Palette: muted parchment, ochre, sage/olive, dusty blue, charcoal; restrained postal-red accent only if useful
Texture: visible natural paper grain and pigment variation contained within the illustration
Background: genuinely transparent outside the irregular illustrated contour
Constraints: no unrequested text or objects; preserve requested facts and edit invariants
Avoid: photorealism, glossy 3D, clean vector geometry, neon saturation, thick white sticker outline, drop shadow, rectangular backdrop, watermark
```

Adapt the composition to the subject:

- Landmark: make the recognizable facade or silhouette dominant; add at most one or two culturally grounded foreground cues.
- Landscape: use overlapping terrain, foliage, rock, water, or cloud masses to create a self-contained organic edge.
- Map or symbolic state: favor a compact medallion, globe, terrain slice, or cloud vignette with one clear focal symbol.
- Object: show the entire object with shallow perspective and tactile paper/paint construction; keep the outside contour clean.

Do not invent culturally specific props, costumes, wildlife, flags, or architecture when accuracy matters. If the exact subject is ambiguous, use a restrained generic composition rather than adding unsupported details.

## Inspect and refine

After generation, inspect the actual image, not just the prompt. Check:

- the subject reads immediately at thumbnail size;
- transparent pixels exist outside the contour and there is no matte, colored rectangle, or edge halo;
- ink lines are organic but controlled, and watercolor texture stays attached to the depicted surfaces;
- important geometry remains accurate and small details are not malformed;
- the palette is muted and cohesive with the references;
- no accidental words, signatures, borders, drop shadows, or extra objects appeared.

If a check fails, make one targeted edit at a time and repeat all invariants. Preserve alpha when saving. For project assets, copy the selected final into the requested workspace path without overwriting an existing file unless replacement was explicit. Report the saved path and the final prompt.
