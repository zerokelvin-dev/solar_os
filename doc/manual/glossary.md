+++
id = "glossary"
title = "Glossary"
section = "concept"
summary = "Definitions, naming rules, and code types for SolarOS terms"
aliases = ["terms", "terminology"]
keywords = "glossary terms terminology definitions names app command job session shell package module service driver port stream"
packages_any = []
+++
# Glossary

This page defines the words used across the SolarOS manual, shell, and source.
The [overview](overview.md) explains how the parts work together.

## Programs

| Term | Meaning | In the source |
| --- | --- | --- |
| **App** | A foreground program that runs in a session. `apps` lists the ones in the firmware. | `solar_os_app_t`, listed in `solar_os_app_registry.c` |
| **Command** | A word the shell runs. Built-in commands run inside the shell. Typing an app's name starts that app. | `shell_builtin_commands` in `solar_os_shell.c` |
| **Job** | A named background worker. It keeps running when you switch sessions, and each name has at most one running instance. `jobs` lists them. | `solar_os_job_t`, listed in `solar_os_job_registry.c` |
| **Script** | A Python, Lua, LiveScript, or shell file run by its interpreter. | No descriptor of its own |
| **Playground app** | A community program installed from the Playground catalog and run with `playground run ID`. | Discovery kind `SOLAR_OS_APP_DISCOVERY_PLAYGROUND` |

An app has one of three classes. A **command** app writes output in sequence
like a shell command, a **TUI** app draws text cells, and a **GUI** app draws
graphics. The class describes the display style: `curl` is an app of class
command, while `ls` is a built-in command.

## Where programs run

| Term | Meaning | In the source |
| --- | --- | --- |
| **Shell** | The program that reads and runs commands. It has its own working directory and history. | `solar_os_shell.c` |
| **Session** | One shell or app attached to a display target or port. | `solar_os_sessions.h` |
| **Display target** | A named screen or canvas: a panel, joined panels, a viewport, or a virtual display. | `solar_os_display.h` |
| **Port** | A named byte connection, such as UART, USB CDC, or a Link radio connection. | `solar_os_port.h` |

## How software is delivered

| Term | Meaning | In the source |
| --- | --- | --- |
| **Package** | A feature selected when the firmware is built. `pkg system` lists the ones in your firmware. | `packages/solar_os_packages.toml` |
| **Flavor** | A named selection of packages for a firmware build. | `flavors/` |
| **Module** | Compiled code installed on a running device. Its type is app, job, driver, or library. | `solar_os_module_type_t` |

The `pkg` command installs and removes modules. Packages are fixed when the
firmware is built.

## Hardware and data

| Term | Meaning | In the source |
| --- | --- | --- |
| **Board profile** | The description of a board's hardware, pins, and built-in devices. | `boards/` |
| **Capability** | Something a board or app declares that it supports or needs, such as graphics. | Board profiles; `SOLAR_OS_APP_CAP_*` |
| **Driver** | Code that operates a particular device. | `src/drivers/` and expansion drivers |
| **Bus** | A named hardware connection, such as `i2c0`. | `solar_os_buses.h` |
| **Service** | A shared interface to hardware or an OS feature. Modules request a service by name and ABI version. | `src/services/` |
| **Stream** | A named source or destination for scalar values, bytes, audio, or video. | See [Continuous controls](controls.md) |
| **Parameter** | A named setting published by a running app, such as `synth.filter.cutoff`. | See [Continuous controls](controls.md) |

A service is an interface, and a job is something that runs. A job can provide
a service while it is running, as [Plumb](plumb.md) does.

## Names

A **name** is what you type, and a **title** is what a menu or status line
displays.

| Name | Unique among | Notes |
| --- | --- | --- |
| Built-in app | Built-in apps | Lowercase letters, digits, and `-`. |
| Built-in job | All jobs | Lowercase letters, digits, and `-`. |
| Module ID | Installed modules of the same type | Up to 31 letters, digits, `-`, `_`, or `.`. A job module can register its job under a different name. |

Apps and commands can share a name. The shell looks for a built-in command
first, then an app, then an alias. An installed foreground app normally
replaces a built-in app with the same name. Firmware with built-in Lua keeps
its own `lua`.

## Quick reference

An app is a foreground program in a session. A command is a word the shell
runs; built-in commands take precedence over apps with the same name. A job is
a named background worker with one running instance per name. A session is one
shell or app on a display target or port. A package is chosen when firmware is
built; a module is compiled code installed on the device with pkg. A driver
operates a device, and a service is the shared interface programs use. Use
apps, commands, jobs, session list, and pkg installed to see what is available.
