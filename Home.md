# PotensioApp Wiki

Welcome to the PotensioApp wiki!  
PotensioApp is a C++ productivity app built with ImGui and CMake.  
It currently includes:

- **File Staging** – organize and stage files before committing.  
- **Pomodoro Timer** – stay focused using the Pomodoro technique.  
- **Kanban Board** – manage tasks visually.  

👉 [Getting Started](Getting-Started) | [Features](Features) | [Contributing](Contributing)

## Potensio CE In-Action

<div style="display:flex; gap:10px;">
  <div>
    <img src="assets/snapshot-fileStaging.png" width="300"/>
    <p align="center"><em>File Staging</em></p>
  </div>
  <div>
    <img src="assets/snapshot-pomodoro.png" width="300"/>
    <p align="center"><em>Pomodoro Timer</em></p>
  </div>
</div>

<div style="display:flex; gap:10px;">
  <div>
    <img src="assets/snapshot-kanban.png" width="300"/>
    <p align="center"><em>Kanban</em></p>
  </div>
  <div>
    <img src="assets/snapshot-settings.png" width="300"/>
    <p align="center"><em>Settings</em></p>
  </div>
</div>


## Supported Device
- Minimum Windows 10
- Free memory (The binary for Potensio is around 3 mb, but the data could increase in size)
- RAM Usage (~20 mb)

✅ Minimum requirement sanity-tested on 2015 device using i5 gen 5.

*Note:* As for now, it's build on top of windows API only as we're developing Potensio on Windows platform. However, ImGui does support cross-platform GUI rendering. 

## Roadmap

Potensio is designed to streamline productivity on desktop devices.  
In the long run, the goal is to make it **modular and extensible**: users should be able to plug and play only the modules they need.  

Currently, Potensio is still in a very early stage with core features (File Staging, Pomodoro, Kanban). The following roadmap outlines the planned features and directions:

---

### ✅ Current
- File Staging
- Pomodoro Timer
- Kanban Board

---

### 🛠️ In Development / Planned

#### Feature: Todo
A lightweight to-do list manager for quick notes and task tracking, complementing the Kanban workflow.  
- Quick add with shortcuts  
- Checkboxes for completion  
- Integration with Kanban in the future  

#### Feature: Clipboard Manager
History of copied items with the ability to quickly paste or organize.  
- Store text and images copied to clipboard  
- Search recent clipboard items  
- Optional favorites for repeated use  

#### Feature: Image/PDF Compressor/Converter
Utility module for handling common productivity file tasks.  
- Compress image/PDF to smaller size  
- Convert between formats (e.g. PNG ↔ JPG, DOC ↔ PDF)  
- Batch support planned  

#### Feature: Auth Support to Save Data
Allow users to securely log in and save personal workspace data.  
- Local account support at first  
- Future integration with OAuth/SSO  
- Sync between devices (when Cloud Sync is ready)  

#### Feature: Appearances
Customizable themes and layouts.  
- Light/Dark mode toggle  
- Font scaling (helpful for HiDPI screens)  
- Color schemes per user preference  

#### Feature: Extensionable
Core design to allow **modular plugins**:  
- Users can enable/disable modules  
- Developers can create new modules without touching the core  
- Open door for community contributions  

#### Feature: Cloud Sync
Keep productivity data available across devices.  
- Secure syncing to cloud (user’s provider or built-in)  
- Offline-first approach (local first, sync when online)  
- Encryption for sensitive data  

---

### 🌱 Long-Term Vision
Potensio should evolve into a **modular productivity hub** where:  
- Users can pick only what they need (Pomodoro, Kanban, Clipboard, etc).  
- Developers can build and share custom modules.  
- Everything remains lightweight (small binary, low RAM usage).  


