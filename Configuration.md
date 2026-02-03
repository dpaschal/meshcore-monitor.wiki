  Configuration

  MeshCore Monitor is configured through environment variables. You can set these in a .env file in the project root or export them in your shell.

  Environment Variables

  Server Settings
  ┌──────────┬─────────────┬─────────────────────────────────────────┐
  │ Variable │   Default   │               Description               │
  ├──────────┼─────────────┼─────────────────────────────────────────┤
  │ PORT     │ 3000        │ HTTP server port                        │
  ├──────────┼─────────────┼─────────────────────────────────────────┤
  │ HOST     │ 0.0.0.0     │ Server bind address                     │
  ├──────────┼─────────────┼─────────────────────────────────────────┤
  │ NODE_ENV │ development │ Environment (development or production) │
  └──────────┴─────────────┴─────────────────────────────────────────┘
  Protocol Settings
  ┌─────────────────┬─────────┬───────────────────────────────────────────────┐
  │    Variable     │ Default │                  Description                  │
  ├─────────────────┼─────────┼───────────────────────────────────────────────┤
  │ SKIP_MESHTASTIC │ false   │ Set to true to skip Meshtastic initialization │
  └─────────────────┴─────────┴───────────────────────────────────────────────┘
  Security Settings
  ┌─────────────────┬─────────┬────────────────────────────────────────────────────────┐
  │    Variable     │ Default │                      Description                       │
  ├─────────────────┼─────────┼────────────────────────────────────────────────────────┤
  │ SESSION_SECRET  │ random  │ Secret key for session encryption (set in production!) │
  ├─────────────────┼─────────┼────────────────────────────────────────────────────────┤
  │ ADMIN_PASSWORD  │ -       │ Initial admin password                                 │
  ├─────────────────┼─────────┼────────────────────────────────────────────────────────┤
  │ COOKIE_SECURE   │ false   │ Set to true for HTTPS-only cookies                     │
  ├─────────────────┼─────────┼────────────────────────────────────────────────────────┤
  │ ALLOWED_ORIGINS │ -       │ Comma-separated list of allowed CORS origins           │
  └─────────────────┴─────────┴────────────────────────────────────────────────────────┘
  Database Settings
  ┌──────────────┬─────────┬────────────────────────────┐
  │   Variable   │ Default │        Description         │
  ├──────────────┼─────────┼────────────────────────────┤
  │ DATABASE_URL │ SQLite  │ Database connection string │
  └──────────────┴─────────┴────────────────────────────┘
  Database URL Examples:

  # SQLite (default)
  DATABASE_URL=sqlite:./data/meshcore.db

  # PostgreSQL
  DATABASE_URL=postgresql://user:password@localhost:5432/meshcore

  # MySQL
  DATABASE_URL=mysql://user:password@localhost:3306/meshcore

  Logging Settings
  ┌───────────┬─────────┬──────────────────────────────────────┐
  │ Variable  │ Default │             Description              │
  ├───────────┼─────────┼──────────────────────────────────────┤
  │ LOG_LEVEL │ info    │ Log level (debug, info, warn, error) │
  └───────────┴─────────┴──────────────────────────────────────┘
  Example .env File

  # Server
  PORT=3000
  NODE_ENV=production

  # Security (CHANGE THESE IN PRODUCTION!)
  SESSION_SECRET=your-very-long-random-secret-key-here
  ADMIN_PASSWORD=initial-admin-password

  # CORS (for external access)
  ALLOWED_ORIGINS=https://yourdomain.com,http://localhost:3000

  # Database
  DATABASE_URL=sqlite:./data/meshcore.db

  # Protocol
  SKIP_MESHTASTIC=false

  Production Configuration

  For production deployments:

  1. Set a strong SESSION_SECRET (32+ random characters)
  2. Change the default admin password immediately after first login
  3. Enable HTTPS and set COOKIE_SECURE=true
  4. Set ALLOWED_ORIGINS to your specific domain(s)
  5. Use a persistent database location

  Generating a Secure Session Secret

  # Linux/macOS
  openssl rand -base64 32

  # Node.js
  node -e "console.log(require('crypto').randomBytes(32).toString('base64'))"

  Device Configuration

  Serial Port Access

  Linux:
  # Add user to dialout group
  sudo usermod -a -G dialout $USER
  # Log out and back in

  Finding Serial Ports:

  # Linux
  ls /dev/tty*

  # macOS
  ls /dev/cu.*

  # Windows (PowerShell)
  Get-WMIObject Win32_SerialPort | Select-Object DeviceID, Description

  Common Serial Port Names
  ┌──────────┬────────────────────────────┬────────────────────────────┐
  │ Platform │          MeshCore          │         Meshtastic         │
  ├──────────┼────────────────────────────┼────────────────────────────┤
  │ Linux    │ /dev/ttyACM0, /dev/ttyUSB0 │ /dev/ttyACM0, /dev/ttyUSB0 │
  ├──────────┼────────────────────────────┼────────────────────────────┤
  │ macOS    │ /dev/cu.usbmodem*          │ /dev/cu.usbmodem*          │
  ├──────────┼────────────────────────────┼────────────────────────────┤
  │ Windows  │ COM3, COM4, etc.           │ COM3, COM4, etc.           │
  └──────────┴────────────────────────────┴────────────────────────────┘
  TCP Connection

  For devices with WiFi, you can connect via TCP instead of serial:

  host:port
  Example: 192.168.1.100:4403

  Rate Limiting

  The API includes rate limiting to prevent abuse:

  - General API: 100 requests per minute per IP
  - Auth endpoints: 5 requests per minute per IP

  Next Steps

  - [[MeshCore-Guide]] - Connect your MeshCore device
  - [[Meshtastic-Guide]] - Connect your Meshtastic device
  - [[Troubleshooting]] - Common configuration issues