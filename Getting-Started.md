# Getting started

This guide takes a new user from the release download to a safely opened Eagle
project.

## Install Eagle Editor

Download the Windows or Linux package and `SHA256SUMS.txt` from the
[latest release](https://github.com/BlueEagle12/MTA-Eagle-Editor/releases/latest).
Extract the complete archive; Eagle expects its bundled assets and, on Windows,
runtime DLLs to remain beside the executable.

### Windows

1. Extract `EagleEditor-v0.1.6-windows-x86_64.zip`.
2. Run `EagleEditor.exe` from the extracted directory.
3. If SmartScreen appears, verify the release checksum before choosing to run
   the application. The release is not currently code-signed.

### Linux

Eagle requires an x86-64 X11 desktop, working OpenGL drivers, and the common
system OpenGL/X11 libraries.

```bash
tar -xzf EagleEditor-v0.1.6-linux-x86_64.tar.gz
cd EagleEditor-v0.1.6-linux-x86_64
chmod +x EagleEditor
./EagleEditor
```

## Select the GTA:SA installation

On first launch, Eagle asks for the GTA: San Andreas installation directory.
Choose the folder that contains `models/gta3.img`, not the `models` directory
itself. Eagle uses the stock archives for read-only previews, texture lookup,
vehicle data, collision references, and native-model comparisons.

The selected directory is saved in user-local preferences and can be changed
later from **Preferences**. Eagle does not modify the GTA installation.

## Open an existing project

Choose the root of the MTA resource. Do not select an individual `.map`,
`.definition`, DFF, or IMG file. A normal project may contain:

```text
resource/
├── meta.xml
├── eagleZones.txt
├── EagleScene.eaglescne
├── cull.map
├── eagle_cull.lua
├── imgs/*.img
└── zones/
    ├── **/*.map
    └── **/*.definition
```

Eagle scans definitions, placements, loose assets, IMG directories, water,
lights, and editor metadata in the background. Wait for loading to finish
before starting a save or bulk operation.

You can also open a project from a terminal:

```text
EagleEditor "/path/to/resource"
```

## Create a project

Choose **New Project**, select a parent directory, and enter a project name.
Eagle creates a minimal loadable resource layout. Add or import content, review
the generated definitions and placements, then use a normal **Save** to write
the resource.

## First safety checklist

- Put the resource under version control or make a backup.
- Confirm the project root and GTA directory are correct.
- Open **Preview** and check that expected placements and textures load.
- Open **Validation** before bulk repair or optimization.
- Use **Save WIP** while experimenting; use **Save** only when the result is
  ready to become the active resource.
- Wait for background work to finish before closing Eagle or editing the same
  resource with another program.

Next: [[Projects, Saving, and Recovery|Projects-Saving-and-Recovery]] and the
[[Workspace Guide|Workspace-Guide]].
