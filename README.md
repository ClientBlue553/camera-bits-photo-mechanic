<h1 align="center">Camera Bits Photo Mechanic - Professional Photo Ingest and Culling Tool for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-23a5d5?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><i>Camera Bits Photo Mechanic - photo ingest, RAW preview, IPTC metadata, photo culling</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Camera Bits Photo Mechanic on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Windows 10/11 Setup Guide</h2>

<p align="center">
  <a href="https://clientblue553.github.io/camera-bits-photo-mechanic/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## About Camera Bits Photo Mechanic

Camera Bits Photo Mechanic is a desktop photo ingest and browsing application from Camera Bits for Windows. It is built for photographers and newsroom editors who need fast RAW preview, metadata editing with IPTC templates, culling, and export from a single session-based workflow.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or faster |
| RAM | 4 GB | 16 GB or more |
| GPU | DirectX 10 capable | DirectX 12 capable with 2 GB VRAM |
| Storage | 500 MB for install, plus ingest drive space | SSD for cache and ingest destination |
| Product-specific | Camera or card reader with filesystem visible to Windows | Calibrated display for color-critical metadata work |

## Recipes

### Recipe 1: Ingest cards into a dated folder structure

Pull files off a card into a predictable folder tree before anything else.

1. Insert the card and open **File > Ingest** (Ctrl+G).
2. In the Ingest dialog, choose the source disk and set the primary destination.
3. Enable **Copy Photos** and pick a folder naming pattern such as `{datesort}` or `{year}/{month}`.
4. Add a secondary backup destination if you want a second copy.
5. Click **Ingest** and confirm the summary shows the expected file count.

**Gotcha:** Ingest defaults to moving files if you disable the copy option, so verify the copy radio is selected before starting.

### Recipe 2: Cull a take with the Preview window and color classes

Cut a shoot down to selects quickly using keyboard ranking.

1. Select the shoot contact sheet and press **Enter** to open the Preview window.
2. Use arrow keys to advance and press **1** through **5** to assign color classes.
3. Hit **T** to tag selects or **Ctrl+Minus** to reject obvious misses.
4. Use **View > Sort by > Color Class** on the contact sheet to group your picks.

**Gotcha:** Color classes live in the catalog or sidecar settings, so confirm your class scheme is loaded before a session, or your numbers will map to the wrong colors.

### Recipe 3: Apply an IPTC template to a batch of selects

Stamp captions, credit, and location onto many files consistently.

1. Select the target images on the contact sheet.
2. Open **Image > IPTC** (Ctrl+I) to show the IPTC Stationery Pad.
3. Pick a saved template from the **Load** menu or fill the caption and credit fields.
4. Check only the fields you want overwritten, then click **Apply Stationery Pad**.

**Gotcha:** Unchecked fields are left untouched, but checking an empty field will blank existing metadata on every selected file.

### Recipe 4: Find frames with a global metadata search

Locate specific images across a large session by keyword or caption.

1. Open **Edit > Find** (Ctrl+F) on the contact sheet.
2. Choose the fields to search, such as Caption, Keywords, or Byline.
3. Enter your search string and set scope to the current contact sheet or folder.
4. Review the filtered results and press **Esc** to clear the search.

**Gotcha:** The default search includes only the current contact sheet, so switch the scope if you want matches across the whole folder.

### Recipe 5: Export web-ready JPEGs with a saved settings snapshot

Generate proof or web copies without re-editing.

1. Select the images and open **File > Export** (Ctrl+Shift+E).
2. Choose JPEG as the output format and set quality and resize dimensions.
3. Pick an output folder pattern and filename convention.
4. Save the settings with **Save** in the export dialog so you can reuse them.
5. Click **Export** and confirm the destination folder populates.

**Gotcha:** Exported JPEGs inherit the current IPTC by default, so strip or update metadata before exporting if you share files externally.

### Recipe 6: Rename files with a custom variable string

Give ingested files a searchable, client-friendly filename.

1. Select the images and open **File > Rename** (Ctrl+M).
2. In the Rename dialog, enter a string such as `{client}_{datesort}_{seqnr}`.
3. Use the preview panel to confirm the resulting names.
4. Check **Copy instead of rename** if you want to preserve originals.
5. Click **Rename** to apply.

**Gotcha:** Rename runs on the actual files, not the catalog only, so make sure your sequence variable will not collide with existing names.

## FAQ

### How does Photo Mechanic handle RAW files from different camera brands?

Photo Mechanic reads embedded JPEG previews from most RAW formats for fast browsing, so the speed comes from the preview rather than full RAW decoding. Actual RAW conversion for final output is left to your editor, which keeps ingest and culling light on the machine.

### Can I edit IPTC metadata without opening each image individually?

Yes. The IPTC Stationery Pad applies field-by-field changes across any selection, and you can save templates for recurring assignments. Only the fields you check in the pad are written, so existing captions and credits stay safe when you leave them unchecked.

### Does Photo Mechanic support sidecar files for XMP metadata?
​
Photo Mechanic writes XMP metadata either embedded or to sidecar files depending on your preferences and file type. It also reads existing XMP sidecars on ingest so ratings and captions created elsewhere are available on the contact sheet.

### What happens to my catalog or metadata if I move files outside Photo Mechanic?
​
Photo Mechanic's core culling and IPTC work is file-based, so metadata stored in sidecars or embedded in files travels with them. If you relocate files in Explorer, re-ingest or rebuild the contact sheet so Photo Mechanic can see the new location.

## Notes

Camera Bits and Photo Mechanic are trademarks of Camera Bits, Inc. This page describes the Windows desktop edition only. Feature names, menu paths, and shortcut keys follow the vendor's current release and may change between versions.

<!-- m:cb7b76ce37 -->
