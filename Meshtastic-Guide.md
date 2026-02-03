  Meshtastic Guide

  This guide covers using MeshCore Monitor with Meshtastic devices.

  What is Meshtastic?

  https://meshtastic.org is an open-source, off-grid mesh communication platform. It uses LoRa radios for long-range, low-power communication.

  Prerequisites

  1. Protobufs submodule initialized:
  git submodule update --init --recursive
  2. A Meshtastic device connected via USB, TCP, or Bluetooth

  Connecting Your Device

  Serial Connection (USB)

  1. Go to Settings tab
  2. Select Serial connection type
  3. Choose your serial port from the dropdown
  4. Click Connect

  TCP/IP Connection (WiFi)

  1. Go to Settings tab
  2. Select TCP connection type
  3. Enter your device's IP address and port (default: 4403)
  4. Click Connect

  Finding Your Device's IP

  If your Meshtastic device has WiFi:
  1. Connect to the device via USB first
  2. Run: meshtastic --info | grep IP
  3. Or check your router's DHCP client list

  Meshtastic Features

  Nodes Tab

  View all nodes on your mesh network:
  - Node name and short name
  - Hardware type (T-Beam, T-Echo, etc.)
  - Battery level and voltage
  - GPS coordinates (if available)
  - Last heard timestamp
  - Signal metrics (SNR, RSSI)

  Map View

  See nodes on an interactive map:
  - Node positions from GPS
  - Click nodes for details
  - Filter by time range

  Channels Tab

  Manage mesh channels:
  - View channel configuration
  - See channel members
  - Monitor channel activity

  Messages Tab

  Send and receive messages:
  - Channel messages - broadcast to channel
  - Direct messages - private to specific node
  - Message history with timestamps

  Telemetry

  Track device metrics:
  - Battery percentage and voltage
  - Device temperature
  - Air quality (if sensor equipped)
  - GPS accuracy

  Common Configuration

  Setting Up WiFi on Your Device

  # Via Meshtastic CLI
  meshtastic --set wifi.ssid "YourNetwork"
  meshtastic --set wifi.psk "YourPassword"
  meshtastic --set wifi.enabled true
  meshtastic --reboot

  Enabling TCP Server

  meshtastic --set network.wifi_enabled true
  meshtastic --reboot

  The device will listen on port 4403 by default.

  Tips and Best Practices

  1. Use meaningful node names - makes identification easier
  2. Keep firmware updated - ensures compatibility
  3. Monitor battery levels - for solar/battery nodes
  4. Check channel PSK - must match across all nodes

  Troubleshooting

  "No devices found"

  - Check USB cable (use data cable, not charge-only)
  - Install device drivers if needed
  - Verify serial port permissions

  "Connection timeout"

  - Device may be in sleep mode
  - Check WiFi connectivity
  - Verify IP address is correct

  "Nodes not appearing"

  - Ensure devices are on same channel
  - Check that PSK matches
  - Verify radio settings (region, frequency)

  "Messages not delivering"

  - Check node is within range
  - Verify channel configuration matches
  - Monitor hop count and route

  See [[Troubleshooting]] for more solutions.

  Dual Protocol Usage

  MeshCore Monitor supports both Meshtastic and MeshCore simultaneously:

  1. Connect Meshtastic device in Settings tab
  2. Connect MeshCore device in MeshCore tab
  3. The header status changes based on which tab you're viewing
  4. Both networks operate independently

  This allows you to:
  - Monitor both mesh networks from one interface
  - Compare coverage and performance
  - Bridge information between networks (manually)

  Resources

  - https://meshtastic.org/docs/
  - https://discord.gg/meshtastic
  - https://meshtastic.org/docs/hardware

  Next Steps

  - [[MeshCore-Guide]] - Set up MeshCore alongside Meshtastic
  - [[Configuration]] - Customize your setup
  - [[API-Reference]] - Integrate with other applications