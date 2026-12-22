# OALL BCI-001 · Core

English · [中文](README.zh-CN.md)

The foundation of OALL BCI-001: connect a 16-channel EEG headset, acquire, save and process brain signals, and pass them to your own programs through a local interface. Your data stays on your computer or phone.

> This is companion software for a consumer electronics product. It is not a medical device and is not intended for diagnosis or treatment.
>
> The app, the concept manual and most of the documentation are currently in Chinese only. The desktop app and its installer are named OpenCiv BCI-001 (开源文明 BCI-001).

## What is included

| Part | Contents |
|---|---|
| Device connection | Set up the headset's Wi-Fi over USB (your home network or the headset's own hotspot), then acquire over Wi-Fi; a USB serial connection also works. Devices are discovered automatically, and a dropped stream reconnects automatically |
| Acquisition | BrainFlow reads 16-channel data compatible with Cyton + Daisy, aligned by acquisition time (handles Wi-Fi backlog and clock drift) |
| Signal processing | Display filtering (5–50 Hz band-pass, 50/60 Hz mains removal), µVrms and railed detection that match OpenBCI GUI; power spectrum, δ θ α β γ band power, values relative to a baseline; electrode contact checks and Fp1 impedance measurement |
| Signal workbench | Time series, power spectrum, band power, scalp map, 3D brain and timeline; five layouts; fit check |
| Saving | Record EEG (录制脑电) saves the raw data and your markers. The EEG library (脑电数据库) lists every recording: replay, rename, delete, inspect, or export to BDF. Sessions can be exported to BIDS |
| Developer interface | A local WebSocket (`ws://127.0.0.1:8765`) with raw EEG, band power, markers and more. Off by default; requires a key generated each time it is turned on. Examples in [`developer-kit/`](developer-kit/) |
| Concept manual | Concepts of EEG, electrodes, signal quality and signal processing; the "?" marks in the app link here. Content in [`content/glossary/`](content/glossary/) |
| WeChat mini program | `wechat/`: add a headset (pairing), signal workbench, EEG recording and EEG library. Acquisition and processing use `src/engine-ts/` (TypeScript) |

## Data and privacy

- No account, no cloud connection, nothing is uploaded.
- EEG is saved only when you choose to record. Recordings stay in the app's data folder on your computer (`%APPDATA%\OpenCiv-BCI-001`); you can open that folder or delete recordings from the app.
- The developer interface is off by default and listens only on your own computer (127.0.0.1).

## Development environment

| Software | Version | Used for |
|---|---|---|
| Windows | 10 / 11, 64-bit | Desktop development and packaging |
| [Node.js](https://nodejs.org/) | 22 | Interface, Electron, tests |
| [Python](https://www.python.org/) | 3.13 | Acquisition engine (BrainFlow) |
| WeChat DevTools | any recent version | Only for mini program development |

### First-time setup (Windows)

In the project root (PowerShell):

```powershell
npm.cmd ci
python -m venv engine/.venv
engine/.venv/Scripts/python.exe -m pip install -r engine/requirements-lock.txt
engine/.venv/Scripts/python.exe -m pip install -r engine/requirements-dev.txt
```

The engine must be installed in `engine/.venv`: in development the desktop app starts `engine/main.py` directly with `engine/.venv/Scripts/python.exe`.

### macOS (Conda)

```bash
conda env create -f environment-macos.yml
conda activate openbrain
npm run install:mac
npm run build
npm run start:mac
```

Without hardware, use `npm run start:demo`. Python dependencies for macOS are locked in `engine/requirements-macos-lock.txt`.

### Run

```powershell
npm.cmd run build
npm.cmd start
```

You can develop without an EEG headset:

```powershell
npm.cmd start -- --demo
```

`--demo` starts the development build and connects to a simulated device automatically (for development and tests only; the app itself does not offer a simulated device). After changing the interface, run `npm run build` again; after changing the engine (`engine/*.py`), just restart the app.

### WeChat mini program

```powershell
npm.cmd run build:wechat
```

This bundles `src/wechat/`, `src/engine-ts/` and related code into the files the mini program uses: `wechat/lib/core.js`, `wechat/lib/openbci.js`, `wechat/lib/jsqr.js` and `wechat/moment/lib/card.js`. Then import the `wechat/` folder in WeChat DevTools and replace the AppID in `project.config.json` with your own. In a development build, opening with `?demo=1` connects to a simulated device.

### Build the Windows installer

Compile the engine first, then package. Packaging only includes the engine already in `engine/dist`:

```powershell
engine/.venv/Scripts/python.exe -m PyInstaller --clean --noconfirm --onedir --name neurolink-engine --collect-all brainflow --distpath engine/dist --workpath engine/build --specpath engine engine/main.py
npm.cmd run package
```

The installer is written to `release/OpenCiv-BCI-001-Setup-<version>.exe`.

## Tests

```powershell
npm.cmd test
```

None of these tests need hardware: unit tests, engine tests (Python) and desktop interface tests (Electron with a simulated device). While working, `npm run test:changed` runs only the related tests, and `npm run test:quick` runs only the unit and engine tests. `tests/manual_*`, `capture-*`, `profile-*` and `*-current-connection` need a real device and are not part of the automated tests.

Type check and build: `npm run build`. Format: `npm run format:check` (Prettier and ruff).

## Repository layout

| Folder | Contents |
|---|---|
| `src/` | Desktop interface (React); `src/wechat/` and `src/engine-ts/` are the mini program's acquisition and processing |
| `electron/` | Desktop shell: windows, the restricted preload API, engine management, developer interface, local storage (recordings, sessions, library, export) |
| `engine/` | Python engine: BrainFlow acquisition, time alignment, filtering and spectrum, railed and contact checks, Wi-Fi setup |
| `wechat/` | WeChat mini program |
| `content/glossary/` | Concept manual (Markdown); see the README there for the writing guide |
| `developer-kit/` | Developer interface examples (Python, Node.js) |
| `docs/` | Principles, session data format, Wi-Fi setup notes |
| `tests/` | Automated tests |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) (with an [English summary](CONTRIBUTING.md#english-summary)) and the [principles](docs/product-principles.md) (in Chinese).

## License

[MIT](LICENSE). Third-party components are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
