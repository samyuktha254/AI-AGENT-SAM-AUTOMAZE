# Telegram Expense Tracker (n8n + Gemini + Google Sheets)

Send an expense to a Telegram bot. AI reads the amount, category and description, saves them to Google Sheets and replies with a confirmation.

## Workflow

```
Telegram Message → Read Expense (Gemini) → Is Expense?
                                            ├── Yes → Save Expense → Confirm
                                            └── No  → Ask Again
```

## Requirements

- An n8n instance with a public HTTPS address
- A Telegram account
- A Google Gemini API key
- A Google account with Google Sheets

## Setup

1. In Telegram, message **@BotFather**, send `/newbot` and copy the bot token.
2. Create a Google Sheet with a tab named `Expenses` and these headers in row 1:

   | Date | Amount | Category | Description | Original Message |
   |---|---|---|---|---|

3. In n8n, create a workflow, choose **⋯ → Import from File** and select `07_telegram_expense_tracker.json`.
4. Add the bot token credential to all three Telegram nodes.
5. In **Gemini Model**, add your credential and choose an available model.
6. In **Save Expense**, connect Google Sheets and paste your sheet's URL.
7. Publish (activate) the workflow.

## Usage

Send one expense per message:

- `Spent 250 on lunch`
- `Paid 1200 electricity bill`
- `Auto to office 80`

Example reply: `Saved: 250 (Food)`

A message without an amount, such as `Hello`, gets a request to send an expense.

Categories: Food, Travel, Shopping, Bills, Health, Education, Other.

## Troubleshooting

| Problem | Fix |
|---|---|
| Bot does not reply | Check that the workflow is active and the bot token is correct |
| Nothing saved to the sheet | Check the sheet URL, tab name and headers |
| Gemini `503 Service Unavailable` | Choose another Gemini model or retry after a few minutes |

## Ideas to extend

- Add a `/total` command for monthly spending
- Set a budget alert
- Save expenses to Supabase

## Security

Never commit bot tokens or API keys. Anyone who finds the bot can add expenses, so restrict it to your chat ID in the Telegram trigger's additional fields. Before pushing a re-exported workflow, remove your sheet URL, chat ID and credential names.
