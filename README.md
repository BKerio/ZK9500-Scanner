# ZK9500 Fingerprint Capture

**Fingerprint capture for the ZKTeco ZK9500 USB scanner, written in C# on .NET 8 for Windows.**

This project is the fingerprint component of SmartPOS. It talks to the ZK9500 through ZKTeco's **ZKFinger SDK**: it opens the first connected scanner, waits for a finger, extracts a fingerprint template and reports its size. It is currently a console test program that confirms the driver, the SDK and the scanner work together on an enrollment PC. The local HTTP service that SmartPOS will call is on the [Roadmap](#roadmap).

![.NET](https://img.shields.io/badge/.NET-8.0-512bd4)
![C#](https://img.shields.io/badge/C%23-12-239120)
![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078d4)
![Scanner](https://img.shields.io/badge/scanner-ZKTeco%20ZK9500-orange)
![SDK](https://img.shields.io/badge/ZKTeco%20SDK-5.2.0.26-lightgrey)

---

## Table of Contents

- [Highlights](#highlights)
- [Architecture](#architecture)
- [Repository Structure](#repository-structure)
- [How It Works](#how-it-works)
- [Quick Start](#quick-start)
- [Troubleshooting](#troubleshooting)
- [SDK Reference](#sdk-reference)
- [Deployment Notes](#deployment-notes)
- [Limitations](#limitations)
- [Roadmap](#roadmap)
- [Acknowledgements](#acknowledgements)

---

## Highlights

| | |
|---|---|
| **Scanner** | ZKTeco ZK9500, USB |
| **Runtime** | .NET 8 console app (`net8.0`, C# 12, nullable reference types on) |
| **SDK wrapper** | `libzkfpcsharp.dll` 1.0.0.1, ZKTeco's .NET binding (static class `zkfp2`) |
| **Native library** | `libzkfp.dll` (x64) plus `libzksensorcore.dll`, installed by the SDK setup |
| **Driver installer** | `Setup/setup.exe`, ZKTeco ZKBIOOnline SDK 5.2.0.26 |
| **Output** | One fingerprint template (up to 2,048 bytes); its size is printed to the console |
| **Platform** | Windows only, x64 |
| **Status** | Capture test program; HTTP service for SmartPOS is planned |

---

## Architecture

```
┌────────────────────────────────────────────────────────────┐
│                Program.cs  (.NET 8 console app)            │
│                                                            │
│   Init ─► GetDeviceCount ─► OpenDevice(0)                  │
│     ─► AcquireFingerprint, polled every 100 ms             │
│     ─► CloseDevice ─► Terminate                            │
└─────────────────────────────┬──────────────────────────────┘
                              │  managed calls (zkfp2.*)
                              ▼
┌────────────────────────────────────────────────────────────┐
│  libzkfpcsharp.dll   .NET wrapper, referenced from lib/    │
│                      and copied to the build output        │
└─────────────────────────────┬──────────────────────────────┘
                              │  P/Invoke
                              ▼
┌────────────────────────────────────────────────────────────┐
│  libzkfp.dll + libzksensorcore.dll   native, x64           │
│  loaded from C:\Windows\System32 (put there by setup.exe)  │
└─────────────────────────────┬──────────────────────────────┘
                              │  ZKTeco USB driver
                              ▼
                     ZK9500 scanner (USB)
```

---

## Repository Structure

```
ZK9500/
├── Program.cs              # Capture test: init → open → capture → close
├── ZK9500.csproj           # .NET 8 project; references the SDK wrapper
├── lib/
│   ├── libzkfpcsharp.dll   # ZKFinger .NET wrapper (used at build time)
│   └── libzkfp.dll         # Native ZKFinger library, x64
├── Setup/
│   ├── setup.exe           # ZKBIOOnline SDK 5.2.0.26 installer: USB driver + native DLLs
│   ├── FingerSetup.exe     # The same installer under another name (byte-identical)
│   ├── libzkfp.dll         # Copy of lib/libzkfp.dll
│   └── libzkfpcsharp.dll   # Copy of lib/libzkfpcsharp.dll
├── .gitignore              # Ignores bin/ and obj/
└── README.md
```

---

## How It Works

[`Program.cs`](Program.cs) runs one capture from start to finish. Each step stops the program with a message if it fails.

### 1. Initialise the SDK

`zkfp2.Init()` loads the native library and starts the SDK. Any result other than `ZKFP_ERR_OK` (`0`) prints `Init failed` and exits.

### 2. Find and open the scanner

`zkfp2.GetDeviceCount()` counts the connected ZKTeco scanners. If there are none, the program prints `No device found` and exits. Otherwise `zkfp2.OpenDevice(0)` opens the first scanner. If that returns a null handle, the program prints `Failed to open device` and exits.

### 3. Capture a fingerprint

The program prints `Place finger on scanner...` and calls `zkfp2.AcquireFingerprint` every 100 ms until it returns `ZKFP_ERR_OK`.

| Buffer | Size | Holds |
|---|---|---|
| `fpImage` | 1 MiB (1,048,576 bytes) | Raw fingerprint image |
| `fpTemplate` | 2,048 bytes | Fingerprint template extracted by the SDK |
| `size` | `int`, passed by reference | Template length written back by the SDK |

On success it prints `Fingerprint captured! Size: <n>`.

### 4. Clean up

`zkfp2.CloseDevice` releases the scanner and `zkfp2.Terminate` shuts the SDK down. The program prints `Done` and waits for **Enter** before closing the console window.

---

## Quick Start

### Prerequisites

- Windows 10 or 11, x64
- A ZKTeco ZK9500 scanner
- Administrator rights, to install the driver
- .NET 8 SDK

### Step 1 - Install hardware drivers

1. Connect the **ZK9500** via USB to the enrollment PC.
2. Run **`Setup/setup.exe`** (ZKTeco ZKBIOOnline SDK 5.2.0.26). `Setup/FingerSetup.exe` is the same file. The installer adds the ZKTeco USB driver and puts the native libraries `libzkfp.dll` and `libzksensorcore.dll` in `C:\Windows\System32` (x64) and `C:\Windows\SysWOW64` (x86).
3. If you can't use the bundled installer, download the **ZKTeco USB fingerprint driver** for your device from [ZKTeco](https://www.zkteco.com/), or use the driver CD or vendor package that ships with the scanner.
4. Open **Device Manager** and confirm the device appears under **Biometric devices** or **USB devices** without a warning icon.
5. If Windows installs a generic driver, replace it with ZKTeco's **ZKFinger** / **ZK9500** driver when prompted.

### Step 2 - Verify SDK libraries

The program needs three libraries:

| File | Kind | Needed for | Where it comes from |
|---|---|---|---|
| `libzkfpcsharp.dll` | .NET wrapper, 1.0.0.1 | Build and run | `lib/`, copied into the build output |
| `libzkfp.dll` | Native, x64 | Run | `C:\Windows\System32`, installed in Step 1 |
| `libzksensorcore.dll` | Native, x64 | Run | `C:\Windows\System32`, installed in Step 1 (not in this repo) |

Check that both native files are in `C:\Windows\System32` after Step 1. If capture fails after the driver install, copy the matching `libzkfp.dll` and `libzkfpcsharp.dll` from your ZKTeco **ZKFinger SDK** package. They must match the scanner firmware and SDK version.

> **Note:** `ZK9500.csproj` refers to a `libs\` folder, but the folder in this repo is `lib\`. The wrapper is still found and the build succeeds, but `lib/libzkfp.dll` is **not** copied to the build output. At run time Windows loads the copy in `System32` instead, which is why Step 1 is required.

### Step 3 - Install .NET 8 SDK

```bash
dotnet --version   # should be 8.x
```

Download: https://dotnet.microsoft.com/download/dotnet/8.0

### Step 4 - Build and run

```bash
git clone <your-repo-url> ZK9500
cd ZK9500
dotnet build
dotnet run
```

Expected output, after you place a finger on the scanner:

```text
Initializing...
Devices: 1
Place finger on scanner...
Fingerprint captured! Size: <template bytes>
Done
```

Press **Enter** to close the program.

---

## Troubleshooting

| What you see | Likely cause | What to do |
|---|---|---|
| `DllNotFoundException` mentioning `libzkfp.dll` | Native SDK library not installed | Run `Setup/setup.exe`, then check `C:\Windows\System32` (Step 2) |
| `Init failed` | The SDK could not start | Reinstall with `Setup/setup.exe` and reconnect the scanner |
| `Devices: 0` and `No device found` | Scanner not connected, or driver missing | Reconnect the USB cable and check Device Manager (Step 1) |
| `Failed to open device` | Another program has the scanner open, or the driver is faulty | Close other fingerprint software and try again; reinstall the driver |
| Stays at `Place finger on scanner...` | No capture has succeeded yet. Failed attempts are retried without a message | Press the finger flat on the glass. Stop with **Ctrl+C** |

---

## SDK Reference

All SDK calls go through the static class `libzkfpcsharp.zkfp2`. Every method that returns `int` uses the error codes below.

### Methods used by this program

| Method | Purpose |
|---|---|
| `int Init()` | Start the SDK |
| `int GetDeviceCount()` | Number of connected ZKTeco scanners |
| `IntPtr OpenDevice(int index)` | Open a scanner; returns `IntPtr.Zero` on failure |
| `int AcquireFingerprint(IntPtr devHandle, byte[] imgBuffer, byte[] template, ref int size)` | Capture an image and extract a template |
| `int CloseDevice(IntPtr devHandle)` | Release the scanner |
| `int Terminate()` | Shut the SDK down |

### Other methods in the wrapper

| Method | Purpose |
|---|---|
| `GetParameters` / `SetParameters` | Read or change device settings, such as image width and height |
| `AcquireFingerprintImage` | Capture an image only, without a template |
| `DBInit` / `DBFree` | Create or free an in-memory template database |
| `DBMerge` | Merge three captures of one finger into a single enrollment template |
| `DBAdd` / `DBDel` / `DBClear` / `DBCount` | Manage templates in the database by finger ID |
| `DBIdentify` | Search the database for a template; returns a finger ID and score |
| `DBMatch` | Compare two templates directly |
| `ExtractFromImage` | Extract a template from an image file |
| `BlobToBase64` / `Base64ToBlob` | Convert templates to and from Base64 for storage or transport |

### Error codes (`zkfperrdef`)

| Code | Name | Code | Name |
|---|---|---|---|
| `1` | `ZKFP_ERR_ALREADY_INIT` | `-12` | `ZKFP_ERR_BUSY` |
| `0` | `ZKFP_ERR_OK` | `-13` | `ZKFP_ERR_ADD_FINGER` |
| `-1` | `ZKFP_ERR_INITLIB` | `-14` | `ZKFP_ERR_DEL_FINGER` |
| `-2` | `ZKFP_ERR_INIT` | `-17` | `ZKFP_ERR_FAIL` |
| `-3` | `ZKFP_ERR_NO_DEVICE` | `-18` | `ZKFP_ERR_CANCEL` |
| `-4` | `ZKFP_ERR_NOT_SUPPORT` | `-20` | `ZKFP_ERR_VERIFY_FP` |
| `-5` | `ZKFP_ERR_INVALID_PARAM` | `-22` | `ZKFP_ERR_MERGE` |
| `-6` | `ZKFP_ERR_OPEN` | `-23` | `ZKFP_ERR_NOT_OPENED` |
| `-7` | `ZKFP_ERR_INVALID_HANDLE` | `-24` | `ZKFP_ERR_NOT_INIT` |
| `-8` | `ZKFP_ERR_CAPTURE` | `-25` | `ZKFP_ERR_ALREADY_OPENED` |
| `-9` | `ZKFP_ERR_EXTRACT_FP` | `-26` | `ZKFP_ERR_LOADIMAGE` |
| `-10` | `ZKFP_ERR_ABSORT` | `-27` | `ZKFP_ERR_ANALYSE_IMG` |
| `-11` | `ZKFP_ERR_MEMORY_NOT_ENOUGH` | `-28` | `ZKFP_ERR_TIMEOUT` |

---

## Deployment Notes

- **Windows only:** the ZKTeco native library and USB driver are Windows-only.
- **Install the SDK on every enrollment PC:** the build output contains only the .NET wrapper. The native libraries come from `System32`, so run `Setup/setup.exe` once on each PC that has a scanner.
- **64-bit:** `dotnet run` on 64-bit Windows starts a 64-bit process, which loads the x64 `libzkfp.dll` from `System32`. A 32-bit (x86) build would load the x86 copy from `SysWOW64` instead.
- **Old wrapper:** `libzkfpcsharp.dll` is a .NET Framework 2.0 assembly. It loads and runs under .NET 8 for the calls this program makes.
- **Licensing:** the installer and DLLs in `Setup/` and `lib/` are ZKTeco's. Check ZKTeco's license terms before you publish this repository.

---

## Limitations

- **One capture per run.** The template is not saved, returned or compared with anything; only its size is printed.
- **First scanner only.** The program always opens device index `0`.
- **No timeout.** The program waits until a capture succeeds or you stop it.
- **Errors in the capture loop are silent.** A device error looks the same as "no finger yet", because every non-zero result is retried without a message.
- **No HTTP service yet.** SmartPOS cannot call this program; see the [Roadmap](#roadmap).
- **Native DLL is not copied to the build output** because of the `libs\` / `lib\` path mismatch in `ZK9500.csproj`.

---

## Roadmap

- [ ] Fix the `ZK9500.csproj` paths (`libs\` → `lib\`) so `libzkfp.dll` is copied to the build output
- [ ] Report SDK error codes in the capture loop and add a capture timeout
- [ ] Return the template as Base64 (`zkfp2.BlobToBase64`)
- [ ] Local HTTP service for SmartPOS on `http://127.0.0.1:17890` with `GET /health`, `POST /capture` and `POST /check-duplicate`
- [ ] Enrollment from three captures merged with `DBMerge`
- [ ] Duplicate check against enrolled templates with `DBInit`, `DBAdd` and `DBIdentify`
- [ ] Run as a Windows service so it starts with the enrollment PC

---

## Acknowledgements

- [ZKTeco](https://www.zkteco.com/) for the ZK9500 scanner, the USB driver and the ZKFinger SDK

Use of the ZKTeco driver, SDK and libraries is subject to ZKTeco's license terms.
