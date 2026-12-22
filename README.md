# Vincent Del Vecchio

**Backend Software Engineer | PHP • SQL • Legacy Modernization**

I'm a Florida-based software engineer with over two years of professional experience modernizing legacy web applications, building database-driven reporting systems, and maintaining production applications at the Florida Department of Environmental Protection.

**Seeking backend, application modernization, and SaaS engineering roles.**

Open to on-site and hybrid roles in Florida, remote roles across the U.S., and relocation with employer-paid moving expenses.**

[Portfolio](https://dvecc.github.io/) · [Interactive demo](https://dvecc-memory-timeline.onrender.com/) · [LinkedIn](https://linkedin.com/in/dvecc)

## Professional Experience

### Florida Department of Environmental Protection

**Application Systems Programmer | September 2023 – April 2026**

PHP • SQL • PL/SQL • CodeIgniter MVC • Java • Spring • JavaScript

- Migrated WACS reporting workflows from Classic ASP to PHP using CodeIgniter MVC.
- Built configurable reports with dynamic SQL filters, parameterized queries, server-side validation, and user-selectable columns.
- Verified migrated reports against the original ASP output by comparing the pages and checking Excel exports for data differences.
- Fixed exception handling in a 2,000+ line PL/SQL package so a single email-field error would no longer stop the remaining notifications.
- Added database error logging and automated daily email reports for supervisors.
- Maintained the Java/Spring Cleanup Sites application and integrated an ArcGIS map-layer toggle in collaboration with the GIS team.
- Tested changes and verified deployments in alpha, beta, and production.

[Read the technical case study](docs/dep-modernization.md)

## Selected Projects

### Memory Timeline — Node.js / Express / SQLite / Sharp

A local-first photo journal with a searchable REST API and server-side image processing.

- Built paginated search and saved photo and journal edits in a single SQLite transaction.
- Rejected stale updates with HTTP 409 and preserved existing entries during a schema migration.
- Validated uploads, generated WebP thumbnails and stripped GPS metadata.
- Added API regression tests and an interactive demo with isolated, temporary SQLite sessions.

[Live demo](https://dvecc-memory-timeline.onrender.com) · [Source and local demo](https://github.com/DVecc/memory-timeline#run-the-sample-demo) · [Architecture](https://github.com/DVecc/memory-timeline/blob/HEAD/docs/architecture.md) · [API reference](https://github.com/DVecc/memory-timeline/blob/HEAD/docs/api.md) · [Tests](https://github.com/DVecc/memory-timeline/blob/HEAD/docs/verification.md)

### CHIP-8 Emulator — C++17 / Vulkan

A Windows emulator with opcode execution, graphics, audio, keyboard input, and automated regression tests through GitHub Actions.

[Source and build instructions](https://github.com/DVecc/Chip8Emulator) ·
[Windows x64 preview](https://github.com/DVecc/Chip8Emulator/releases/tag/v0.1.0) ·
[Gameplay recording](https://github.com/DVecc/Chip8Emulator/blob/main/docs/media/pong-gameplay.gif)

### Witch's Workbench — C++ / OpenGL

An interactive 3D scene with a movable camera and switchable projections.

[Source and preview](https://github.com/DVecc/3D-Rendering-of-a-Witches-Workbench-Using-OpenGL).

## Skills

- **Professional web development:** PHP, SQL, PL/SQL, CodeIgniter MVC, Java, Spring, JavaScript and HTML/CSS.
- **Additional languages and projects:** Python, C++, graphics programming, Vulkan and OpenGL.
- **Education:** B.S. Computer Science, Southern New Hampshire University.

## Contact

[LinkedIn](https://linkedin.com/in/dvecc) · [Email](mailto:vincent.delvecchio@dvecc.simplelogin.com)
