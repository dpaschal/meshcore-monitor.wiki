 Troubleshooting

  Common issues and solutions for MeshCore Monitor.

  Connection Issues

  Serial Port Not Found

  Symptoms:
  - Port dropdown is empty
  - "No devices found" error

  Solutions:

  1. Check physical connection
    - Use a data-capable USB cable (not charge-only)
    - Try a different USB port
    - Try a different cable
  2. Verify device is recognized
  # Linux
  ls /dev/tty*
  dmesg | tail -20

  # Windows (PowerShell)
  Get-WMIObject Win32_SerialPort

  # macOS
  ls /dev/cu.*
  3. Check permissions (Linux)
  sudo usermod -a -G dialout $USER
  # Log out and back in
  4. Install drivers (Windows)
    - Install CH340/CP2102 drivers if needed
    - Check Device Manager for unknown devices

  TCP Connection Failed

  Symptoms:
  - "Connection refused" or "timeout" error
  - Unable to connect to IP address

  Solutions:

  1. Verify device IP
  # Ping the device
  ping 192.168.x.x

  # Check if port is open
  nc -zv 192.168.x.x 4403
  2. Check device WiFi settings
    - Ensure WiFi is enabled on device
    - Verify device is on same network
    - Check router for assigned IP
  3. Firewall settings
    - Allow port 4403 through firewall
    - Check router doesn't block internal traffic

  MeshCore Python Library Errors

  Symptoms:
  - "meshcore module not found"
  - Python-related errors in logs

  Solutions:

  1. Install/reinstall meshcore
  pip install --upgrade meshcore
  # or
  pip3 install --upgrade meshcore
  2. Check Python path
  which python3
  pip3 show meshcore
  3. Virtual environment issues
    - Ensure meshcore is installed in the correct environment
    - Check PATH includes Python bin directory

  Messaging Issues

  Messages Not Sending

  Symptoms:
  - Send button clicked but message doesn't appear
  - No confirmation of message sent

  Solutions:

  1. Check connection status
    - Header should show "Connected to [NodeName]"
    - Reconnect if showing "Disconnected"
  2. Check server logs
  # View application logs
  npm start 2>&1 | tee app.log
  3. Verify device is transmitting
    - Check TX indicator on device
    - Monitor device logs if available

  Messages Not Receiving

  Symptoms:
  - Other nodes report sending but messages don't appear
  - Node list shows nodes but no messages

  Solutions:

  1. Refresh the page
    - WebSocket connection may have dropped
    - Hard refresh: Ctrl+Shift+R
  2. Check channel/encryption settings
    - All nodes must use same PSK
    - Verify channel configuration matches
  3. Check range/signal
    - Nodes may be out of range
    - Check SNR/RSSI values

  Node Discovery Issues

  No Nodes Appearing

  Symptoms:
  - Node list is empty
  - Only local node shows

  Solutions:

  1. Send an advert (MeshCore)
    - Click "Send Advert" button
    - Wait for responses
  2. Wait for mesh updates (Meshtastic)
    - Nodes appear as they're heard
    - May take several minutes
  3. Check radio settings
    - Frequency/region must match
    - Spreading factor should be compatible

  Nodes Appearing Offline

  Symptoms:
  - Nodes show but marked as offline
  - "Last seen" timestamps are old

  Solutions:

  1. Node may be powered off or out of range
  2. Check time synchronization
    - Ensure server time is correct
    - NTP should be enabled

  UI Issues

  White Screen / Page Won't Load

  Symptoms:
  - Blank white page
  - JavaScript errors in console

  Solutions:

  1. Check browser console
    - Press F12 → Console tab
    - Look for error messages
  2. Clear browser cache
  Ctrl+Shift+Delete → Clear cached images and files
  3. Rebuild application
  npm run build
  npm run build:server
  npm start

  Header Shows Wrong Status

  Symptoms:
  - Status doesn't match actual connection
  - Status doesn't update when switching tabs

  Solutions:

  1. Refresh the page
  2. Check that status polling is working
    - Open Network tab in browser dev tools
    - Look for /api/meshcore/status requests

  Database Issues

  Database Locked

  Symptoms:
  - "SQLITE_BUSY" errors
  - Operations fail intermittently

  Solutions:

  1. Only run one instance
    - Ensure only one server process is running
    - Check: ps aux | grep node
  2. Use PostgreSQL for production
    - SQLite doesn't handle concurrent writes well
    - Set DATABASE_URL to PostgreSQL connection

  Data Not Persisting

  Symptoms:
  - Data lost after restart
  - Messages/nodes disappear

  Solutions:

  1. Check database path
    - Ensure data/ directory exists
    - Check write permissions
  2. Verify DATABASE_URL
    - Check .env file
    - Ensure path is absolute or correct relative path

  Performance Issues

  High CPU Usage

  Symptoms:
  - Server using excessive CPU
  - Slow response times

  Solutions:

  1. Check for runaway processes
  top -c | grep node
  2. Reduce polling frequency
    - Check for tight loops in custom code
  3. Use production build
  NODE_ENV=production npm start

  Memory Leaks

  Symptoms:
  - Memory usage grows over time
  - Eventually crashes with OOM

  Solutions:

  1. Restart periodically
    - Use systemd restart on failure
    - Or use PM2 for process management
  2. Check for event listener leaks
    - Ensure connections are properly cleaned up

  JavaScript Heap Out of Memory

  Symptoms:
  - "FATAL ERROR: Reached heap limit Allocation failed - JavaScript heap out of memory"
  - Server crashes during startup or operation
  - V8 garbage collection messages before crash

  Solutions:

  1. Use the default start script (v1.0.3+)
    - As of v1.0.3, `npm start` automatically allocates 4GB heap
    - Just run: `npm start`

  2. Manual heap size increase (older versions)
    - Set NODE_OPTIONS before starting:
  ```bash
  export NODE_OPTIONS="--max-old-space-size=4096"
  npm start
  ```
    - Or run directly:
  ```bash
  node --max-old-space-size=4096 dist/server/server.js
  ```

  3. For systemd service
    - Add to your service file:
  ```ini
  [Service]
  Environment="NODE_OPTIONS=--max-old-space-size=4096"
  ```

  4. For Docker deployments
    - Add to docker-compose.yml:
  ```yaml
  environment:
    - NODE_OPTIONS=--max-old-space-size=4096
  ```

  5. If still running out of memory
    - Increase to 8192 (8GB) for larger networks
    - Check system has enough RAM available
    - Consider PostgreSQL instead of SQLite for large datasets

  Getting Help

  If these solutions don't resolve your issue:

  1. Check existing issues: https://github.com/dpaschal/meshcore-monitor/issues
  2. Search discussions: https://github.com/dpaschal/meshcore-monitor/discussions
  3. Join our community: https://discord.gg/ncmesh
  4. Open a new issue with:
    - Steps to reproduce
    - Error messages/logs
    - Environment details (OS, Node version, etc.)