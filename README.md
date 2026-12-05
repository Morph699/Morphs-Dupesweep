<img width="896" height="446" alt="image" src="https://github.com/user-attachments/assets/deb4611d-9121-4d69-a160-018b31f38fa5" />

### **Morphs DupeSweep — Perceptual Duplicate Finder & ZIP Repacker**

**Clean up bloated photo libraries and `.ZIP` archives without losing your originals—100% offline, private, and fast.**

Morphs DupeSweep scans your photos, folders, or `.ZIP` archives directly on your device using perceptual `dHash` fingerprinting and color verification. Review matches side-by-side, flag low-resolution clutter, and export clean `.ZIP` volumes or in-place Termux cleanup scripts—with zero cloud uploads required for scanning.

---

### **Key Features**
* **100% Local & Private Scanning:** All perceptual hashing, thumbnail caching (IndexedDB), and `.ZIP` re-packing happen locally in your browser or Android container.
* **Fast `.ZIP` Archive Mode & Smart File Picker:** Load `.ZIP` archives directly without extracting them first, add loose photos via your system file manager, or select folders directly in supported browsers.
* **Zero-RAM Streaming `.ZIP` Repacker:** Export **Clean Photos (Keepers Only)**, **Dupes Only**, or run **Quick Exact CRC-32 Dedupe**—with automatic multi-volume splitting (by MB or file count) and optional folder flattening.
* **Side-by-Side Visual Review:** Compare flagged photos with full resolution, file size, timestamp, and path details, or override decisions with one-tap **Keep / Move / Safe** actions.
* **Low-Resolution Image Finder:** Catch blurry thumbnails, micro-icons, and undersized images alongside duplicates.
* **Termux Power Integration:** Export `move_dupes.sh` scripts for in-place phone cleanup, or stream unlimited `.ZIP` volumes straight to phone storage via the local Termux HTTP receiver (`127.0.0.1:8765`).
* **Accessible & Customizable UI:** 10 high-contrast themes + Custom Theme Mixer, 4 typography scales, and a Safe Notch / Dead-Zone top buffer.

---

### **Tier Breakdown**

* **Core Free**
  * **Queue & Cap:** Up to **200 photos** per scan | Max **5 duplicates** per scan
  * **Similarity Mode:** Burst / Near-Identical (`dHash ≤ 8`)
  * **Low-Res Filter:** Off or Below Full HD (`< 1080px`)
  * **Auto-Keep Rule:** Keep Shortest Filename
  * **Extras:** Light & Dark themes, Small & Medium typography, single `.ZIP` export

* **Supporter Tier (Donation)**
  * **Queue & Cap:** Up to **500 photos** per scan | Max **8 duplicates** per scan
  * **Low-Res Filter:** Below HD (`< 720px`)
  * **Auto-Keep Rule:** Keep Oldest Timestamp (Original File)
  * **Extras:** Matrix Green theme + Bronze Supporter Crown

* **Standard Tier ($5.99)**
  * **Queue & Cap:** Up to **2,500 photos** per scan | Max **15 duplicates** per scan
  * **Similarity Mode:** Balanced Visual (`dHash ≤ 4`)
  * **Low-Res Filter:** Small Images (`< 400px`)
  * **Auto-Keep Rule:** Keep Largest File Size (Bytes)
  * **Extras:** Multi-volume `.ZIP` splitting, `move_dupes.sh` Termux script export, CSV Audit Reports, Cyber Yellow & Cyber Pink themes, Large (15px) typography

* **Pro Premier Tier ($11.99)**
  * **Queue & Cap:** **Unlimited photos**, **Unlimited duplicates**, **Unlimited archive size**
  * **Similarity Mode:** Exact Bit-Identical (`dHash = 0`) & Custom Hamming Distance Slider (`0–12`)
  * **Low-Res Filters:** Tiny Images (`< 300px`), Micro Thumbnails (`< 250px`), & Custom Minimum (`px`) Slider
  * **Auto-Keep Rule:** Keep Highest Resolution (`Width × Height`)
  * **Extras:** Direct Termux Localhost Pipe (`127.0.0.1:8765`) + 1-Line Termux Runner, JSON Audit Session Reports, all 10 Themes + **Custom Theme Mixer**, Extra Large (17px) typography

---

### **Links**
* **Standard License:** https://payhip.com/b/hmkfC
* **Pro Premier License:** https://payhip.com/b/d6sz3
* **Morphs Creations Store:** https://payhip.com/morphscreations
* **Support / Tip:** https://ko-fi.com/morph699 | https://paypal.me/morph699
