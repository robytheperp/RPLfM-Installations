# RPLfM-Installations

**Minecraft Version Installation Repository for Roby's Portable Launcher**

RPLfM-Installations is a dedicated repository containing downloadable Minecraft Java Edition installations for **Roby's Portable Launcher for Minecraft**.

Each supported Minecraft version is distributed as a ZIP archive containing its installation folder and required files.

The repository serves as a centralized download source, allowing the launcher to download and prepare Minecraft versions automatically.

## Repository Structure

Each Minecraft version is stored as an individual ZIP archive.

```text
RPLfM-Installations/
│
├── 1.8.9.zip
├── 1.12.2.zip
├── 1.14.4.zip
├── 1.16.5.zip
├── 1.18.2.zip
├── 1.19.4.zip
├── 1.20.1.zip
├── 1.21.1.zip
└── 1.21.11.zip
```

## ZIP Archive Structure

Each ZIP archive contains two nested folders named after the Minecraft version.

Example: 1.21.11.zip

```text
1.21.11.zip
└── 1.21.11/
    └── 1.21.11/
        ├── minecraft-1.21.11-client.jar
        ├── 1.21.11.json
        ├── libraries/
        ├── assets/
        └── other required files
```

The launcher will account for this folder structure when extracting and installing downloaded versions.

## Launcher Integration

Roby's Portable Launcher is intended to use this repository as a source for downloading Minecraft installations.

Planned functionality includes:

- Version availability detection.
- Downloading individual version ZIP archives.
- Download progress reporting.
- ZIP extraction and folder preparation.
- Automatic installation into the Minecraft Versions directory.
- Existing installation detection.
- Installation file verification.

## Supported Versions

The current launcher development target is:

| Minecraft Version | Java Runtime |
|---|---|
| 1.8.9–1.16.5 | Java 8 |
| 1.18.2–1.21.11 | Java 21 |

Minecraft 1.17.1 and Java 25 are not currently included in the launcher development target.

Available downloads may change as more versions are added.

## Important Notes

- Each version is distributed as a ZIP archive.
- ZIP archives contain the complete prepared version folder.
- The launcher will extract the archive before making the version available.
- Additional dependencies may need to be downloaded separately.
- Download availability depends on this repository remaining accessible.

## Related Project

**Roby's Portable Launcher for Minecraft**

Main repository:  
https://github.com/robytheperp/Roby-s-Portable-Launcher-for-Minecraft

Installation repository:  
https://github.com/robytheperp/RPLfM-Installations

## Disclaimer

This is an independent project and is not affiliated with, endorsed by, or sponsored by Mojang Studios or Microsoft.

Minecraft is a trademark of Mojang Studios.

## Copyright

Copyright © 2026 Roby. All Rights Reserved.

Repository contents may be viewed and inspected. Reproduction, redistribution, modification, or reuse of project-created materials requires prior written authorization.

Minecraft assets and other third-party materials remain the property of their respective owners.

---

**RPLfM-Installations**  
*A download resource for Roby's Portable Launcher for Minecraft.*
