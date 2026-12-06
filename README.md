# Unvoid-Extractor
<div align="center">

# U • Unvoid Extractor

**Extract massive `.zip`, `.rar`, and `.tar` archives without needing double the disk space.**

[![Version](https://img.shields.io/badge/version-v1.0-white?style=flat-square&labelColor=09090b)](https://unvoid-extractor.netlify.app)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-zinc?style=flat-square&labelColor=09090b)](#installation)
[![License](https://img.shields.io/badge/license-All%20Rights%20Reserved-red?style=flat-square&labelColor=09090b)](#license)

[🌐 Official Website](https://unvoid-extractor.netlify.app) • [⬇️ Download Latest Release](../../releases/latest) • [🐛 Report a Bug](../../issues)

</div>

---

## Why Unvoid Extractor?

Standard archive tools require **2× storage** while unpacking—if you want to extract a 50 GB archive, your drive needs **100+ GB** free just to hold both the archive and the extracted files at the same time before you can delete the `.zip` or `.rar`.

**Unvoid Extractor** solves this by reclaiming disk space from your source archive **in real time while extracting**, alongside transparent storage compression and automatic deduplication—keeping your free disk space safe from the classic *"Not enough disk space"* failure.

---

## Key Features

- **Real-Time Disk Reclamation:** Frees physical space from the source archive continuously as files finish extracting—watch your `"Archive on Disk"` counter shrink live down to `0 B`.
- **Transparent Write-Time Storage Compression:** Automatically applies native NTFS and Compact OS compression as files are written, reducing unpacked disk usage without affecting compatibility.
- **Zero-Copy Deduplication:** Automatically detects identical files inside an archive and links them at the filesystem level so duplicates consume zero extra disk space.
- **Zero Data Loss Guarantee:** Every extracted entry is verified before any archive space is reclaimed. If a file is corrupted, truncated, or missing a password, your original archive is preserved untouched.
- **Safe `.unvoid_part` Atomic Staging:** Incomplete files stay isolated during extraction so Windows Explorer and other apps never open or lock half-written files.
- **Auto-Resume Crash Recovery:** Interrupted by a power cut or manual pause? Re-open the archive and resume right where you left off.
- **Encrypted Archive Support:** Supports password-protected `.zip` and `.rar` archives.

---

## Supported Formats

| Category | Extensions |
| :--- | :--- |
| **ZIP** | `.zip`, `.cbz`, `.epub`, `.jar` |
| **RAR** | `.rar`, `.part*.rar`, `.r00`, `.r01` *(including multi-part & solid archives)* |
| **TAR** | `.tar`, `.tar.gz`, `.tgz`, `.tar.bz2`, `.tbz2`, `.tar.xz`, `.txz` |

---

## Installation

1. Visit the **[Releases](../../releases/latest)** page (or **[unvoid-extractor.netlify.app](https://unvoid-extractor.netlify.app)**).
2. Download `UnvoidExtractor_v1.0_Windows.zip`.
3. Extract the folder and run **`UnvoidExtractor.exe`**.

### System Requirements
- **OS:** Windows 10 or Windows 11 (64-bit)
- **Drive Format:** **NTFS** (required for real-time storage reclamation and write-time compression)

---

## How to Use

1. Launch **`UnvoidExtractor.exe`**.
2. Click **Browse Archive...** to select your `.zip`, `.rar`, or `.tar` file (Unvoid will inspect contents and estimate storage overhead automatically).
3. Choose your **Output Directory** (and enter a password if the archive is encrypted).
4. Optional settings:
   - **Enable Write-Time NTFS Compression** *(Recommended)* — Keeps unpacked files compact on disk.
   - **Verify CRC32 Integrity** — Validates checksums before committing extracted files.
   - **Keep Source Archive** — Preserves the original archive skeleton instead of deleting it upon completion.
5. Click **Start Extraction** and monitor real-time speed, ETA, and space saved.

---

## FAQ

<details>
<summary><strong>Is my archive deleted if extraction fails or I enter the wrong password?</strong></summary>
No. Unvoid Extractor never deletes or destroys your source archive if any file fails integrity verification, encounters a permission issue, or needs a password.
</details>

<details>
<summary><strong>Can Windows apps still run files extracted with NTFS Compression?</strong></summary>
Yes. NTFS and Compact OS compression are handled natively by Windows—games, installers, documents, and executables work completely normally.
</details>

<details>
<summary><strong>What happens if I cancel or my PC shuts down mid-extraction?</strong></summary>
Unvoid saves progress to a recovery journal in your output folder. Next time you open the same archive and destination folder, it will prompt you to auto-resume.
</details>

---

## Feedback & Bug Reports

Found a bug or formatting issue with a specific archive? Please open an issue on the **[Issues](../../issues)** tab and include:
- Archive format (e.g., `.zip`, `.rar`, `.tar.gz`)
- Windows version
- Any error message displayed by Unvoid Extractor

---

## License

Copyright © 2026 **Unvoid Extractor**. All Rights Reserved.

This software is proprietary. Unauthorized copying, redistribution, modification, decompilation, or reverse engineering of the distributed binaries or assets without explicit permission from the author is strictly prohibited.
