# Human Machine Display with TESAIoT Dev Kit

Code examples for the `HMI Menu & Setting` section of the course. This repository is organized by lesson branch so learners can focus on one runnable project at a time without splitting the material into many repositories.

## Branch Policy

- `main` is an index branch only. It is used for navigation, branch mapping, and clone instructions.
- `ep01` to `ep07` are lesson branches. Each branch is a standalone snapshot for one episode.
- These episode branches are not intended to be merged back into `main`.
- GitHub may show `Compare & pull request` suggestions for recent branch pushes. In this repository, those suggestions can be ignored.

## Repository Layout

- `main`: index branch for course navigation, branch map, and clone instructions
- `ep01-basic-label`: first LVGL label screen with logo, title, and subtitle
- `ep02-button-event`: button event handling and counter logic
- `ep03-text-input-keyboard`: text input, keyboard, and mode switching
- `ep04-menu-navigation`: menu shell with header, tabs, and page routing
- `ep05-wifi-list`: dynamic WiFi scan list and AP selection flow
- `ep06-wifi-profile-nvm`: WiFi profile form with save/load/clear to NVM
- `ep07-final-wifi-manager`: final WiFi Manager runtime flow

## Quick Links

- [EP01: Basic Label](https://github.com/nitikorn20/human-machine-display-tesaiot-dev-kit-hmi-menu-setting-examples/tree/ep01-basic-label)
- [EP02: Button Event](https://github.com/nitikorn20/human-machine-display-tesaiot-dev-kit-hmi-menu-setting-examples/tree/ep02-button-event)
- [EP03: Text Input Keyboard](https://github.com/nitikorn20/human-machine-display-tesaiot-dev-kit-hmi-menu-setting-examples/tree/ep03-text-input-keyboard)
- [EP04: Menu Navigation](https://github.com/nitikorn20/human-machine-display-tesaiot-dev-kit-hmi-menu-setting-examples/tree/ep04-menu-navigation)
- [EP05: WiFi List](https://github.com/nitikorn20/human-machine-display-tesaiot-dev-kit-hmi-menu-setting-examples/tree/ep05-wifi-list)
- [EP06: WiFi Profile NVM](https://github.com/nitikorn20/human-machine-display-tesaiot-dev-kit-hmi-menu-setting-examples/tree/ep06-wifi-profile-nvm)
- [EP07: Final WiFi Manager](https://github.com/nitikorn20/human-machine-display-tesaiot-dev-kit-hmi-menu-setting-examples/tree/ep07-final-wifi-manager)

## Learning Path

| Episode | Branch | Open | Focus |
| --- | --- | --- | --- |
| EP01 | `ep01-basic-label` | [Open EP01](https://github.com/nitikorn20/human-machine-display-tesaiot-dev-kit-hmi-menu-setting-examples/tree/ep01-basic-label) | static label screen, title/subtitle layout, first LVGL UI |
| EP02 | `ep02-button-event` | [Open EP02](https://github.com/nitikorn20/human-machine-display-tesaiot-dev-kit-hmi-menu-setting-examples/tree/ep02-button-event) | button callbacks, state updates, counter flow |
| EP03 | `ep03-text-input-keyboard` | [Open EP03](https://github.com/nitikorn20/human-machine-display-tesaiot-dev-kit-hmi-menu-setting-examples/tree/ep03-text-input-keyboard) | textarea, keyboard, realtime vs confirmed input |
| EP04 | `ep04-menu-navigation` | [Open EP04](https://github.com/nitikorn20/human-machine-display-tesaiot-dev-kit-hmi-menu-setting-examples/tree/ep04-menu-navigation) | header, tabs, sidebar, menu routing |
| EP05 | `ep05-wifi-list` | [Open EP05](https://github.com/nitikorn20/human-machine-display-tesaiot-dev-kit-hmi-menu-setting-examples/tree/ep05-wifi-list) | WiFi scan flow, polling, AP list rendering |
| EP06 | `ep06-wifi-profile-nvm` | [Open EP06](https://github.com/nitikorn20/human-machine-display-tesaiot-dev-kit-hmi-menu-setting-examples/tree/ep06-wifi-profile-nvm) | WiFi profile form, NVM persistence, load/save/clear |
| EP07 | `ep07-final-wifi-manager` | [Open EP07](https://github.com/nitikorn20/human-machine-display-tesaiot-dev-kit-hmi-menu-setting-examples/tree/ep07-final-wifi-manager) | final WiFi Manager with connect, disconnect, retry, auto-connect |

## Clone a Specific Episode

Clone only the branch you need:

```bash
git clone --branch ep01-basic-label --single-branch https://github.com/nitikorn20/human-machine-display-tesaiot-dev-kit-hmi-menu-setting-examples.git
```

Or clone once and switch branches:

```bash
git clone https://github.com/nitikorn20/human-machine-display-tesaiot-dev-kit-hmi-menu-setting-examples.git
cd human-machine-display-tesaiot-dev-kit-hmi-menu-setting-examples
git switch ep07-final-wifi-manager
```

## Build Prerequisites

- ModusToolbox with `make` available in terminal
- TESAIoT Dev Kit / KIT_PSE84_AI target setup used by the lessons
- 4.3-inch display and any runtime hardware required by the selected episode

## Build Flow

Each episode branch keeps the original embedded project at the repository root. In most branches, the CM55 build flow is:

```bash
cd proj_cm55
make getlibs
make build_proj TOOLCHAIN=GCC_ARM CONFIG=Debug
make program TOOLCHAIN=GCC_ARM CONFIG=Debug
```

Check the branch `README.md` for branch-specific notes, expected runtime behavior, and troubleshooting details.

## Notes

- This repository publishes code examples only.
- The full teaching outline and lesson planning remain in the internal training workspace.
- This repository covers `HMI Menu & Setting` only.
