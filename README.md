# P2FX

<div align="center">

![](./doc/showcase.png)

[![CI](https://github.com/icyytears/p2fx/workflows/CI/badge.svg)](https://github.com/icyytears/p2fx/actions?query=workflow%3ACI+branch%3Amaster)
[![CD](https://github.com/icyytears/p2fx/workflows/CD/badge.svg)](https://github.com/icyytears/p2fx/actions?query=workflow%3ACD+branch%3Amaster)

</div>

## About
**P2FX** is a plugin based on [SourceAutoRecord](https://github.com/p2sr/SourceAutoRecord) for creating Portal 2 videos.

## Features
- Improved **DemoUI**
- Advanced **Cinematic mode**
- **Fog** and **Depth of Field** editor
- **Post processing** effects
- Easy to use in-game **Renderer**
- Export complete **Demo data** to **Blender** using [HLAE](https://github.com/advancedfx/advancedfx)'s AGR system, including:
    - Player **Cameras** and **Viewmodels**
    - Player **Animations**
    - **Animations** of all other models
- **Config system** for saving your settings and cinematics
- **Custom menu** for browsing Demos

## Installation
- Download the newest release from [here](https://github.com/icyytears/p2fx/releases).
- Place `p2fx.dll` next to Portal 2's executable (typically in `SteamLibrary/steamapps/common/Portal 2`).
- Place `p2fx.vdf` in `Portal 2/portal2/addons`. Create the `addons` folder if it doesn't exist.
- Add `+mat_hdr_level 3` to the game's launch options (or else some effects will not work).
- Open the game. P2FX loads automatically.

Portal 2 no longer has the `plugin_load` command, so the `.vdf` file is required. To stop P2FX from loading, remove `p2fx.vdf` from the `addons` folder.

## Support
**P2FX** currently does not support any operating system other than **Windows**. The plugin only works on Portal 2, no other modifications. **P2FX** is not intended to be used with any other plugins loaded.

## Contributing
If you want to contribute to the project, feel free to fork the repo and create a pull request.

Take a look at [SAR's Contributing Guide](https://github.com/p2sr/SourceAutoRecord/blob/master/docs/contributing.md) for more information on how to build the project etc. (it's the same)
