# Satellite View

A cross-platform application for Windows (WPF) and Android designed to track and visualize satellites in real-time. This project utilizes 3D rendering to provide both a global perspective and an immersive point-of-view experience.

---

## Features

* **Global Map Integration:** Track satellite trajectories and current positions over a 2D or 3D coordinate system.
* **Immersive POV Mode:** Experience the perspective of a satellite or view the sky from a specific ground location to identify passing objects.
* **Real-time Data:** Fetches and calculates satellite positions based on current TLE (Two-Line Element) sets.
* **Cross-Platform Support:** High-performance visualization across Windows desktop and Android environments.

---

## Technical Stack

* **Framework:** .NET / WPF (Windows Presentation Foundation)
* **3D Engine:** [three.js](https://threejs.org/) (Rendered via WebView2/Chromium)
* **Language:** C# for application logic and JavaScript for 3D visualizations

---

## Getting Started

### Prerequisites

* [.NET 10 Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) (This is embedded into the installer and will be installed automatically
* **WebView2 Runtime:** Required for rendering main parts of the app.

To use in Windows, you can download and install the `.msi` file from [releases](https://github.com/SepehrHR/SatelliteViewRelease/releases) page.

For Android, just download and install `.apk` file from [releases](https://github.com/SepehrHR/SatelliteViewRelease/releases) page.
