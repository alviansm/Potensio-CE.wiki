# Getting Started

## Requirements
- CMake 3.20+
- A C++17-compatible compiler (MSVC, g++, clang++)
- Git

## Build From Source
Example of worflow that I usually use since I'm using MSVC:

```bash
git clone https://github.com/alviansm/Potensio-CE.git
cd Potensio-CE
cmake .. -G "Visual Studio 17 2022" -A x64
cmake --build . --config Debug
```

Dont forget to also clone the dependency in the `external/` directory, and as for the ImGui, I've used branch `v1.89.9`.

*Note:*, or we could run dircetly by pressing F5 in visual studio.

## Install From Release
t.b.d.

## Running
After building or installation, open the binary and we're ready to use Potensio. Here's the app interface:

![Potensio CE UI](assets/Screenshot_1.png)

### Potensio CE's UI
- **Menu bar**: Typical in desktop based app, to assist user to access features quickly.
- **Sidebar**: On the left side, we can navigate trough modules by clicking them.
- **Content Area**: Active based on the selected module on the sidebar.