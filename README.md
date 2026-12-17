# Interactive Neuroanatomy Viewer

A browser-based 3D neuroanatomy demonstration built with **Three.js**, HTML, CSS, and JavaScript. The project presents a schematic brain model with a highlighted right frontal parasagittal lesion and interactive anatomical controls.

> **Live demo:** Replace this placeholder after deployment: `https://YOUR-GITHUB-USERNAME.github.io/interactive-neuroanatomy-viewer/`

## What it demonstrates

- Interactive 3D scene rendered with WebGL.
- Mouse-controlled orbit, zoom, and pan using Three.js `OrbitControls`.
- Click-to-select lesion highlighting.
- Toggleable brain, lesion, falx cerebri, superior sagittal sinus, labels, and wireframe.
- Preset superior, anterior, right-side, and oblique camera views.
- Responsive interface for desktop and mobile browsers.

## Run it locally

No build tools or package installation are required. The Three.js modules are loaded from jsDelivr, so an internet connection is required.

**Option A — quickest:** Open `index.html` in a modern browser. If the browser blocks JavaScript modules from a local file, use Option B.

**Option B — recommended:** Open a terminal in this project folder and run:

```bash
py -m http.server 8000
```

Then visit <http://localhost:8000>.

On systems where `py` is unavailable, try:

```bash
python -m http.server 8000
```

## Controls

| Input | Action |
|---|---|
| Left mouse drag | Rotate the model |
| Mouse wheel | Zoom in and out |
| Right mouse drag | Pan the camera |
| Click the highlighted lesion | Select the lesion |
| Reset / Focus lesion | Restore the camera or center the highlighted region |
| Visibility toggles | Show or hide model structures and labels |

## Deploy with GitHub Pages

1. Create a **public** GitHub repository named `interactive-neuroanatomy-viewer`.
2. Upload the contents of this folder to the repository's top level. Make sure `index.html` is at the top level, not inside another nested folder.
3. Open the repository's **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then save.
6. Wait for the Pages deployment to complete. The live site will be shown in **Settings → Pages** and will usually be `https://YOUR-GITHUB-USERNAME.github.io/interactive-neuroanatomy-viewer/`.
7. Replace the Live demo placeholder near the top of this README with your actual URL.

GitHub Pages publishes static files, which is exactly what this project needs. Every push to the configured branch republishes the site.

## Project structure

```text
interactive-neuroanatomy-viewer/
├── index.html       # Portfolio landing page and embedded live demo
├── viewer.html      # Full interactive Three.js viewer
├── README.md        # Project overview and setup instructions
├── PUBLISHING_GUIDE.md
├── LICENSE
└── .nojekyll
```

## Technical notes and limitations

- The anatomical meshes are procedurally generated schematic geometry. They are not derived from a DICOM volume or a segmented MRI series.
- The lesion's position is an illustrative placement based on a written description. The viewer must not be interpreted as proving exact lesion boundaries, venous sinus invasion, compression, or attachment.
- The supplied text contains more than one lesion measurement. The interface identifies the formal report's `13 × 15 × 12 mm` measurement and flags the alternate `14 × 9 × 10 mm` note as a discrepancy. Confirm the measurement with the original radiology report.
- The original MRI screenshot has deliberately been excluded from this repository to avoid publishing scan identifiers or personal health information.
- This is an educational visualization, not a diagnostic device and not a substitute for a radiologist's interpretation.

## Privacy before publishing

A public GitHub repository and its GitHub Pages website can be viewed by anyone. Do not upload patient names, dates of birth, accession numbers, original scans, reports, or other identifiable health information. Publish case-specific clinical details only when you have the appropriate permission. This demo package excludes the source screenshot, but the remaining illustrative case description should still be reviewed before public release.

## License

This project is provided under the MIT License. See [LICENSE](LICENSE).
