# Universal Video Production System

This package consolidates the existing universal Director/Producer/Renderer/QC workflow, the Build Shorts production method, the POV-world shorts workflow, and the higher-fidelity rendering engine into one Gemini skill and one canonical HTML engine.

## Files

- `SKILL.md` — the single Gemini skill.
- `UNIVERSAL-ENGINE.html` — the renderer, asset resolver, animation loader, audio/caption timing and export UI.
- `ASSET-LIBRARY.json` — actual GLB catalogue for the supplied archive.
- `ASSET-LIBRARY.md` — human-readable catalogue and upload instructions.

## Asset audit

- 102 GLB files inspected.
- 659 animation clips read from GLB files.
- 28 models contain skins.
- The old `library.json` has 153 entries: 0 exact path matches, 62 basename-only matches and 91 filenames absent from this archive. It was not trusted for paths.

## Connect your GitHub asset repository

Target repository: `https://github.com/shadow24018/models`

The engine's default manifest URL is:

`https://cdn.jsdelivr.net/gh/shadow24018/models@main/ASSET-LIBRARY.json`

To make this work:
1. Extract `model-main.zip`.
2. Open the extracted `model-main` folder.
3. Copy its *contents* into the root of `shadow24018/models`.
4. Add the generated `ASSET-LIBRARY.json` to that same root.
5. Commit and push the files.
6. Wait for jsDelivr to serve the repository, then open the engine and click **Connect / refresh asset library**.

Expected repository root:

```text
models/
  ASSET-LIBRARY.json
  adventurer.glb
  astronaut.glb
  ...
  City Pack.undefined-glb/
    ATM.glb
    ...
```

Do not nest the files inside another `model-main/` folder. The manifest paths are relative to the repository root.

Use normal Git files where possible and keep individual files below GitHub's normal 100 MB file limit. This archive's GLB files are below that threshold. Do not use Git LFS for these assets if you intend to serve them as ordinary jsDelivr files.

For reproducible production, create a Git tag such as `v1.0.0` after uploading and change the manifest URL in the engine to `...models@v1.0.0/ASSET-LIBRARY.json`.

## Running the engine

The engine is an HTML page with ES module imports. Browsers may block module/CDN requests when opened directly with `file://`. Serve the folder from localhost using a local static server, then open the local HTTP address. A recent Chromium-based browser is recommended for WebCodecs export. Internet access is required for jsDelivr, Google Fonts and Poly Haven resources.

## Gemini operating model

Give Gemini `SKILL.md` as its single instruction skill. Make the engine, manifest and asset files available in the same working project. Gemini plans and writes the scene code; the engine executes and exports it. Gemini must have an execution environment capable of reading/writing files and opening the HTML page to operate autonomously. If the Gemini interface does not provide those capabilities, it can still author the project files, but the user must run the engine/export step.

## License note

The supplied archive does not include a reliable complete license record. Verify each asset's original license and commercial-use rights before publishing monetized videos. Poly Haven assets are identified by the source engine as CC0, but that does not establish the license of the user's GLB archive.

## Verification status

- GLB JSON chunks parsed successfully for all catalogue entries.
- Engine project markers, UI element IDs, asset resolver and API declarations checked in source.
- Inline JavaScript module passes `node --check`.
- ZIP integrity and JSON validity checks pass.
- Browser rendering, external CDN availability, animation playback and MP4 export remain unverified: local Chromium navigation was blocked by the execution environment. These require runtime verification in a compatible browser after the GitHub repository is populated.
