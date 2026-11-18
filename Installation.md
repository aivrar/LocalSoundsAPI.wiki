# Installation

LocalSoundsAPI is fully portable: everything lives in one folder, with its own Python and audio tools. Nothing is installed into Windows.

## Requirements

| | |
|---|---|
| **OS** | 64-bit Windows 10 or 11 |
| **GPU** | NVIDIA GPU recommended (CPU works for Kokoro and Whisper) |
| **Disk** | ~2.1 GB for the runtime download, plus models (≈ 2 GB for Kokoro alone, ≈ 30 GB for every engine) |
| **Rights** | No administrator rights, system Python or 7-Zip needed |

For reference, on a two-GPU test machine every engine was loaded at once: **XTTS + Fish Speech + Kokoro + Whisper used ≈ 7 GB** on an RTX 3060 (12 GB), and **Stable Audio + ACE-Step + CLAP used ≈ 12 GB** on an RTX 3090 (24 GB). One mid-size GPU is plenty if you load only the engines you use; see [[Concurrency & Progress|Concurrency-and-Progress]].

## One-click install

1. **Get the code.** Clone it, or download **Source code (zip)** from the [latest release](https://github.com/aivrar/LocalSoundsAPI/releases/latest) and extract it anywhere (a short path such as `D:\LocalSoundsAPI` is best).

   ```powershell
   git clone https://github.com/aivrar/LocalSoundsAPI.git
   ```

2. **Double-click `install.bat`.** Setup downloads the portable Python environment and audio tools, verifies their SHA-256 checksums, and extracts them into place.
3. **The Launcher opens automatically.** Download the models you want from its **Models & Tools** tab, or let each engine download its model the first time you load it.

![The LocalSoundsAPI Launcher](images/launcher.png)

You can also double-click **`launcher.bat`** on a fresh clone. It notices the missing runtime and starts the installer for you.

### What the installer does

- Finds the newest GitHub release that has both dependency assets (currently the [v1.0 bundle](https://github.com/aivrar/LocalSoundsAPI/releases/tag/v1.0))
- Downloads `portable-python-env-v1.7z` and `bin.zip`, resuming if interrupted
- Verifies the SHA-256 digest GitHub publishes for each file
- Extracts Python into `python/` and FFmpeg, RubberBand and eSpeak-ng into `bin/`
- Leaves Windows and any system Python untouched

## Manual installation (fallback)

1. Open the [v1.0 dependency bundle](https://github.com/aivrar/LocalSoundsAPI/releases/tag/v1.0).
2. Download `portable-python-env-v1.7z` and extract it into the project folder (it creates `python/`).
3. Download `bin.zip` and extract it into the same folder (it fills `bin/`).
4. Check these files exist:

   ```text
   python/python.exe
   bin/ffmpeg/bin/ffmpeg.exe
   bin/rubberband/rubberband.exe
   bin/espeak-ng/libespeak-ng.dll
   ```

5. Double-click `launcher.bat`.

> Don't replace the bundled environment with `pip install -r requirements.txt`. The full ML and CUDA stack is pre-assembled in the release asset.

## Starting LocalSoundsAPI

| Way | What it does |
|---|---|
| `launcher.bat` | Desktop launcher: pick GPUs, run one or more instances, view logs, download models |
| `(portable) LocalSoundsAPI-Single.bat` | One instance on port **5006**, opens your browser |
| `(portable) LocalSoundsAPI-Multi.bat` | Several instances on consecutive ports |

Then open **http://127.0.0.1:5006** and continue with [[Getting Started|Getting-Started]].

## Updating

```powershell
git pull origin main
install.bat
```

If the runtime is already installed, `install.bat` only verifies it and opens the Launcher. Use `install.bat -Force` to reinstall the dependency bundle on purpose.

After the runtime and model downloads, LocalSoundsAPI runs fully offline.
