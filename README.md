# Interactive Neuroanatomy Viewer

A browser-based 3D neuroanatomy demonstration built with **HTML, CSS, and dependency-free JavaScript**. It presents a schematic brain model with a highlighted right frontal parasagittal lesion and interactive anatomical controls.

> **Live demo:** https://sugaryrear.github.io/interactive-neuroanatomy-viewer/

## What it demonstrates

- Interactive 3D mesh rendering in an HTML Canvas (no external JavaScript libraries or CDN requests).
- Mouse-controlled orbit, zoom, and pan.
- Click-to-select lesion highlighting.
- Toggleable brain, lesion, falx cerebri, superior sagittal sinus, labels, and wireframe.
- Preset superior, anterior, right-side, and oblique camera views.
- Responsive interface for desktop and mobile browsers.

## Run it locally

No installation, package manager, or build step is required.

1. Download or clone this repository.
2. Open `index.html` in a modern browser, or open `viewer.html` directly for the full viewer.
3. Drag over the brain to rotate, use the mouse wheel to zoom, and right-drag to pan.

Because the project uses no ES modules, remote libraries, or external assets, it can also run from a local `file://` URL.

## Controls

| Input | Action |
|---|---|
| Left mouse drag | Rotate the model |
| Mouse wheel | Zoom in and out |
| Right mouse drag or Shift + drag | Pan the camera |
| Click the highlighted lesion | Select / deselect the lesion |
| Reset / Focus lesion | Restore the camera or zoom toward the highlighted region |
| Visibility toggles | Show or hide model structures and labels |

## Deploy with GitHub Pages

1. Create a **public** GitHub repository named `interactive-neuroanatomy-viewer`.
2. Upload the contents of this folder to the repository's top level. Make sure `index.html` is at the top level, not inside another nested folder.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then save.
6. The live site will be available at `https://sugaryrear.github.io/interactive-neuroanatomy-viewer/` after deployment completes.

GitHub Pages republishes the static site when you commit changes to the configured branch.

## Project structure

```text
interactive-neuroanatomy-viewer/
├── index.html       # Portfolio landing page with embedded live demo
├── viewer.html      # Full interactive 3D viewer
├── README.md        # Project overview and setup instructions
├── PUBLISHING_GUIDE.md
├── LICENSE
└── .nojekyll
```

## Technical notes and limitations

- The 3D brain and anatomical structures are procedurally generated schematic meshes rendered with a custom JavaScript Canvas renderer. They are not derived from a DICOM volume or a segmented MRI series.
- The lesion's position is an illustrative placement based on a written description. The viewer must not be interpreted as proving exact lesion boundaries, venous sinus invasion, compression, or attachment.
- The supplied text contains more than one lesion measurement. The interface identifies the formal report's `13 × 15 × 12 mm` measurement and flags the alternate `14 × 9 × 10 mm` note as a discrepancy. Confirm the measurement with the original radiology report.
- The original MRI screenshot has deliberately been excluded from this repository to avoid publishing scan identifiers or personal health information.
- This is an educational visualization, not a diagnostic device and not a substitute for a radiologist's interpretation.

## Privacy before publishing

A public GitHub repository and its GitHub Pages website can be viewed by anyone. Do not upload patient names, dates of birth, accession numbers, original scans, reports, or other identifiable health information. Publish case-specific clinical details only when you have the appropriate permission. This demo package excludes the source screenshot, but the remaining illustrative case description should still be reviewed before public release.

## License

This project is provided under the MIT License. See [LICENSE](LICENSE).
