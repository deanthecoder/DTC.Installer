[![Twitter URL](https://img.shields.io/twitter/url/https/twitter.com/deanthecoder.svg?style=social&label=Follow%20%40deanthecoder)](https://twitter.com/deanthecoder)

# DTC.Installer

**DTC.Installer** is a cross‑platform packaging helper for .NET applications.
It is designed to live *inside* your repo (often as a Git submodule) and give you
a single, repeatable command to package applications for Windows, macOS and Linux.

The goal is not to replace platform‑native tooling, but to *orchestrate it consistently*
with minimal configuration and sensible defaults.

---

## What it does

At a high level, the tool:

- Locates your `.csproj` automatically (or uses an explicit path if provided)
- Runs `dotnet publish` with the correct runtime(s)
- Generates installers using platform‑native tools
- Produces clean, versioned output in a predictable `dist/` layout
- Persists all configuration in a single `packaging.json` file
- Can install command-line applications onto the platform command path

Once configured, packaging your app is a **one‑command operation**.

---

## Supported platforms

### Windows
- Uses **Inno Setup 6** (`ISCC.exe`) to build a `.exe` installer
- Handles versioning, icons, metadata, and install layout
- Automatically appends `.exe` where required

### macOS
- Builds **both Apple Silicon and Intel** runtimes by default
- Produces drag‑and‑drop **`.dmg` installers**
- Generates a proper `.app` bundle with `Info.plist`
- Automatically creates a bundle identifier if missing
- Includes an `Applications` shortcut inside the DMG

For command-line applications, the DMG contains a native `.pkg` that installs the payload beneath `/usr/local/lib` and exposes the command through `/usr/local/bin`.

### Linux

Add `"Linux": { "RuntimeIdentifiers": ["linux-x64"] }` to `packaging.json` and update the Installer submodule to a version with Linux support. The shared workflow builds one `.tar.gz` per listed runtime on Ubuntu. Each archive extracts into a directory named after the product and preserves executable permissions. Set the workflow input `build_linux` to `false` to skip it for a particular run.

---

## Requirements

- **Python 3.9+**
- **.NET SDK** matching your target project
- **Inno Setup 6** (Windows packaging only)
- **macOS:** built‑in `hdiutil` (no extra installs required)

---

## Quick start

1. Add the installer to your repo (recommended as a submodule):

   ```bash
   git submodule add https://github.com/deanthecoder/DTC.Installer.git Installer
   ```

   *(Or copy it directly into an `Installer/` folder.)*

2. Create the standard configuration and GitHub workflow together:

   ```bash
   python Installer/pack.py --init --project MyApp/MyApp.csproj --platform windows --version 1.1
   ```

   Choose `windows` (the default), `macos`, `linux`, `both` (Windows and macOS), or `all`. The explicit
   project avoids selecting a test project or submodule. SDK-style projects are
   required; legacy projects need migration or a custom build integration.

3. Review `packaging.json` (company, product, icon and startup options), then
   commit it, `.github/workflows/installers.yml`, `.gitmodules`, and the Installer
   submodule. Add `dist/` to your repository's `.gitignore`.

4. Run **Installers** from GitHub Actions with a version such as `1.1`.
   The shared workflow builds the selected platforms and optionally creates
   release `v1.1` with installers attached. Do not pre-create the tag.

For a local build:

```bash
python Installer/pack.py --version 1.1
```

`--init` never builds, changes project metadata, or overwrites existing setup
files. It references the shared Inno/Info.plist templates directly. Do not copy
these into consumer repos unless custom installer behavior is required.
Windows defaults to Program Files with administrator privileges; publishing is
Release and self-contained. The normal build stamps the application version.
Keep the generated Windows App ID stable across releases.

Existing repositories can set `Win.InnoScript` to
`Installer/templates/inno.iss` to adopt the shared defaults. Custom scripts
remain supported. Running without `--init` retains the original first-run
configuration generation behavior.

---

## Configuration: `packaging.json`

All behaviour is driven by a single config file.

### Common fields

- `Product` – Display name of the application
- `Company` – Company / publisher name
- `Project` – Relative path to the `.csproj` (optional if auto‑detected)
- `Executable` – Base executable name (without `.exe`)
- `Version` – Default package version; can be overridden for a single run with `--version`

### Command-line applications

Add a `CommandLine` section to install the application as a terminal command:

```json
"CommandLine": {
  "Name": "myapp"
}
```

On Windows, the installer adds its application directory to the current user's `PATH` and removes that entry on uninstall. On macOS, the DMG contains a `.pkg` that installs the application under `/usr/local/lib/myapp` and creates `/usr/local/bin/myapp`.

GUI shortcuts and post-install launching are omitted when `CommandLine` is configured. Existing configurations without this section retain their current behavior.

### Windows section

```json
"Win": {
  "Icon": "Assets/app.ico",
  "Publisher": "My Company Ltd"
}
```

- `.exe` is added automatically if omitted
- Missing icons generate warnings, not hard failures
- `InstallOpenAL` (default `false`) includes `external/oalinst.exe` as `3rdParty/oalinst.exe` and runs it silently during install when enabled
- `ShowRunOnStartupTask` (default `false`) shows an unchecked installer task that can add the app to the current user's Windows startup registry key

### macOS section

```json
"Mac": {
  "Icon": "Assets/app.icns",
  "BundleIdentifier": "com.mycompany.myapp"
}
```

Defaults applied automatically if fields are missing:

- `BundleIdentifier` → derived from Company + Product
- Runtime targets → `osx-arm64` and `osx-x64`
- `Info.plist` → generated from template

---

## Output layout

Generated files are written to:

```
dist/
 ├─ win/
 │   └─ MyApp‑Setup‑1.2.0.exe
 └─ mac/
     ├─ MyApp‑1.2.0‑arm64.dmg
     └─ MyApp‑1.2.0‑x64.dmg
```
---

## Design notes

- **Idempotent:** Re‑running the script reuses existing configuration
- **Submodule‑friendly:** No global installs, no repo pollution
- **Fail‑soft:** Missing optional assets emit warnings, not crashes
- **Explicit over magic:** Defaults are written into `packaging.json`, not hidden

---

## Typical workflow

```bash
# once
python Installer/pack.py
# edit packaging.json

# every release
python Installer/pack.py

# one-off release version
python Installer/pack.py --version 1.2
```

That’s it.

---

## GitHub Actions

The installer repo also provides a reusable workflow at:

```yaml
deanthecoder/DTC.Installer/.github/workflows/installers.yml@main
```

GitHub only discovers workflows from the parent repository's own
`.github/workflows` folder, so a submodule workflow will not run automatically
just because the submodule is checked out. Add a small wrapper workflow to each
product repo instead:

```yaml
name: Installers

on:
  workflow_dispatch:
    inputs:
      version:
        description: "Installer version, e.g. 0.1"
        required: true
        default: "0.1"
        type: string
      build_windows:
        description: "Build the Windows installer."
        required: true
        default: true
        type: boolean
      build_macos:
        description: "Build the macOS DMGs."
        required: true
        default: true
        type: boolean
      create_release:
        description: "Create a GitHub release after successful builds."
        required: true
        default: true
        type: boolean

jobs:
  installers:
    permissions:
      contents: write
    uses: deanthecoder/DTC.Installer/.github/workflows/installers.yml@main
    with:
      version: ${{ inputs.version }}
      build_windows: ${{ inputs.build_windows }}
      build_macos: ${{ inputs.build_macos }}
      create_release: ${{ inputs.create_release }}
```

Set `dotnet_version: 10.0.x` in the caller's `with` block to select the .NET 10 SDK.
The optional input also accepts newline-separated versions. When omitted, it
preserves the existing SDK defaults: `8.0.x` and `9.0.x`.

The reusable workflow checks out the caller repository with submodules enabled,
runs `Installer/pack.py --version ...`, and uploads:

- `dist/win/*.exe` from a Windows runner.
- `dist/mac/*.dmg` from a macOS runner.
- `dist/linux/*.tar.gz` from an Ubuntu runner when Linux packaging is enabled.

When `create_release` is enabled, the workflow downloads the build artifacts,
creates the `v<version>` tag and a `<Repository> v<version>` GitHub Release with
generated release notes, and attaches the selected installers and archives. Existing
tags are not overwritten. When disabled, the installers remain available only as
workflow artifacts.

---

## License
See [LICENSE](LICENSE) for details.
