# RPLfM-Installations

**Minecraft Version Installation Repository for Roby's Portable Launcher**

RPLfM-Installations is a dedicated repository containing Minecraft Java Edition version files for **Roby's Portable Launcher for Minecraft**.

The repository serves as a centralized download source, allowing the launcher to retrieve Minecraft versions directly from GitHub instead of requiring users to manually prepare installation folders.

## About

This repository is designed to work alongside Roby's Portable Launcher.

It stores the necessary files for supported Minecraft versions, including client JAR files, version JSON metadata, and other required installation components.

The launcher can use these files to download and prepare Minecraft installations automatically.

## Repository Structure

Each Minecraft version has its own installation folder.

Example:

```text
RPLfM-Installations/
│
├── 1.8.9/
│   ├── minecraft-1.8.9-client.jar
│   └── 1.8.9.json
│
├── 1.12.2/
│   ├── minecraft-1.12.2-client.jar
│   └── 1.12.2.json
│
├── 1.14.4/
│   ├── minecraft-1.14.4-client.jar
│   └── 1.14.4.json
│
└── 1.21.11/
    ├── minecraft-1.21.11-client.jar
    └── 1.21.11.json
```

*The structure above is an example and may change as more versions are added.*

## Launcher Integration

Roby's Portable Launcher is intended to use this repository as one of its installation sources.

Planned functionality includes:

- Automatic version discovery.
- Downloading selected Minecraft versions.
- Download progress reporting.
- Installation into the launcher's Minecraft Versions directory.
- Detection of existing installations.
- Verification of downloaded files.
- Automatic preparation of required dependencies.

Additional libraries, assets, and native files may be retrieved separately when required.

## Supported Versions

The current launcher development target is:

| Minecraft Version | Java Runtime |
|---|---|
| 1.8.9–1.16.5 | Java 8 |
| 1.18.2–1.21.11 | Java 21 |

Minecraft 1.17.1 and Java 25 are not currently included in the launcher development target.

The available downloads may change as installations are added or updated.

## Important Notes

- This repository is intended as a download resource for Roby's Portable Launcher.
- Minecraft installation files are not developed or owned by this project.
- Minecraft is a trademark of Mojang Studios.
- This project is independent and is not affiliated with, endorsed by, or sponsored by Mojang Studios or Microsoft.
- Download availability depends on the repository remaining accessible.

## Related Project

**Roby's Portable Launcher for Minecraft**

Main repository:  
https://github.com/robytheperp/Roby-s-Portable-Launcher-for-Minecraft

Installation repository:  
https://github.com/robytheperp/RPLfM-Installations

## Copyright

Copyright © 2026 Roby. All Rights Reserved.

This repository is provided for use with Roby's Portable Launcher. Repository contents may be viewed and inspected. Reproduction, redistribution, modification, or reuse of project-created materials requires prior written authorization.

Minecraft assets and other third-party materials remain the property of their respective owners.

---

**RPLfM-Installations**  
*A download resource for Roby's Portable Launcher for Minecraft.*
