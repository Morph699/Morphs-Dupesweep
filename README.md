<img width="832" height="1248" alt="image" src="https://github.com/user-attachments/assets/516c6bf9-042b-4a87-b5a8-67b2060e0511" />

Morphs DupeSweep — Comprehensive Application Profile & Technical Description

1. Executive Summary & Core Mission

Morphs DupeSweep is an ultra-fast, air-gapped perceptual photo deduplication,
triage, and streaming ZIP re-packing engine. Built specifically to eliminate
memory ceilings, system stalls, and sandbox permission roadblocks on mobile
devices (Android WebViews, PWAs, Termux) and desktop browsers, DupeSweep
processes massive photo libraries entirely client-side.

By decoupling scanning from local file system mutations, DupeSweep enables users
to analyze directories and monolithic .zip archives at binary speeds, isolate
identical and near-burst shots via 64-bit difference hashing (dHash) with
perceptual color sanity gates, and export either cleaned libraries or duplicate
quarantine sets with zero quality loss.

2. Architectural Highlights & Specialized Subsystems

2.1. Zero-RAM Streaming ZIP & Pass-Through Engine

  - Direct Central Directory Parsing: Parses the central directory (EOCD / CD)
    from the terminal bytes of .zip archives (including Zip64 structures)
    without decompressing or expanding the archive into device storage.
  - Lossless STORE Pass-Through: When re-packing .zip volumes from an existing
    archive, DupeSweep extracts raw compressed slices (localOffset to
    compressedSize) directly from the carrier file, copying them with
    bit-for-bit fidelity without incurring decompression-recompression cycles or
    generational compression loss.
  - Intelligent Auto-Split Volumes: Dynamically calculates volume sizes and
    chunks large photo collections across user-defined caps (60 MB, 90 MB, 120
    MB, 200 MB, or unlimited) and file thresholds (100, 250, 500, or unlimited)
    to prevent cloud upload stalls and Android memory buffer crashes.

2.2. Dual-Layer Perceptual Analysis Engine

  - 64-bit Difference Hashing (dHash): Downsamples images offscreen to a 9×8
    matrix to compute directional luminance gradients, yielding a 64-bit integer
    hash capable of detecting rotated, resized, and compressed copies.
  - Hamming Distance Sensitivity Tuning:
      - dHash = 0: Bit-identical clones.
      - dHash ≤ 4: Balanced visual matching (detects minor re-encodes and
        micro-edits).
      - dHash ≤ 8: Burst sequence / near-identical visual triage.
      - Custom (0–12): User-controlled thresholding.
  - 4-Quadrant RGB Color Sanity Verification: Prevents false matches between
    images sharing identical brightness contours but divergent color
    distributions by dividing images into 4 spatial zones and enforcing color
    difference ceilings (<45 mean quadrant Euclidean delta).
  - 64 KB Header Sniffer: Bypasses canvas decoding during directory scans by
    probing the first 65,536 bytes for raw PNG, JPEG (SOF0–SOF3), and WebP
    dimension chunks, extracting native dimensions instantly.
  - Low-Resolution Filter: Targets orphaned thumbnails and micro-sized junk
    images below customizable minimum thresholds (<250px, <300px, <400px,
    <720px, <1080px).

2.3. High-Speed Termux Localhost Bridge (127.0.0.1:8765)

  - Local HTTP/PUT Bridge: Connects to a one-line Python server running in
    Termux, piping generated .zip volumes straight to internal storage
    (/sdcard/Download/dupesweep) over loopback at unthrottled bus speeds.
  - Android WebView Shield: Bypasses WebView limitations
    (IllegalArgumentException: Can only download HTTP/HTTPS URIs) and clipboard
    freeze limits when operating on large datasets.
  - Deep /sdcard/ Shell Script Generator: For localized triage without
    re-packing, generates robust Bash scripts (move_dupes.sh) that scan up to 8
    levels deep across /sdcard/Pictures, /sdcard/DCIM, and /sdcard/Download to
    relocate duplicates into an isolated _Morphs_Duplicates folder. Features an
    automated file cap guard (\le 500 entries) to prevent clipboard/buffer
    exhaustion.

2.4. Persistent Fingerprint & Thumbnail Cache (IndexedDB v3)

  - Central Directory Signature Indexing: Generates SHA-256 signatures of
    central directory indexes to link archives directly to fingerprint records.
    Reopening an archive recalls previous scan results instantly.
  - CRC-32 & File Metadata Mapping: Keyed by CRC-32 and file sizes (crcKey),
    eliminating repetitive perceptual scans when files are reloaded or
    re-queued.
  - Dedicated Thumbnail Store: Stores lightweight, pre-rendered 180×180 JPEG
    thumbnails (0.72 quality) inside an isolated object store (thumbs),
    providing immediate UI rendering upon session restoration.

2.5. Morphs Dynamic Theme Mixer & Ergonomics

  - Full Token Palette Interpolation: Features the master 10-theme high-contrast
    WCAG AAA catalog (theme-slate, theme-stealth, theme-matrix, theme-yellow,
    theme-pink, theme-dracula, theme-blood, theme-nordic, theme-solarized,
    theme-amber).
  - Runtime Blending (Zero White-Out): The built-in Theme Mixer dynamically
    blends any two base themes at arbitrary ratios (0–100%), calculating
    contrasting text colors, muted badges, borders, and accent glows in-memory
    without falling back to default white button backgrounds.
  - Hardware Dead-Zone Spacer: Inserts an adjustable 52px top buffer to shift
    clickable interface elements below camera cutouts, notches, and physical
    digitizer dead-zones.

3. Workflow & Functional Stages

   [STEP 1: INGESTION]          [STEP 2: SCAN & CLASSIFY]       [STEP 3: REVIEW & EXPORT]
 ┌──────────────────────┐      ┌─────────────────────────┐     ┌────────────────────────┐
 │ • Load .ZIP Archive  │ ───► │ • 64 KB Header Sniffing │───► │ • Cluster Pager        │
 │ • Queue Loose Photos │      │ • dHash (64-bit matrix) │     │ • Side-by-Side Review  │
 │ • Direct Folder (PC) │      │ • Color Sanity Filtering│     │ • Auto-Split Volumes   │
 │ • JSON/CSV Audit     │      │ • Low-Res Extraction    │     │ • Termux / Cloud Export│
 └──────────────────────┘      └─────────────────────────┘     └────────────────────────┘

1.  Step 1: Pick Your Files
      - Load monolithic .zip archives directly, select multi-file batches from
        photo pickers, or point to local directories using the File System
        Access API.
      - Telemetry counters display queued files, processed counts, and active
        storage modes.
2.  Step 2: Check for Dupes & Rules
      - Select similarity modes (Exact, Balanced, Burst, or Custom) and
        configure minimum resolution filters.
      - Choose Smart Auto-Keep Rules: Highest Resolution, Largest File Size,
        Oldest Timestamp (Original File), or Shortest Filename.
      - Run, pause, resume, or cleanly abort background scanning with progress
        tracking.
3.  Step 3: Review & Triage (Dupes Tab)
      - Paginated card clusters display keepers and flagged copies with instant
        visual badging (KEEPER, MOVE, LOW-RES, SAFE).
      - Dropdown overrides per card allow manual reassignment.
      - Full-screen Side-by-Side Inspection modal provides comparative analysis
        with live metadata overlays and keeper selection.
4.  Step 4: Save & Export (Export Tab)
      - Target Selection: Pack clean keeper libraries, pack marked duplicates,
        or run a rapid CRC-32 bit-identical deduplication pass.
      - Delivery Mode Selection:
          - Termux (Phone): Pipes .zip packages straight to Android storage via
            127.0.0.1:8765, or generates deep-scanning move_dupes.sh shell
            scripts.
          - Direct / PC / Cloud: Initiates browser downloads, uploads volumes to
            temporary HTTPS endpoints (TmpFiles with Google Drive / Dropbox
            handoffs), or executes in-place folder moves.
          - Audits: Exports structured JSON and CSV session logs.

4. Key Specifications Table

| Feature / Metric            | Specification                                                         |
| :-------------------------- | :-------------------------------------------------------------------- |
| **Target Baseline**         | HTML5 / Vanilla ES6+ Single-File Web App                              |
| **Storage Engine**          | IndexedDB v3 (Stores: `fingerprints`, `sessions`, `thumbs`)           |
| **Archive Formats**         | Standard `.zip`, Zip64, lossless STORE pass-through                   |
| **Image Formats Supported** | JPEG, PNG, WebP, GIF, BMP, AVIF, HEIC/HEIF                            |
| **Hashing Algorithm**       | 64-bit Perceptual Gradient Difference Hashing (`dHash`)               |
| **Color Gate**              | 12-channel, 4-quadrant RGB mean difference checking                   |
| **Volume Split Caps**       | 60 MB, 90 MB, 120 MB, 200 MB, or Unlimited                            |
| **Max Files Per Volume**    | 100, 250, 500, or Unlimited                                           |
| **Termux Pipeline**         | Pure HTTP loopback PUT stream on port `8765`                          |
| **Cloud Bridge Node**       | HTTPS TmpFiles ephemeral 1-hour bridge (for files $\le 95\text{ MB}$) |
| **Theme System**            | 10 WCAG AAA standard palettes + dynamic 2-theme interpolation mixer   |
| **Typography Modes**        | Small (11px), Medium (13px), Large (15px), Extra Large (17px)         |
| **Reset Standard**          | 100% In-Memory RAM Hot Reset (zero `window.location.reload()` calls)  |

