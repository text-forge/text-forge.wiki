# 🧠 Mode Tips & Tricks

A curated guide to help users and developers get the most out of **Text Forge modes**.  
Whether you're working with files, customizing your editor, or building your own modes, this page offers practical insights, real-world patterns, and advanced techniques tailored to how modes actually work.

---

## 🧭 Introduction

Welcome to the Mode Tips & Tricks page!  
Here you'll find:

- Smart ways to use modes in daily workflows  
- Design tips for building efficient, safe, and flexible modes  
- Advanced tricks for mode-driven features like linting, preview, and outline  
- Resources and examples from the community

---

## 🎮 Using Modes Effectively

### ⬇️ Download modes
- Use [Mode Library](https://github.com/text-forge/mode-library) to find safe modes.
- Use **Settings > Mode Manager** import mode option to install `.tfmode` or `.zip` mode installation files.

### 🔄 How modes activate
- Modes are auto-loaded based on file type—no manual toggling needed.
- You can check the active mode via **Mode Viewer** in bottom-right of editor, there is a button with current mode name and you can click on this button to see available modes and file extensions.

### 🧩 Combining modes with Mode Kits
- Use Mode Kits to group related modes (e.g. HTML + CSS + JS for web dev).
- You can customize Mode Kits after import—remove or tweak individual modes.
- To create a mode kit in editor, use **Mode Manager > Create Mode Kit** option, for more information hover your mouse on this button.

### ⚙️ Configuring mode features
- Some modes offer visual panels for configuration (Mode Panels).
- Features like Auto Format, Preview, and Outline are mode-driven—available only if the mode supports them.

### 🧼 Troubleshooting
- If a mode fails to load, Text Forge cancels the task safely. If you have installed a mode but it is not showing up in the editor and cannot be used, you can check the logs. The EditorAPI lists incompatible modes as damaged modes and removes them from the list of available modes. In this case, an error with this content, including the names of the incompatible modes and the reason for each, will be displayed in the program log.
- Use the Problems Panel to view linting errors.

---

## 🛠 Designing Modes

### 📁 File structure & naming
- Use `.tfmode` or `.zip` format with clear naming, `.tfmode` is recommended (`markdown.tfmode`, etc.)
- Include a `mode.cfg` file to describe features and compatibility.
- Use **Mode Manager** export option to create your mode installation file.

### ⚡ Performance tips
- Use lazy initialization to avoid blocking file load.
- Avoid direct file path access, use buffer-based APIs (TFM API v2.0).

### 🔌 Using internal APIs
- Define comment delimiters for smart folding.
- Implement syntax highlighting with mode-specific themes.
- Add preview rendering logic for live output in BBCode.

### 🧱 Modular architecture
- Keep logic separated: parsing, formatting, linting, etc.
- Make optional features truly optional—fallback gracefully if unsupported. Make sure you haven't any unsupported features that is enabled.

---

## 🚀 Advanced Techniques

### 🔗 Compatibility
- Avoid hardcoded assumptions—design modes to coexist with others.
- Respect editor-wide settings (indentation, theme) when possible.

### 🧪 Debugging & testing
- Use editor notifications for mode lifecycle events. This will add event logs to console automatically.
- Test with edge-case files and large buffers. Your mode should work well with files with less than 2000 lines.

### 📦 Packaging & publishing
- Share modes via the [Mode Library](https://github.com/text-forge/mode-library). Feel free to submit PRs on Mode Library to adding your mode.
- Include README with supported features, known limitations, and usage tips. Use same template as official modes for README to provide a complete overview for your mode.

### 📝 Writing good documentation
- Document optional features clearly.
- Include example files and screenshots if relevant.

---

## 📚 Resources

- [Mode Library](https://github.com/text-forge/mode-library) – official and community modes  
- [TFM API v2.0 Docs](https://text-forge.github.io/docs/mode_development) – for developers  
- [Issue Tracker](https://github.com/text-forge/text-forge/issues) – feature requests and bugs  
- Find sample modes in Mode Library.

---

## 💡 Contribute

Have a tip or trick to share?  
Feel free to edit this page or open a pull request with your suggestions!  
Whether you're a power user or a mode developer, your insights help the whole community.
