## Authentication and Session Notes

- Many endpoints rely on session cookies.
- Some endpoints require a logged in user and return 401 when not authenticated.
- Admin endpoints require admin privileges.

## CSRF

Use this flow for clients that need CSRF-protected POST calls:

1. GET /security/csrf-token
2. Save returned session cookie and csrfToken
3. Send header X-CSRFToken: csrfToken with your next POST request

Response:

{
  "csrfToken": "..."
}

## Star Map APIs

### GET /api/stars

Returns star objects, optionally mixed with planets.

Query params:
- datetime: ISO datetime, optional
- minMag: float, default -2
- maxMag: float, default 20
- mag: float, optional backward-compatible limit
- limit: int, optional
- include_planets: true or false, default false

Response item fields:
- name
- ra
- dec
- mag
- type (star or planet)
- icon (planets only)
- phase_name (when available)
- phase_angle_deg (when available)

### GET /api/stars_meta

Returns magnitude range from star catalogs.

Response:

{
  "minMag": -1.46,
  "maxMag": 12.3
}

### GET /api/planets

Returns sun, moon, and planets for a given time.

Query params:
- datetime: ISO datetime, optional

Response item fields:
- name
- ra
- dec
- mag
- icon
- type = planet
- phase_name (when available)
- phase_angle_deg (when available)
- moon_illumination_fraction (moon only)
- moon_elongation_deg (moon only)

### GET /star_info/<star_name>

Returns detailed info for one object.

For celestial objects (sun/moon/planets), includes:
- name
- ra
- dec
- mag
- type
- phase_name and phase_angle_deg when available

### POST /track_star

Sends coordinates to selected telescope for tracking.

Request JSON:

{
  "name": "Mars",
  "ra": 82.39,
  "dec": 23.35,
  "mag": 1.3
}

Common responses:
- 200 with status tracking
- 401 when user is not logged in
- 422 when no telescope is selected

### GET /get_tracking_status

Returns current tracking state from session.

### POST /stop_tracking

Stops telescope tracking and clears tracked object from session.

### GET /api/telescope_position

Returns current telescope RA/DEC.

Success response:

{
  "status": "success",
  "ra": 123.45,
  "dec": -20.12,
  "telescope_id": "..."
}

## Interface APIs

All interface routes are under /interface.

### POST /interface/search_object

Searches stars and celestial objects.

Request JSON:

{
  "searchValue": "sun"
}

Success response:

{
  "status": "success",
  "data": {
    "Name": "Sun",
    "RA": 123.45,
    "DEC": -10.22,
    "V-Mag": -26.74,
    "phase_name": "Full",
    "phase_angle_deg": 0.12
  }
}

### POST /interface/update_camera

Updates camera settings.

Request JSON fields:
- telescopeId or telescope_id (optional if session has selected telescope)
- shutterSpeed
- iso

### GET /interface/get_camera_choices

Returns current camera settings/options for selected telescope.

### POST /interface/take_photo

Captures a photo for the current authenticated user.

### GET /interface/get_telescopes

Returns known telescopes and online status.

### POST /interface/select_telescope

Stores selected telescope in session.

Request JSON:

{
  "telescopeId": "..."
}

### GET /interface/get_selected_telescope

Returns currently selected telescope from session.

### POST /interface/add_telescope

Adds telescope record.

### POST /interface/remove_telescope

Removes telescope record.

### POST /interface/update_telescope_heartbeat

Updates telescope last-seen heartbeat.

### POST /interface/start_live_view

Starts camera live view.

### POST /interface/stop_live_view

Stops camera live view.

### POST /interface/motor_command

Executes motor action.

Request JSON fields:
- telescope_id or telescopeId
- command
- args (optional)
- motor_id (optional, default motor1)

Supported command values:
- enable
- set_direction
- set_speed
- start
- move_steps
- stop
- set_microsteps
- set_current
- set_mode
- set_accel
- status
- status_all

### POST /interface/get_motors

Returns available motor IDs for selected telescope.

## Security Token APIs

### POST /security/tokens/show

Returns 410 because full token display after creation is not supported.

## Websocket Bridge APIs

### POST /sendCommand

Forwards command payloads to websocket layer.

### GET /liveview/<client_id>

Liveview stream endpoint for a registered client.

### POST /client/register

Registers a websocket client.

### POST /admin/ws/disconnect/<client_id>

Admin endpoint to disconnect a websocket client.

## Developer Release API

### POST /api/developer/releases/upload

Uploads a client release package for admin review.