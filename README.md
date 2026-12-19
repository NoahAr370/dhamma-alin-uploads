# dhamma-alin-uploads

Public object storage for the **ဓမ္မအလင်း (Dhamma Alin)** app — uploaded
gallery images, book covers and PDFs live here permanently.

- Layout mirrors the backend's local upload dir: `src/uploads/<key>`
  (e.g. `src/uploads/images/<uuid>.jpg`, `src/uploads/books/<uuid>.pdf`).
- Served through the jsDelivr CDN:
  `https://cdn.jsdelivr.net/gh/NoahAr370/dhamma-alin-uploads@main/src/uploads/<key>`
- Written by the backend (`STORAGE_PROVIDER` GitHub mode) whenever an admin
  uploads a file through `POST /api/upload`, so files survive Render redeploys
  and restarts.

Do not edit or delete files here by hand — the app's MongoDB stores the
resulting URLs.
