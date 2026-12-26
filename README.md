# MILK — Data Interface & Re-Mint Workflow

Welcome to the **MILK** repository. This project separates the **3D rendering engine** from your **token data**, allowing you to update 3D assets and prepare 1:1 re-mints without rebuilding or re-encrypting the core viewer.

> **Holder Access Required:** Must verify ownership of a collector's edition NFT before you can access `command-interface`.
---

## How It Works (The Simple Version)

Think of **MILK** as a permanent display case paired with a swappable artifact:

1. **The Display Case (`core-files`) - Permanent & Secure:**  
   The core viewer and config engine live permanently inside an immutable archive. The engine is encrypted at rest and decrypted in-memory only during authorized sessions. In other words, its source code never changes.
2. **The Data (`datasource`):**  
   Your token configurations (external GLB CID pin, SHA checksum, and display parameters) live secure in this repository.
3. **The Update Layer (`command-interface`):**  
   When you swap or re-pin a 3D `.glb` asset, `abstractions.js` recalculates its hash and updates `datasource` so your next re-mint stays reliable and accurate.
4. **The Re-Mint Receipt (Commit SHA):**  
   Every time `datasource` is committed for a re-mint, the **Git commit ID** serves as the unique fingerprint for that specific version—while the original **Build Signature** stays locked to the production viewer.

```
Immutable Engine (Never Changes)
 ├── animation_url: <core-renderer>
 ├── Build: <static-production-fingerprint>
 └── core-files (decrypted in memory)
 │
 ▼ (1 read per re-mint via API)
Mutable Data (Changes Over Time)
 └── github.com/<owner>/<repo>/datasource.json ──► returns { glbCid, sha256, ... }
```

## Key Concepts

| Concept | What It Means | Changes on Re-Mint? |
| :--- | :--- | :--- |
| **`Build Signature`** | Fingerprint of the original production viewer in archive | **No** (stays permanent) |
| **`Fingerprint`** | GitHub's commit hash of the `datasource` state used for a re-mint | **Yes** (new prints every rollout) |
| **`datasource`** | Public configuration data (GLB CID, SHA, settings) stored in this repo | **Yes** (updated when assets change) |
| **`core-files`** | Encrypted rendering logic inside the archive | **No** (static for collection lifecycle) |
| **`command-interface`** | Simple interface for updating local `datasource` values | **No** (lightweight helper layer) |

---

## Quick Flow: Preparing a Re-Mint

1. **Pin your 3D asset (`.glb`)** to IPFS using your preferred pinning service and copy the resulting CID.
2. **Update `datasource`** using `command-interface` so the new GLB CID and recalculated SHA are recorded.
3. **Commit the change** to this repository. Note the **Git commit ID**—this is your re-mint fingerprint.
4. **Point `animation_url` to the existing archive** (`<core-renderer>`). During re-mint, the engine reads your updated `datasource` **once** to bind the new state without needing a new build.

---

## Design Notes

* **One Fetch Per Re-Mint:** `core-files` pulls `datasource` from GitHub **only once per re-mint**, keeping normal viewing fast and within API limits.
* **No Secrets in the Viewer:** Because client-side rendering never requires write credentials, repository writes happen strictly through your own local/CI workflow.
* **Auditability:** Pairing the permanent **Build Signature** with the re-mint **Commit ID** guarantees that any re-minted token can always be traced back to both its exact viewer and its exact data.
