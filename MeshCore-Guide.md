  MeshCore Guide

  This guide covers using MeshCore Monitor with MeshCore devices.

  What is MeshCore?

  https://github.com/rmendes76/MeshCore is a lightweight mesh networking protocol designed for low-power devices. It provides simple, efficient communication between nodes.

  Prerequisites

  1. MeshCore Python library installed:
  pip install meshcore
  2. A MeshCore-compatible device connected via USB or TCP

  Connecting Your Device

  Step 1: Navigate to MeshCore Tab

  Click the MeshCore icon in the sidebar (shows the MeshCore logo).

  Step 2: Enter Connection Details

  For Serial Connection:
  - Enter the serial port (e.g., /dev/ttyACM0 on Linux, COM3 on Windows)

  For TCP Connection:
  - Enter host:port format (e.g., 192.168.1.100:4403)

  Step 3: Click Connect

  The status indicator in the header will change from "Disconnected" to "Connected" with your node name.

  MeshCore Features

  Node Discovery

  After connecting, MeshCore Monitor will automatically discover:
  - Your local node information
  - Other nodes visible on the mesh
  - Contact list from your device

  Sending an Advert

  An "advert" announces your presence on the mesh network, allowing other nodes to discover you.

  1. Click the Send Advert button
  2. Your node broadcasts its presence
  3. Other nodes will see you in their contact list

  Tip: Send an advert when you first join a mesh or after being offline.

  Sending Messages

  Broadcast Message (to everyone)

  1. Leave the destination field empty or select "Broadcast"
  2. Type your message
  3. Click Send

  Direct Message (to specific node)

  1. Select a contact/node from the dropdown
  2. Type your message
  3. Click Send

  Viewing Messages

  The message list shows:
  - Incoming messages from other nodes
  - Outgoing messages you've sent
  - Timestamp for each message
  - Sender/recipient information

  Map Display

  MeshCore nodes with GPS coordinates appear on the map alongside Meshtastic nodes.

  **Viewing MeshCore Nodes on Map**

  1. Connect to your MeshCore device
  2. Navigate to the **Nodes** tab
  3. Ensure **Show MeshCore** is checked in the map controls
  4. MeshCore nodes appear as purple markers with "MC" label

  **Setting GPS Coordinates**

  MeshCore devices need GPS coordinates set to appear on the map. To enable GPS sharing:

  ```python
  import asyncio
  from meshcore import MeshCore, SerialConnection

  async def set_gps():
      cx = SerialConnection('/dev/wio-meshcore', baudrate=115200)
      mc = MeshCore(cx)
      await mc.connect()

      # Enable location sharing in advertisements
      await mc.commands.set_advert_loc_policy(1)

      # Set coordinates (latitude, longitude)
      await mc.commands.set_coords(35.7796, -78.6382)

      # Broadcast new position
      await mc.commands.send_advert()

      await mc.disconnect()

  asyncio.run(set_gps())
  ```

  **Map Marker Types**

  - **Purple "MC" markers** - MeshCore nodes
  - **Blue markers** - Meshtastic nodes
  - **Green "(local)" marker** - Your local node

  > **Note:** Nodes at the same location have a slight offset to prevent overlap.

  Understanding the Interface

  Status Bar

  The header shows your MeshCore connection status:
  - Disconnected - No device connected
  - Connected to [NodeName] - Successfully connected

  Node List

  Shows all discovered MeshCore nodes with:
  - Node name
  - Public key (for addressing)
  - Last seen timestamp

  Contacts

  Your device's contact list, populated through:
  - Receiving adverts from other nodes
  - Manual contact addition on device

  Common Serial Port Names
  ┌─────────────┬──────────────┬─────────┬────────────────────┐
  │ Device Type │    Linux     │ Windows │       macOS        │
  ├─────────────┼──────────────┼─────────┼────────────────────┤
  │ WIO Tracker │ /dev/ttyACM0 │ COM3    │ /dev/cu.usbmodem*  │
  ├─────────────┼──────────────┼─────────┼────────────────────┤
  │ T-Echo      │ /dev/ttyACM0 │ COM3    │ /dev/cu.usbmodem*  │
  ├─────────────┼──────────────┼─────────┼────────────────────┤
  │ Generic USB │ /dev/ttyUSB0 │ COM4    │ /dev/cu.usbserial* │
  └─────────────┴──────────────┴─────────┴────────────────────┘
  Tips and Best Practices

  1. Send an advert when first connecting to announce your presence
  2. Check connection status in the header - it should show your node name
  3. Refresh the page if nodes don't appear after connecting
  4. Use udev rules on Linux to create persistent device names

  Creating Persistent Device Names (Linux)

  Create /etc/udev/rules.d/99-meshcore.rules:

  SUBSYSTEM=="tty", ATTRS{idVendor}=="YOUR_VENDOR_ID", ATTRS{idProduct}=="YOUR_PRODUCT_ID", SYMLINK+="meshcore"

  Then use /dev/meshcore as your serial port.

  Troubleshooting

  "Connection failed"

  - Check the serial port exists: ls /dev/tty*
  - Ensure you have permission: sudo usermod -a -G dialout $USER
  - Verify the device is a MeshCore device

  "No nodes appearing"

  - Send an advert to announce presence
  - Check that other nodes are powered on and in range
  - Verify mesh channel settings match

  "Messages not sending"

  - Check connection status shows "Connected"
  - Verify the destination node is reachable
  - Check server logs for errors

  See [[Troubleshooting]] for more solutions.

  Next Steps

  - [[Meshtastic-Guide]] - Set up Meshtastic alongside MeshCore
  - [[Configuration]] - Customize your setup
  - [[API-Reference]] - Integrate with other applications