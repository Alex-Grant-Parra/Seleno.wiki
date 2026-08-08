SELENO is a Flask application that combines web pages, APIs, astronomy calculations, and realtime telescope communication.

## High-Level Components

- HTTP application layer: Server.py + controllers/
- Realtime layer: app/WebsocketServer.py
- Data layer: app/db.py + models/
- Security layer: security/
- Astronomy computation layer: algorithms/
- Frontend layer: templates/ + static/

## Request and Data Flow

1. Browser requests a page or API endpoint.
2. Flask routes the request to a controller blueprint.
3. Controller reads or writes data using models and SQLAlchemy.
4. For star map data, controller calls astronomy functions in algorithms/.
5. For realtime control, HTTP endpoints bridge into WebSocket services.
6. Response is returned as HTML, JSON, or stream output.

## Realtime Flow

1. Telescope client authenticates over WebSocket with token and client_id.
2. Server tracks connected clients in memory.
3. Browser or backend sends command through HTTP endpoint.
4. WebSocket command channel forwards execution to the client.
5. Live camera frames stream through a separate WebSocket channel and are exposed as MJPEG.

## Security Posture Summary

- CSRF protection enabled for Flask forms and API patterns.
- IP blacklist and suspicious request detection.
- Login, 2FA, trusted device controls.
- WebSocket token validation with event logging.

## Related Pages

- [Server Bootstrap and App Lifecycle](./Server-Bootstrap-and-Lifecycle.md)
- [Controllers and Routes](./Controllers-and-Routes.md)
- [WebSocket Services](./WebSocket-Services.md)
- [Security Layer](./Security-Layer.md)
