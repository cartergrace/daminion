<h1 align="center">Daminion - Digital Asset Management and Photo Cataloging on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-44cc11?style=flat&labelColor=1f2328" alt="Version v1.0"></p>

<p align="center"><i>Daminion - photo cataloging, facial recognition, metadata sync, version control</i></p>

<p align="center"><img src="./assets/cover.png" alt="Daminion on Windows, reference page banner" width="100%"></p>

<h2 align="center">💾 Quick Setup for Windows</h2>

<p align="center">
  <a href="https://cartergrace.github.io/daminion/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Daminion

Daminion is a digital asset management application from Daminion Software for organizing photos, video, and documents in a local or shared catalog. It combines tagging, facial recognition, version tracking, and metadata synchronization in a Windows desktop client backed by a server catalog.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | DirectX 10 capable | DirectX 11 capable with 2 GB VRAM |
| Storage | 1 GB for app, separate drive for catalog | SSD for catalog database and previews |
| Network | Local catalog only | Shared server catalog over LAN |
​
## Recipes

### Recipe 1: Import a photo folder into a new catalog

Bring a folder of images into a fresh catalog so they become searchable.

1. Choose **File > New Catalog**, name it, and pick a storage location on a fast drive.
2. Select **File > Import > Files and Folders** or press **Ctrl+I**.
3. Point the import dialog at your source folder and enable **Add to Catalog**.
4. Check **Import metadata from files** and click **Import**.

**Gotcha:** Embedded XMP is read only if the sidecar files sit next to the originals, so copy the whole folder, not just the JPEGs.

### Recipe 2: Tag faces with facial recognition

Group people across a catalog so you can filter by who appears in a shot.

1. Open the **People** tag panel and click **Start Face Detection** on a selected folder.
2. Review the detected faces in the **Unassigned Faces** tray.
3. Type a person name into the label field and confirm to create or match the person tag.
4. Repeat for each tray entry, then use **Group Similar Faces** to speed up repeats.
​
**Gotcha:** Face detection works on rendered previews, so RAW-only originals without previews will be skipped until previews finish building.
​
### Recipe 3: Version-control an edited image

Keep the original and an edited copy linked under one catalog item.

1. Select the original file in the catalog and open **Item > Versions > Add Version**.
2. Choose the edited file (PSD, TIFF, or JPEG) in the dialog.
3. Mark the new file as the **current version** or keep the original as primary.
4. Switch between versions from the **Versions** panel to compare.

**Gotcha:** Deleting the latest version does not automatically promote the previous one, so set the new primary manually before removing files.

### Recipe 4: Sync metadata to files on disk

Push catalog edits back into the actual files so tags survive outside Daminion.

1. Select the items you edited and choose **Item > Actions > Write Metadata to Files**.
2. Pick which fields to export in the **Metadata Sync** dialog (keywords, rating, description).
3. Confirm the target format: sidecar XMP for RAW, embedded for JPEG and TIFF.
4. Let the sync finish and check the status column for any skipped files.

**Gotcha:** Read-only files or network shares without write permission fail silently, so watch the sync log for permission errors.

### Recipe 5: Save a search as a smart tag

Turn a repeated filter into a one-click collection that updates itself.

1. Build your filter in the **Search** panel (for example rating 4 stars plus a place tag).
2. Click **Save Search** and give it a name.
3. Choose **Saved Search** from the tag tree to pin it as a smart tag.
4. Select it later to re-run the same filter against the current catalog.

**Gotcha:** Saved searches evaluate live, so newly imported items matching the rules appear instantly, but deleted tags break the query until re-saved.

### Recipe 6: Share a catalog across a workgroup

Put the catalog on a server so several workstations can work from the same data.

1. Install **Daminion Server** on the host machine and create a shared catalog.
2. Add users and assign roles (viewer, editor, admin) in the **Server Administration** panel.
3. On each workstation, connect the desktop client to the server catalog via **File > Open Catalog > Network**.
4. Import media from the server-side shared folder, not local drives.

**Gotcha:** Workstations must see the media files at the exact same path as the server, or thumbnails render but originals fail to open.

## FAQ

### How does Daminion store thumbnails and previews?
It keeps them in the catalog database separate from the originals, so the catalog drive needs free space roughly proportional to the preview size settings you choose.

### Can Daminion read metadata that was written by other tools?
Yes, it imports standard EXIF, IPTC, and XMP on ingest. Fields it does not map by default can be remapped in the metadata mapping settings.

### What happens to tags if I move files outside Daminion?
The catalog tracks files by path, so moving them with Windows Explorer flags the items as missing until you relocate them via the Rescan or Relink command.

### Does Daminion handle video metadata the same as photos?
It reads common video container metadata and generates preview frames, but writing metadata back is limited compared to JPEG and TIFF handling.

## Notes

Daminion is a trademark of Daminion Software. Windows is a trademark of Microsoft Corporation. Feature names, menu paths, and file handling described here follow current Daminion desktop releases and may differ slightly between versions and editions.

<!-- m:6b267b36b9 -->
