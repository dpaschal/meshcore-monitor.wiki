  Installation

  This guide covers installing MeshCore Monitor on various platforms.

  Prerequisites

  - Node.js 18+ - JavaScript runtime
  - npm - Package manager (comes with Node.js)
  - Python 3.8+ - Required for MeshCore support
  - Git - For cloning the repository

  Hardware Requirements

  - A Meshtastic device (for Meshtastic monitoring)
  - A MeshCore device (for MeshCore monitoring)
  - USB cable or network access to your device(s)

  Quick Install

  # Clone the repository with submodules
  git clone --recurse-submodules https://github.com/dpaschal/meshcore-monitor.git
  cd meshcore-monitor

  # Install Node.js dependencies
  npm install

  # Install MeshCore Python library
  pip install meshcore

  # Build the application
  npm run build
  npm run build:server

  # Start the server
  npm start

  The application will be available at http://localhost:3000

  Detailed Installation

  Step 1: Clone the Repository

  # Clone with submodules (recommended)
  git clone --recurse-submodules https://github.com/dpaschal/meshcore-monitor.git

  # OR if you already cloned without submodules:
  git clone https://github.com/dpaschal/meshcore-monitor.git
  cd meshcore-monitor
  git submodule update --init --recursive

  Note: The protobufs submodule contains Meshtastic protocol definitions. If you only plan to use MeshCore, you can skip submodules and set SKIP_MESHTASTIC=true.

  Step 2: Install Dependencies

  cd meshcore-monitor

  # Install Node.js dependencies
  npm install

  # Install Python MeshCore library
  pip install meshcore
  # or
  pip3 install meshcore

  Step 3: Build the Application

  # Build frontend
  npm run build

  # Build server
  npm run build:server

  Step 4: Configure (Optional)

  Create a .env file for custom configuration:

  # Server port (default: 3000)
  PORT=3000

  # Skip Meshtastic initialization if only using MeshCore
  SKIP_MESHTASTIC=false

  # CORS allowed origins (for external access)
  ALLOWED_ORIGINS=http://localhost:3000

  # Session secret (change in production!)
  SESSION_SECRET=your-secret-key-here

  Step 5: Start the Server

  npm start

  Platform-Specific Notes

  Linux (Raspberry Pi, Ubuntu, etc.)

  # Install Node.js 18+ via NodeSource
  curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
  sudo apt-get install -y nodejs

  # Install Python and pip
  sudo apt-get install -y python3 python3-pip

  # Grant serial port access (for USB devices)
  sudo usermod -a -G dialout $USER
  # Log out and back in for group change to take effect

  Windows

  1. Install https://nodejs.org/ (LTS version)
  2. Install https://python.org/ (check "Add to PATH")
  3. Use PowerShell or Command Prompt for commands
  4. Serial ports appear as COM3, COM4, etc.

  macOS

  # Install via Homebrew
  brew install node python

  # Install MeshCore library
  pip3 install meshcore

  Running as a Service (Linux)

  Create a systemd service for automatic startup:

  sudo nano /etc/systemd/system/meshcore-monitor.service

  [Unit]
  Description=MeshCore Monitor
  After=network.target

  [Service]
  Type=simple
  User=your-username
  WorkingDirectory=/path/to/meshcore-monitor
  ExecStart=/usr/bin/node dist/server/server.js
  Restart=on-failure
  Environment=PORT=3000

  [Install]
  WantedBy=multi-user.target

  Enable and start:

  sudo systemctl enable meshcore-monitor
  sudo systemctl start meshcore-monitor

  Docker (Coming Soon)

  Docker support is planned for a future release.

  Updating

  cd meshcore-monitor

  # Pull latest changes
  git pull
  git submodule update --recursive

  # Reinstall dependencies (if package.json changed)
  npm install

  # Rebuild
  npm run build
  npm run build:server

  # Restart the server
  npm start

  Next Steps

  - [[Configuration]] - Configure environment variables
  - [[MeshCore-Guide]] - Connect your MeshCore device
  - [[Meshtastic-Guide]] - Connect your Meshtastic device