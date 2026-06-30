# API Reference

## ObservoHandler

### Constructor
```python
ObservoHandler(
    project_id: str,
    api_key: str,
    observo_url: str,
    batch_size: int = 10,
    flush_interval: int = 5,
    level = logging.NOTSET
)
```

**Parameters:**
- `project_id` (str, required): Observo project ID
- `api_key` (str, required): Observo API key
- `observo_url` (str, required): Observo API endpoint URL
- `batch_size` (int, optional): Number of logs to batch before sending (default: 10)
- `flush_interval` (int, optional): Seconds between automatic flushes (default: 5)
- `level` (int, optional): Minimum log level to capture (default: NOTSET)

### Methods

#### flush()
Manually flush remaining logs in batch.
```python
handler.flush()
```

#### close()
Close handler and flush remaining logs.
```python
handler.close()
```

## RequestIDMiddleware

Django middleware that generates unique request IDs.

### Usage
```python
MIDDLEWARE = [
    'observo_handler.middleware.RequestIDMiddleware',
    # ...
]
```

### Attributes Added to Request

- `request.request_id` (str): Unique UUID for the request

### Response Headers

Adds `X-Request-ID` header to all responses.

## REST API

### Ingest Endpoint

**POST** `/api/v1/ingest/`

Ingest log entries.

**Headers:**
- `X-Project-ID`: Project ID
- `Authorization`: `Bearer <api_key>`
- `Content-Type`: `application/json`

**Request Body (Single Log):**
```json
{
  "level": "INFO",
  "message": "User logged in",
  "timestamp": "2026-01-04T12:00:00",
  "request_id": "abc-123",
  "user_id": "42",
  "metadata": {"ip": "192.168.1.1"}
}
```

**Request Body (Bulk):**
```json
{
  "logs": [
    {"level": "INFO", "message": "Log 1"},
    {"level": "ERROR", "message": "Log 2"}
  ]
}
```

**Response (Success):**
```json
{
  "status": "success",
  "message": "Logs ingested successfully"
}
```

**Status Codes:**
- `201`: Created
- `400`: Bad Request
- `401`: Unauthorized
- `500`: Server Error

### Error Event Endpoint

**POST** `/api/v1/events/`

Ingest a structured error event. The server fingerprints it and groups identical
errors into a single **Issue** (deduplication), tracking occurrence counts,
affected users, and first/last-seen times. A previously *resolved* issue that
recurs is automatically reopened as a **regression**.

**Headers:**
- `X-Project-ID`: Project ID
- `Authorization`: `Bearer <api_key>`
- `Content-Type`: `application/json`

**Request Body:**
```json
{
  "level": "ERROR",
  "message": "division by zero",
  "exception_type": "ZeroDivisionError",
  "exception_value": "division by zero",
  "stack_frames": [
    {"filename": "views.py", "module": "app.views", "function": "checkout",
     "lineno": 42, "in_app": true}
  ],
  "request_id": "abc-123",
  "user_id": "42",
  "environment": "production",
  "release": "1.4.0",
  "tags": {"server": "web-01"},
  "context": {"runtime": "python 3.12"}
}
```

Only `message` is required. `stack_frames` is preferred for grouping; when absent
the (normalized) `message` is used as the grouping key.

**Response (Success):**
```json
{
  "status": "success",
  "issue_id": 17,
  "is_new_issue": true,
  "is_regression": false,
  "times_seen": 1
}
```

**Status Codes:**
- `201`: Created
- `400`: Bad Request (e.g. missing `message`)
- `401`: Unauthorized
- `429`: Too Many Requests (rate limit: 1000/min per project)

#### Python SDK

The `observo-handler` package (v1.2.0+) ships exceptions for you:

```python
from observo_handler import init_error_tracking, capture_exception

init_error_tracking(
    project_id="your-project-id",
    api_key="your-api-key",
    observo_url="https://observo.digitalrepublic.space/api/v1/events/",
    environment="production",
    release="1.4.0",
)

try:
    risky()
except Exception:
    capture_exception()   # ships type, value, structured frames, request_id
```

`capture_exception()` never raises — capture failures are written to stderr so
they cannot crash the host application.

#### Alerting on errors

Error tracking integrates with the alerting engine. Create an alert rule with
one of these types to be notified (email / webhook / Slack / Discord):

| Rule type | Fires when |
|-----------|-----------|
| `error_new` | a brand-new issue is seen for the first time |
| `error_regression` | a previously *resolved* issue recurs |
| `error_spike` | error-event count in the time window crosses a threshold |

`error_new` and `error_regression` fire in real time at ingest; `error_spike`
is evaluated on the periodic alert-monitoring run. All honor the rule's
cooldown period.

### Health Check

**GET** `/api/v1/health/`

Check API health.

**Response:**
```json
{
  "status": "healthy",
  "service": "Observo"
}
```