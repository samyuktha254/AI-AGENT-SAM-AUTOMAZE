# Appointment Booking Assistant (n8n + Gemini + Google Calendar)

A chat-based AI agent that collects booking details, checks Google Calendar for a free slot, asks for confirmation and creates the appointment.

## Workflow

```
Chat → Booking Agent (AI Agent)
         ├── Gemini Model
         ├── Memory (last 12 interactions)
         ├── Check Availability (Google Calendar)
         └── Book Appointment (Google Calendar)
```

## Booking rules

- 30-minute appointments
- Monday to Saturday, 10:00 to 18:00 IST (Asia/Kolkata)
- Books only after the user confirms

These rules are instructions to the AI, so check bookings before relying on them for real customers.

## Requirements

- An n8n instance
- A Google Gemini API key
- A Google account with Google Calendar

## Build from scratch

For each `{{ ... }}` value, switch the field to **Expression** before pasting. Name nodes as shown, because the prompt refers to the tool names. Labels can differ slightly between n8n versions.

### 1. Chat
Add **Chat Trigger** (When chat message received) and rename it `Chat`.

### 2. Booking Agent
Add **AI Agent** after Chat.

- Source for prompt: `Connected Chat Trigger Node`
- Add Option → **System Message**, switch to Expression and paste:

```
You are a friendly appointment booking assistant. The current date and time is {{ $now.setZone('Asia/Kolkata').toISO() }}.
Appointments are 30 minutes, Monday to Saturday, 10:00 to 18:00 India time.
Steps:
1. Collect the person's name, email, preferred date and time, and reason.
2. Use Check Availability for that slot. Never book in the past or outside working hours.
3. If the slot is busy, suggest another time and check it.
4. Repeat the details and ask the person to confirm.
5. Only after they say yes, use Book Appointment once.
Never say a booking is done unless the tool succeeded.
```

### 3. Gemini Model
Under **Chat Model**, add **Google Gemini Chat Model**. Add your API key and choose an available Flash model.

### 4. Memory
Under **Memory**, add **Simple Memory** and rename it `Memory`.

- Session ID: from the connected Chat Trigger
- Context Window Length: `12`

### 5. Check Availability
Under **Tool**, add **Google Calendar**.

- Resource: `Calendar`
- Operation: `Availability`
- Calendar: From list (select your calendar)
- Start Time:
```
{{ $fromAI('start_time', 'Appointment start in ISO 8601 with +05:30 offset', 'string') }}
```
- End Time:
```
{{ $fromAI('end_time', 'Appointment end, 30 minutes after start, ISO 8601 with +05:30 offset', 'string') }}
```

### 6. Book Appointment
Under **Tool**, add a second **Google Calendar**.

- Resource: `Event`
- Operation: `Create`
- Calendar: the same calendar as above
- Start: same expression as **Start Time**
- End: same expression as **End Time**
- Additional Fields → Summary:
```
{{ $fromAI('title', 'Appointment title including the person name', 'string') }}
```
- Additional Fields → Description:
```
{{ $fromAI('details', 'Name, email and reason', 'string') }}
```

### 7. Workflow settings
Open **⋯ → Settings** and set Timezone to `Asia/Kolkata`.

## Quick option: import instead

Import `10_appointment_booking_assistant.json` using **⋯ → Import from File**. Then add your Gemini and Google Calendar credentials, choose a model and select your calendar **From list** in both calendar nodes.

## Test

Click **Open chat** and send these one at a time, using a future date:

1. `I want to book an appointment`
2. `My name is Priya, email priya@example.com. Book on 28 December 2026 at 11 AM for a course enquiry`
3. `Yes, please confirm`

Check Google Calendar for the event. Then request the same slot again; the assistant should suggest another time.

## Troubleshooting

| Problem | Fix |
|---|---|
| Red warning on Calendar field | Select the calendar using **From list** |
| Gemini `503 Service Unavailable` | Choose another Gemini model or retry after a few minutes |
| Agent keeps running | Stop it, reset the chat session and retry |

To retry automatically, open **Booking Agent → Settings** and enable **Retry On Fail** (3 tries, 5000 ms apart).

## Ideas to extend

- Send a Gmail confirmation
- Add cancel and reschedule options
- Save bookings to Supabase

## Security

Never commit API keys or passwords. If you export the workflow from n8n again, remove your calendar email, credential names and any personal test data before pushing to GitHub.
