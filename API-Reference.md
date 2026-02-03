  API Reference

  MeshCore Monitor provides REST API endpoints for integration with other applications.

  Base URL

  http://localhost:3000/api

  Authentication

  Most endpoints require authentication via session cookie. Login first at the web interface or use the auth endpoints.

  MeshCore Endpoints

  Get Status

  Returns MeshCore connection status and local node info.

  GET /api/meshcore/status

  Response:
  {
    "success": true,
    "data": {
      "connected": true,
      "localNode": {
        "name": "MyNode",
        "publicKey": "abc123...",
        "shortName": "MN"
      }
    }
  }

  Connect to Device

  Connect to a MeshCore device via serial port or TCP.

  POST /api/meshcore/connect
  Content-Type: application/json

  {
    "port": "/dev/ttyACM0"
  }

  Response:
  {
    "success": true,
    "message": "Connected to MeshCore device"
  }

  Disconnect

  Disconnect from the MeshCore device.

  POST /api/meshcore/disconnect

  Response:
  {
    "success": true,
    "message": "Disconnected"
  }

  Get Nodes

  Returns list of discovered MeshCore nodes.

  GET /api/meshcore/nodes

  Response:
  {
    "success": true,
    "data": [
      {
        "publicKey": "abc123...",
        "name": "Node1",
        "lastSeen": 1706900000000
      }
    ]
  }

  Get Contacts

  Returns the device's contact list.

  GET /api/meshcore/contacts

  Response:
  {
    "success": true,
    "data": [
      {
        "publicKey": "def456...",
        "name": "Contact1",
        "type": "peer"
      }
    ]
  }

  Get Messages

  Returns message history.

  GET /api/meshcore/messages

  Response:
  {
    "success": true,
    "data": [
      {
        "id": "msg-123",
        "fromPublicKey": "abc123...",
        "toPublicKey": null,
        "text": "Hello mesh!",
        "timestamp": 1706900000000
      }
    ]
  }

  Send Message

  Send a message (broadcast or direct).

  POST /api/meshcore/message
  Content-Type: application/json

  {
    "text": "Hello mesh!",
    "toPublicKey": null
  }

  Parameters:
  - text (required): Message content
  - toPublicKey (optional): Destination node public key. If null/omitted, sends broadcast.

  Response:
  {
    "success": true,
    "message": "Message sent"
  }

  Send Advert

  Broadcast presence advertisement.

  POST /api/meshcore/advert

  Response:
  {
    "success": true,
    "message": "Advert sent"
  }

  Meshtastic Endpoints

  Get Connection Status

  GET /api/meshtastic/status

  Response:
  {
    "success": true,
    "data": {
      "connected": true,
      "connectionType": "serial",
      "nodeNum": 1234567890
    }
  }

  Get Nodes

  GET /api/meshtastic/nodes

  Response:
  {
    "success": true,
    "data": [
      {
        "num": 1234567890,
        "user": {
          "longName": "My Node",
          "shortName": "MN",
          "hwModel": "TBEAM"
        },
        "position": {
          "latitude": 35.123,
          "longitude": -80.456
        },
        "deviceMetrics": {
          "batteryLevel": 85
        }
      }
    ]
  }

  Get Channels

  GET /api/meshtastic/channels

  Send Message

  POST /api/meshtastic/message
  Content-Type: application/json

  {
    "text": "Hello!",
    "channelIndex": 0,
    "destinationNum": null
  }

  WebSocket Events

  MeshCore Monitor uses Socket.IO for real-time updates.

  Connection

  import { io } from 'socket.io-client';

  const socket = io('http://localhost:3000');

  socket.on('connect', () => {
    console.log('Connected to WebSocket');
  });

  MeshCore Events

  // New MeshCore message received
  socket.on('meshcore:message', (message) => {
    console.log('New message:', message);
  });

  // MeshCore node discovered
  socket.on('meshcore:node', (node) => {
    console.log('Node discovered:', node);
  });

  // MeshCore connection status changed
  socket.on('meshcore:status', (status) => {
    console.log('Status:', status.connected);
  });

  Meshtastic Events

  // Meshtastic packet received
  socket.on('meshtastic:packet', (packet) => {
    console.log('Packet:', packet);
  });

  // Node info updated
  socket.on('meshtastic:nodeInfo', (nodeInfo) => {
    console.log('Node info:', nodeInfo);
  });

  Error Responses

  All endpoints return errors in this format:

  {
    "success": false,
    "error": "Error message description"
  }

  Common HTTP Status Codes:
  - 200 - Success
  - 400 - Bad request (invalid parameters)
  - 401 - Unauthorized (not logged in)
  - 404 - Not found
  - 500 - Server error

  Rate Limiting

  API endpoints are rate-limited:
  - General endpoints: 100 requests/minute per IP
  - Auth endpoints: 5 requests/minute per IP

  Rate limit headers are included in responses:
  X-RateLimit-Limit: 100
  X-RateLimit-Remaining: 99
  X-RateLimit-Reset: 1706900060

  CSRF Protection

  POST/PUT/DELETE requests require a CSRF token. The token is included in the page and should be sent as:

  X-CSRF-Token: <token>

  Or in the request body as _csrf.

  Examples

  cURL Examples

  # Get MeshCore status
  curl http://localhost:3000/api/meshcore/status

  # Connect to device
  curl -X POST http://localhost:3000/api/meshcore/connect \
    -H "Content-Type: application/json" \
    -d '{"port": "/dev/ttyACM0"}'

  # Send broadcast message
  curl -X POST http://localhost:3000/api/meshcore/message \
    -H "Content-Type: application/json" \
    -d '{"text": "Hello mesh!"}'

  # Send direct message
  curl -X POST http://localhost:3000/api/meshcore/message \
    -H "Content-Type: application/json" \
    -d '{"text": "Hello!", "toPublicKey": "abc123..."}'

  JavaScript Example

  // Fetch nodes
  const response = await fetch('/api/meshcore/nodes');
  const data = await response.json();

  if (data.success) {
    console.log('Nodes:', data.data);
  }

  // Send message
  await fetch('/api/meshcore/message', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'X-CSRF-Token': csrfToken
    },
    body: JSON.stringify({
      text: 'Hello!',
      toPublicKey: null
    })
  });

  OpenAPI Specification

  A full OpenAPI/Swagger specification is available at:

  GET /api/docs

  This provides interactive API documentation and testing.