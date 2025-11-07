# FastAPI Chat Endpoint

A FastAPI application that forwards chat requests to an n8n webhook.

## Setup

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Run the server:
```bash
python main.py
```

Or use uvicorn directly:
```bash
uvicorn main:app --reload
```

## API Endpoints

### POST /chat
Send a chat message to the n8n webhook.

**Request Body:**
```json
{
  "user_query": "Your message here",
  "session_id": "unique-session-id"
}
```

**Example using curl:**
```bash
curl -X POST "http://localhost:8000/chat" \
  -H "Content-Type: application/json" \
  -d '{"user_query": "Hello!", "session_id": "session123"}'
```

**Example using Python:**
```python
import requests

response = requests.post(
    "http://localhost:8000/chat",
    json={
        "user_query": "Hello!",
        "session_id": "session123"
    }
)
print(response.json())
```

### GET /
Health check endpoint to verify the API is running.

## Configuration

The n8n webhook URL is configured in `main.py`:
```python
WEBHOOK_URL = "https://tahmid690.app.n8n.cloud/webhook/b4158c34-5832-4e63-ae88-f2ff75a79e7b"
```
# Backend_webook_data_to_n8n
