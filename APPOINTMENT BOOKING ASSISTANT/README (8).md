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

## Setup

1. In n8n, create a workflow and choose **⋯ → Import from File**.
2. Select `10_appointment_booking_assistant.json`.
3. Open **Gemini Model**, add your credential and choose an available model.
4. Open **Check Availability** and **Book Appointment**, then connect Google Calendar.
5. In both nodes, set **Calendar** to **From list** and select the same calendar. (`primary` under **By ID** may be rejected.)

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
