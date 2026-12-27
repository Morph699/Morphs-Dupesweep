<img width="832" height="1248" alt="image" src="https://github.com/user-attachments/assets/f2f4db5e-7fcb-4a59-a3af-e041779d3519" />

### Morphs DupeSweep — Perceptual Duplicate Hunter & ZIP Re-Packer
**Tagline:** Find near-identical photos, burst shots, and low-res clutter offline.

**Overview:**
Morphs DupeSweep uses a 12-worker perceptual dHash + color-sanity engine to detect exact and visually similar duplicate photos—even when resized or re-saved. Cached fingerprints and thumbnails in IndexedDB make repeat scans near-instant while keeping your original storage untouched until you choose to act.

**Key Features:**
* **Perceptual & Exact Duplicate Detection:** Catch burst shots (`dHash ≤ 8` on Free), balanced visual matches (`dHash ≤ 4` on Standard+), exact bit-identical files (`dHash = 0`), or custom Hamming thresholds (`0–12` on Pro).
* **Low-Res Finder & Smart Auto-Keep:** Flag small/micro thumbnails (`<1080px` down to `<250px` / custom px) and automatically pick Keepers by shortest filename, oldest timestamp, largest file size, or highest resolution.
* **Side-by-Side Visual Review:** Compare Keeper vs. Duplicate metadata, resolution, and file size before marking files as Keep, Dupe, or Safe.
* **1-Tap Termux Move & Undo:** Move marked duplicates into `_Morphs_Duplicates` in-place via the Universal MC Termux Server with full Undo support (Pro), export `move_dupes.sh` (Standard+), or pack Clean / Dupes / Exact-Deduped `.ZIP` volumes.
* **11-Theme Engine:** 10 presets + Custom Theme Mixer (Pro), Wake Lock, and Notch Safe-Zone Buffer.

**Tier Quotas:**
* **Core Free:** Up to **15** photos scanned & **15** duplicates (extras inside `.ZIP` excluded)
* **Donation / Supporter:** Up to **25** photos & **25** duplicates + Oldest Timestamp & `<720px` filter
* **Standard ($5.99):** Up to **50** photos & **50** duplicates + `dHash ≤ 4`, Largest Size Auto-Keep, `.CSV` & `move_dupes.sh`
* **Pro ($11.99):** **Unlimited** photos & duplicates + Exact/Custom dHash, Highest-Res Auto-Keep, Micro/Custom Low-Res filters, 1-Tap Termux Move & Undo, JSON reports & Theme Mixer
