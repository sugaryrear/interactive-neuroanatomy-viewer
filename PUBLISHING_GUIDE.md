# Beginner guide: update and publish the fixed viewer

This update removes the external Three.js / jsDelivr imports that caused the blank canvas. The replacement renderer is built into `viewer.html`; it does not need a CDN, npm, or a separate library folder.

## 1. Download and test

1. Download the updated ZIP package.
2. Right-click it and choose **Extract All**.
3. Open the extracted folder.
4. Double-click `index.html` to open the portfolio page, or `viewer.html` to open the viewer directly.
5. Drag the brain to rotate it, use the mouse wheel to zoom, and right-drag (or Shift + drag) to pan.

The new viewer is self-contained, so it can run directly from a local file. It does not require Python or XAMPP.

## 2. Replace the files in your existing GitHub repository

Your existing repository is `https://github.com/sugaryrear/interactive-neuroanatomy-viewer`.

1. Open the repository on GitHub.
2. Click **Add file → Upload files**.
3. From the extracted update folder, select `index.html`, `viewer.html`, `README.md`, `PUBLISHING_GUIDE.md`, `LICENSE`, and `.nojekyll`.
4. Drag them into the GitHub upload area. If GitHub says the files already exist, that is expected: the new files will replace the old versions.
5. Scroll down and click **Commit changes**.

Make sure `index.html` and `viewer.html` remain at the repository root, not inside another folder.

## 3. Check the live site

After GitHub Pages finishes deploying, open:

- Portfolio homepage: <https://sugaryrear.github.io/interactive-neuroanatomy-viewer/>
- Direct 3D viewer: <https://sugaryrear.github.io/interactive-neuroanatomy-viewer/viewer.html>

If your browser still shows the old version, press **Ctrl + Shift + R** to force-refresh it.

## What changed

- Removed the Three.js imports from jsDelivr.
- Replaced the dependency-based scene with a self-contained Canvas 2D 3D mesh renderer.
- Kept mouse rotation, zoom, pan, camera presets, lesion selection, labels, visibility toggles, and wireframe mode.
- Updated the homepage and README to describe the actual renderer accurately.

## Medical and privacy note

This remains a schematic illustration based on a written description, not a patient-specific MRI/DICOM reconstruction or diagnostic tool. The original MRI screenshot is not included. Publish case details only with appropriate permission.
