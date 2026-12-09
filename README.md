# BeaconPinesStory‑Tracker

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-9333ea?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-0369a1?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-0891b2?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-4f46e5?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-db2777?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a>
</div>

Welcome to **BeaconPinesStory‑Tracker**, an open‑source, cross‑platform application designed to help writers, game masters, and collaborative storytellers keep a precise, searchable record of narrative events, character arcs, and world‑building details. Whether you are crafting a novel series, managing a tabletop role‑playing campaign, or maintaining a shared lore database for a community project, BeaconPinesStory‑Tracker provides a clean, extensible interface that lets you capture, organize, and retrieve story information with minimal friction.

---

## Overview

Storytelling is an iterative process. Over weeks, months, or even years, plot threads intertwine, characters evolve, and world details accumulate. Keeping track of every revelation, decision, and consequence quickly becomes a daunting task, especially when multiple contributors are involved. BeaconPinesStory‑Tracker solves this problem by offering:

* A **centralized repository** for all narrative elements, stored in a human‑readable JSON format.
* **Tag‑based categorisation** that enables rapid filtering across scenes, characters, locations, and themes.
* **Versioned snapshots** so you can roll back to previous states or compare changes over time.
* A **search‑centric UI** built with modern web technologies, accessible through any modern browser.
* **Extensible plug‑in architecture** that lets you add custom exporters, importers, or visualisations without touching the core codebase.

All of this is delivered under the permissive MIT License, encouraging both personal use and commercial integration.

---

## Key Features

- **Unified Narrative Database**
 - Store scenes, chapters, quests, and side‑stories in a single, structured JSON file.
 - Automatic ID generation ensures each entity is uniquely addressable.
- **Rich Metadata & Tagging System**
 - Attach multiple tags (e.g., `#mystery`, `#politics`, `#npc`) to any entry.
 - Use hierarchical tags (`location/forest`, `character/hero`) for deeper categorisation.
- **Bidirectional Linking**
 - Create forward and backward links between entries (e.g., a character reference in a scene, and the scene listed under the character’s timeline).
 - Visualise relationships through an interactive graph view.
- **Search & Filter Engine**
 - Full‑text search with fuzzy matching.
 - Combine filters (e.g., `tag:quest status:active`) for precise results.
- **Version Control Integration**
 - Built‑in commands to commit snapshots to a Git repository.
 - Diff view highlights added, removed, or altered fields between versions.
- **Export Options**
 - Export to Markdown, HTML, PDF, or plain‑text outlines.
 - Custom export plug‑ins can be added via a simple JavaScript API.
- **Multi‑User Collaboration**
 - Optional WebSocket server for real‑time editing.
 - Conflict resolution based on operational transformation (OT) principles.
- **Theming & Accessibility**
 - Light and dark themes, plus high‑contrast mode for visually impaired users.
 - Keyboard‑first navigation and ARIA labels throughout the UI.
- **Cross‑Platform Compatibility**
 - Runs as an Electron desktop app on Windows, macOS, and Linux.
 - Also available as a pure‑browser progressive web app (PWA).

---

## Configuration

BeaconPinesStory‑Tracker is highly configurable through a single `config.json` file located at the root of the repository (or in the user’s home directory for global settings). Below is an annotated example that demonstrates the most commonly used options.

```json
{
 "databasePath": "./story-data.json",
 "autoSaveInterval": 300, // seconds; 0 disables autosave
 "defaultTheme": "dark", // "light", "dark", or "system"
 "enableWebSocket": true,
 "webSocketPort": 4242,
 "gitIntegration": {
    "enabled": true,
    "remoteUrl": "git@github.com:YourUser/YourStory.git",
    "branch": "main",
    "commitMessageTemplate": "[Tracker] {action} – {entity}"
 },
 "export": {
    "defaultFormat": "markdown",
    "outputDirectory": "./exports"
 },
 "plugins": [
    "plugins/markdown-exporter.js",
    "plugins/custom-graph.js"
 ]
}
```

### Important Configuration Sections

| Section | Description |
|---------|-------------|
| `databasePath` | Relative or absolute path to the JSON file that stores all story data. |
| `autoSaveInterval` | Frequency (in seconds) of automatic saves. Set to `0` to require manual saves only. |
| `defaultTheme` | Controls the UI theme on start‑up. `"system"` follows the OS preference. |
| `enableWebSocket` / `webSocketPort` | Turn on the collaborative server and specify the listening port. |
| `gitIntegration` | If enabled, the application will automatically commit changes after each save, using the provided template for commit messages. |
| `export` | Determines the default export format and where generated files are placed. |
| `plugins` | List of JavaScript files that extend core functionality. Plugins are loaded in the order listed. |

After editing `config.json`, restart the application for changes to take effect. The UI also provides a **Settings** panel for on‑the‑fly adjustments to most of these values.

---

## Usage Steps

Below is a step‑by‑step guide for getting started with BeaconPinesStory‑Tracker, from installation to publishing your first export.

### 1. Installation

#### a. Desktop (Electron)

1. Download the latest release archive for your operating system from the **Releases** page.
2. Extract the archive to a location of your choice.
3. Run the executable (`BeaconPinesStory-Tracker.exe`, `BeaconPinesStory-Tracker.app`, or the Linux binary).

#### b. Browser (PWA)

1. Open the hosted version at `https://beaconpines.github.io/tracker`.
2. Click the **Install** button in the browser’s address bar to add it as a PWA.
3. The app will now appear in your system’s application menu.

### 2. Initialising a Project

1. Upon first launch, you will be prompted to **Create a New Story Database** or **Open Existing**.
2. Choose *Create* and provide a name (e.g., “The Crimson Kingdom”). The application will generate `story-data.json` in the chosen folder.
3. Optionally, link a remote Git repository (via the Settings → Git tab) to enable versioned backups.

### 3. Adding Entities

The core entity types are **Scene**, **Character**, **Location**, and **Item**. To add a new entity:

1. Click the **+** button in the left navigation pane.
2. Select the desired type from the dropdown.
3. Fill out the form fields:
 - **Title** – Human‑readable name.
 - **Description** – Free‑form narrative text (supports Markdown).
 - **Tags** – Add as many tags as needed; press *Enter* after each.
 - **Links** – Search existing entities to create relationships.
4. Press **Save**. The entity appears in the hierarchical view and is instantly searchable.

### 4. Organising with Tags and Filters

1. Open the **Filter** panel (top‑right corner).
2. Type a tag name (e.g., `#quest`) and press *Enter* to add it as a filter.
3. Combine multiple filters using logical operators (`AND`, `OR`) that appear automatically.
4. The main list updates in real time, showing only matching entries.

### 5. Version Control Workflow

If Git integration is enabled:

1. After each save, the application stages the modified `story-data.json`.
2. A commit is created using the `commitMessageTemplate`. For example:
 `[Tracker] added – scene: “The Siege of Dawn”`.
3. Use the **Git** tab to push, pull, or view the commit history.
4. To revert, select a previous commit and click **Restore Snapshot**.

### 6. Exporting Your Narrative

1. Navigate to **Export** → **Generate Document**.
2. Choose the desired format (Markdown, HTML, PDF) or accept the default.
3. Select a target folder or use the default `./exports`.
4. Click **Export**. The generated file will include a table of contents, automatically resolved links, and optional front‑matter metadata.

### 7. Collaboration (Optional)

If `enableWebSocket` is true:

1. Share the server address (`ws://your‑host:4242`) with collaborators.
2. Each participant opens the **Collaboration** panel and enters the address.
3. Edits are synchronised in near‑real time. Conflicts are resolved automatically, but a **Change Log** is maintained for manual review.

---
