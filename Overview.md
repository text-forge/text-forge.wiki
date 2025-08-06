# 🧭 Overview & Features

This page documents the purpose of Text Forge, its core features, and the technologies behind it.

---

## 🎯 Purpose

**Text Forge is a lightweight, standalone code editor** designed for customization and extensibility. While it works out of the box as a general-purpose text/code editor, it can also be used as a **framework** for building specialized editors.

It’s ideal for:

- Editing source code with syntax awareness
- Working with structured or domain-specific text formats
- Creating custom editing environments with minimal overhead

---

## ✍️ Editor Type

Text Forge is primarily a **code editor**, but its modular and flexible design allows it to serve in many roles:

| Type                   | Description                                                                 |
|------------------------|-----------------------------------------------------------------------------|
| Code Editor            | Syntax-aware editing for programming languages                              |
| Text Editor            | Lightweight editing for plain or structured text                            |
| Editor Framework       | A base for building custom editors with specific behaviors and UI           |
| Data-Focused Editor    | Ideal for editing structured data files (e.g. JSON, YAML, CSV)               |
| Log Viewer             | Can be configured to view and filter log files with custom formatting        |
| Task Manager / To-Do   | Supports simple list-based formats for managing tasks or notes               |

These use cases are enabled through **Modes**, which define syntax rules, formatting behavior, and editor interactions for each file type or workflow.

Whether you're writing code, inspecting logs, or managing a to-do list, Text Forge can be tailored to fit your needs.


---

## ⚙️ Core Features

Text Forge offers a rich set of features designed for both everyday editing and advanced customization:

### 🖍️ Editing & Syntax

- 🎨 **Syntax Highlighter** — customizable and mode-driven for multiple languages
- ✍️ **Multi-Caret Support** — edit multiple places in the document simultaneously
- 🧠 **Smart Text Operations** — supports both simple edits and complex transformations
- 🧭 **Easy Navigation** — jump between sections, symbols, or files with minimal effort
- 🧹 **Auto Formatting** — format code or structured text automatically based on rules

### 🎛️ Customization & UI

- 🎨 **Appearance Customization** — themes, fonts, layout, and visual tweaks
- 🎮 **Command Palette** — quick access to commands and actions via keyboard
- ⚙️ **GUI-Based Settings Management** — configure editor behavior without editing config files
- 🧩 **GUI for Mode Management** — install, remove, and configure Modes visually
- 🔔 **Internal Notification System** — non-intrusive alerts and status messages

### 📦 Extensibility & File Handling

- 📂 **Support for Multiple File Types** — plain text, code, structured data (JSON, YAML, etc.)
- 🧩 **Extensions System** — add new features or integrations via plugins
- 🔍 **Module Profiler** — inspect performance and behavior of active modules

These features make Text Forge suitable for a wide range of workflows — from coding and scripting to data editing, log viewing, and task management.

> [!Note]
> This section contains core features, for more see [here](https://github.com/text-forge/text-forge/wiki/features)

---

## 🧪 Technologies Used

Text Forge is built entirely on top of the [Godot Engine](https://godotengine.org/) — a free and open-source game engine known for its flexibility and performance.

| Technology     | Role in Project                                      |
|----------------|------------------------------------------------------|
| **Godot 4.4.1** (stable) | Core engine powering the editor's UI, logic, and rendering |
| GDScript       | Main scripting language used for editor behavior     |
| Godot UI System| Used to build the customizable interface and dialogs |
| Resource System| Manages Modes, extensions, and configuration files   |

No external frameworks or web technologies are used — everything runs natively inside Godot.

---

## 📦 Extensibility

Through Modes and plugins, users can:

- Add support for new languages or file types
- Define custom formatting and syntax rules
- Modify UI components and editor behavior
- Build specialized editors for specific workflows

See the [Modes Guide](https://text-forge.github.io/docs/modes/) for more details.

---

This page will evolve as new features are added. Contributions welcome!
