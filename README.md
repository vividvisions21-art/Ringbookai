# RingBook AI 🤙

**AI-powered call & booking system for local businesses — built on Claude + FastAPI + Vapi.**

The AI agent answers inbound calls, books appointments, confirms via SMS, and sends 24h reminders — all without human involvement.

---

## Architecture

```
Browser / Phone
      │
      ▼
┌─────────────────────┐
│  Vapi.ai            │  ← handles real phone audio (WebRTC/PSTN)
│  (real phone calls) │
└────────┬────────────┘
         │ webhook POST /webhooks/vapi
         ▼
┌─────────────────────┐
│  FastAPI (Python)   │  ← your backend (this repo)
│  + Claude API       │  ← booking intelligence
│  + SQLite / Postgres│
│  + APScheduler      │  ← reminder calls & SMS
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│  Twilio             │  ← SMS confirmations & reminders
└─────────────────────┘
```

---

## Quick Start (local dev — 5 minutes)

### 1. Clone & install

```bash
git clone https://github.com/yourname/ringbook-ai
cd ringbook-ai/backend
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
```

### 2. Configure environment

```bash
cp ../.env.example ../.env
# Edit .env — at minimum set ANTHROPIC_API_KEY
```

### 3. Run

```bash
# From backend/
uvicorn main:app --reload
```

Open **http://localhost:8000** — the full dashboard loads.

### 4. Test AI call simulation

1. Click **AI Call Sim** in the sidebar
2. Fill in customer name & service
3. Click **▶ Start AI Call**
4. Type customer replies in the chat box
5. Watch Claude extract booking details in real time ✓

---

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `ANTHROPIC_API_KEY` | ✅ | Claude API key — get from console.anthropic.com |
| `VAPI_API_KEY` | For real calls | Vapi dashboard → API Keys |
| `VAPI_PHONE_NUMBER_ID` | For real calls | The phone number to call from |
| `WEBHOOK_BASE_URL` | For real calls | Your public HTTPS URL (or ngrok) |
| `TWILIO_ACCOUNT_SID` | For SMS | Twilio console |
| `TWILIO_AUTH_TOKEN` | For SMS | Twilio console |
| `TWILIO_FROM_NUMBER` | For SMS | Your Twilio number |
| `DATABASE_URL` | Optional | Default: SQLite. Use `postgresql+asyncpg://...` for prod |
| `BUSINESS_NAME` | Optional | Defaults to "Sunny's Hair Studio" |

---

## Enabling Real Phone Calls (Vapi)

Vapi handles the actual phone audio. Claude handles the intelligence.

### Step 1 — Get a Vapi account
Sign up at [vapi.ai](https://vapi.ai) → get your API key and buy a phone number.

### Step 2 — Expose your webhook
Use [ngrok](https://ngrok.com) locally:
```bash
ngrok http 8000
# Copy the https URL, e.g. https://abc123.ngrok.io
```

Set in `.env`:
```
WEBHOOK_BASE_URL=https://abc123.ngrok.io
VAPI_API_KEY=your-vapi-key
VAPI_PHONE_NUMBER_ID=your-phone-number-id
```

### Step 3 — Configure Vapi assistant
In your Vapi dashboard (or via API), create an assistant with:
- **Model**: Anthropic Claude (Sonnet)
- **System prompt**: Use the one from your Agent Config page
- **Server URL**: `https://yourapp.com/webhooks/vapi`
- **Tools** (optional): `check_availability`, `confirm_booking` (handled in `/webhooks/vapi`)

### Step 4 — Make an outbound call
```bash
curl -X POST http://localhost:8000/api/calls/outbound \
  -H "Content-Type: application/json" \
  -d '{"customer_name":"Jane Smith","customer_phone":"+16195550100","service":"Haircut","call_type":"Inbound Booking"}'
```

Or use the **🔌 Test Outbound Call** button in the AI Call Sim page.

### What happens on inbound calls
When a customer calls your Vapi number:
1. Vapi connects the call and streams audio
2. Claude (via your system prompt) handles the conversation
3. When the call ends, Vapi POSTs the full transcript to `/webhooks/vapi`
4. Claude extracts booking details from the transcript
5. Booking is auto-confirmed in your database
6. SMS confirmation is sent via Twilio

---

## API Reference

### Bookings
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/bookings/` | List all bookings (filter: `?status=confirmed&search=Jane`) |
| POST | `/api/bookings/` | Create booking |
| PATCH | `/api/bookings/{id}` | Update booking |
| DELETE | `/api/bookings/{id}` | Cancel booking |
| GET | `/api/bookings/stats/summary` | Booking stats |

### Calls
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/calls/simulate/turn` | One turn of an AI call simulation |
| POST | `/api/calls/simulate/end/{id}` | End a simulated call |
| POST | `/api/calls/outbound` | Dispatch real Vapi phone call |
| GET | `/api/calls/` | List all calls |
| GET | `/api/calls/stats/today` | Today's call stats |

### Agent Config
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/agent/` | Get agent configuration |
| PATCH | `/api/agent/` | Update config (prompt, voice, toggles) |
| POST | `/api/agent/reset-prompt` | Reset to default system prompt |

### Webhooks
| Method | Endpoint | Description |
|---|---|---|
| POST | `/webhooks/vapi` | Vapi event receiver (call-started, end-of-call-report) |

Interactive API docs: **http://localhost:8000/docs**

---

## Enabling SMS (Twilio)

1. Sign up at [twilio.com](https://twilio.com)
2. Get a phone number
3. Add credentials to `.env`

SMS is sent automatically after booking confirmation when `sms_confirmation=true` in Agent Config.

---

## Production Deployment

### Docker (recommended)

```bash
cp .env.example .env
# Fill in .env

docker-compose up -d
```

### PostgreSQL (recommended for production)

```
DATABASE_URL=postgresql+asyncpg://user:password@db:5432/ringbook
```

### Railway / Render / Fly.io

All work out of the box — just set environment variables and deploy.

```bash
# Railway
railway init && railway up

# Render
# Connect GitHub repo → set env vars → deploy
```

---

## Project Structure

```
ringbook/
├── backend/
│   ├── main.py              # FastAPI app entry point
│   ├── config.py            # Settings from .env
│   ├── scheduler.py         # APScheduler (reminder calls & SMS)
│   ├── requirements.txt
│   ├── Dockerfile
│   ├── routes/
│   │   ├── bookings.py      # CRUD for appointments
│   │   ├── calls.py         # AI simulation + Vapi dispatch
│   │   ├── agent.py         # Agent config CRUD
│   │   └── webhooks.py      # Vapi webhook receiver
│   └── services/
│       ├── database.py      # SQLAlchemy models + init
│       ├── claude_service.py # Claude API calls
│       ├── vapi_service.py  # Vapi outbound calls
│       └── sms_service.py   # Twilio SMS
├── frontend/
│   ├── templates/
│   │   └── index.html       # Jinja2 shell
│   └── static/
│       ├── css/main.css
│       └── js/
│           ├── api.js        # Backend API client
│           ├── pages.js      # Page renderers
│           └── app.js        # Router + init
├── .env.example
├── .gitignore
└── docker-compose.yml
```

---

## Customising the AI Agent

Edit the **System Prompt** in the Agent Config page (or via `PATCH /api/agent/`).

The prompt supports two template variables:
- `{business_name}` — filled from `BUSINESS_NAME` env var
- `{business_phone}` — filled from `BUSINESS_PHONE` env var

**Example additions to the prompt:**
```
- If the customer asks about pricing, give exact prices.
- Always offer the earliest available slot first.
- If the customer is a VIP (name in: "Maria Chen, James Park"), offer a 10% discount.
- Speak in Spanish if the customer speaks Spanish.
```

---

## Extending with Vapi Tool Calls

Give the AI real-time access to your calendar by adding tool calls to your Vapi assistant:

```json
{
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "check_availability",
        "description": "Check available appointment slots",
        "parameters": {
          "type": "object",
          "properties": {
            "service": { "type": "string" },
            "preferred_date": { "type": "string" }
          }
        }
      }
    },
    {
      "type": "function",
      "function": {
        "name": "confirm_booking",
        "description": "Confirm and create a booking",
        "parameters": {
          "type": "object",
          "properties": {
            "customer_name": { "type": "string" },
            "customer_phone": { "type": "string" },
            "service": { "type": "string" },
            "date": { "type": "string" },
            "time": { "type": "string" },
            "stylist": { "type": "string" }
          }
        }
      }
    }
  ]
}
```

These are handled in `/webhooks/vapi` → `_handle_function_call()`. Connect to a real calendar API (Google Calendar, Acuity, etc.) there.

---

## License

MIT — use freely for your business.
