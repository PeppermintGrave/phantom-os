# PhantomOS — Virtual Desktop

A Windows 11-inspired browser-based computer simulation designed for experimenting with simulated files, system operations, archive inspection, and security scenarios.

## Features

### Desktop Environment
- Windows 11-inspired interface
- Desktop icons and taskbar
- Start menu and application launcher
- Resizable application windows
- Dark glassmorphism theme
- Responsive mobile layout

### Included Applications

| Application | Description |
|---|---|
| File Explorer | Import and inspect local files |
| Security Center | Static file metadata inspection |
| ZIP Lab | Inspect ZIP archives and expansion ratios |
| Terminal | Simulated command-line interface |
| Task Manager | Simulated CPU and RAM monitoring |
| Notepad | Write and save temporary notes |
| Settings | Customize the interface |
| Browser | Open external websites |
| Recycle Bin | Simulated recycle bin |

## ZIP Lab

The ZIP Lab provides:
- ZIP central-directory inspection
- Compressed and expanded size reporting
- Expansion ratio calculations
- Archive entry listings
- Basic high-expansion-risk warnings

Archives are inspected without extracting their contents.

## File Handling

- Import files directly from your device.
- Drag and drop files into File Explorer.
- Inspect file names, extensions, and sizes.
- Files remain local to the browser session.
- No automatic file uploads to a server.

## Installation

No installation or build tools are required.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Start using PhantomOS.

## GitHub Pages Deployment

1. Create a GitHub repository named `PhantomOS`.
2. Upload `index.html` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under Build and deployment, select **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` directory.
6. Click **Save**.

Your website will become available at:

`https://YOUR-USERNAME.github.io/PhantomOS/`

## Technology Stack

- HTML5
- CSS3
- Vanilla JavaScript
- Browser File API
- Responsive design

No frameworks, external dependencies, backend, or database required.

## Safety and Limitations

PhantomOS is a browser-based simulation, not a real operating system, virtual machine, or malware sandbox.

For safety:

- Uploaded executables are never launched.
- Scripts and macros are never executed.
- ZIP archives are not extracted.
- ZIP Lab reads limited archive metadata only.
- Terminal commands are simulated.
- CPU and memory readings are fictional.
- External websites open outside the simulated environment.

A webpage cannot guarantee isolation from its host device.

For actual malware execution and analysis, use a properly isolated virtual machine with snapshots, restricted networking, and no shared folders.

## Project Structure

```text
PhantomOS/
├── index.html
└── README.md
```

## License

You may modify and customize this project for personal testing and educational purposes.
