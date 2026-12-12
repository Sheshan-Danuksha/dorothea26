# Dorothea '26

A static event website and interactive camera experiences for the Catholic Students' Movement at Uva Wellassa University of Sri Lanka.

## Features

- Event landing page with event details, a countdown, and a calendar download.
- Browser-based augmented reality experience.
- Dorothea Moments camera experience with gesture recognition and optional photo sharing.

## Project structure

```text
.
├── index.html                 # Event landing page
├── ar.html                    # Augmented reality experience
├── moments.html               # Camera and gesture experience
├── assets/
│   └── fonts/
│       ├── HVDComicSerifPro.otf
│       └── README.md          # Font distribution and licensing reminder
├── .gitignore
└── README.md
```

The HTML pages stay in the repository root so their links and asset paths work with GitHub Pages configured to publish `/(root)`.

## Run locally

No build step or package installation is required. From the project folder, start a local server:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>. You can also use a local development server extension in your editor.

Camera access requires HTTPS or `localhost`. The AR and Moments experiences also need an internet connection to load their third-party libraries and recognition models.

## Publish with GitHub Pages

1. Push the project to a GitHub repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and the `/(root)` folder, then save.
5. Open the published HTTPS URL and test the camera experiences on a phone. Grant camera access when prompted.

For the best camera experience, open the site directly in Chrome on Android or Safari on iPhone, rather than inside an in-app browser.

## Before making the repository public

- Check that you have permission to publish and redistribute `HVDComicSerifPro.otf`. See [`assets/fonts/README.md`](assets/fonts/README.md). A public repository makes this file downloadable.
- This repository does not include a `LICENSE` file. Add a license if you want to grant others permission to reuse or modify the project; public visibility alone does not grant those rights.
- The interactive pages load third-party code and models from public CDNs. Review those providers' terms and availability before relying on them.

## Event details

- **Date:** Thursday, 17 December 2026
- **Time:** 6:30 PM onwards
- **Venue:** E1 Hall, Uva Wellassa University of Sri Lanka
