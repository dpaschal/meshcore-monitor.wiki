MeshCore Monitor

  Welcome to the MeshCore Monitor wiki! This is your comprehensive guide to monitoring both Meshtastic and MeshCore mesh networks from a single web interface.

  What is MeshCore Monitor?

  MeshCore Monitor is a web application that provides real-time monitoring, messaging, and management for mesh networking devices. It's a fork of
  https://github.com/Yeraze/meshmonitor by Yeraze, extended to support the https://github.com/rmendes76/MeshCore protocol alongside Meshtastic.

  Key Features

  Dual Protocol Support

  - Meshtastic - Full support for Meshtastic devices via protobuf protocol
  - MeshCore - Native support for MeshCore devices via Python library

  Meshtastic Features

  - Real-time node monitoring with map visualization
  - Channel management and messaging
  - Telemetry tracking (battery, GPS, environment)
  - Admin commands and device configuration
  - Multi-user authentication

  MeshCore Features

  - Device connection via serial or TCP
  - Node and contact discovery
  - Broadcast and direct messaging
  - Advert sending for presence announcement
  - Remote admin capabilities (coming soon)

  Quick Links
  ┌──────────────────────┬────────────────────────────────────────────┐
  │         Page         │                Description                 │
  ├──────────────────────┼────────────────────────────────────────────┤
  │ [[Installation]]     │ How to install and set up MeshCore Monitor │
  ├──────────────────────┼────────────────────────────────────────────┤
  │ [[Configuration]]    │ Environment variables and settings         │
  ├──────────────────────┼────────────────────────────────────────────┤
  │ [[MeshCore-Guide]]   │ Using MeshCore features                    │
  ├──────────────────────┼────────────────────────────────────────────┤
  │ [[Meshtastic-Guide]] │ Using Meshtastic features                  │
  ├──────────────────────┼────────────────────────────────────────────┤
  │ [[Troubleshooting]]  │ Common issues and solutions                │
  ├──────────────────────┼────────────────────────────────────────────┤
  │ [[API-Reference]]    │ REST API documentation                     │
  └──────────────────────┴────────────────────────────────────────────┘
  Community

  - GitHub Issues: https://github.com/dpaschal/meshcore-monitor/issues
  - GitHub Discussions: https://github.com/dpaschal/meshcore-monitor/discussions
  - NC Mesh Discord: https://discord.gg/ncmesh
  - NC Mesh Website: https://ncmesh.net

  Support Development

  If you find MeshCore Monitor useful, consider supporting its development:

  https://buymeacoffee.com/dpaschal

  License

  BSD-3-Clause License - This project is a fork of https://github.com/Yeraze/meshmonitor which is also BSD-3-Clause licensed.

  Acknowledgments

  - https://github.com/Yeraze - Creator of MeshMonitor
  - https://meshtastic.org - Open source mesh networking
  - https://github.com/rmendes76/MeshCore - Lightweight mesh protocol