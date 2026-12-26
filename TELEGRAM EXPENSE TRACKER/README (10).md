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

## Preparation

1. In Telegram, message **@BotFather**, send `/newbot` and copy the bot token.
2. Create a Google Sheet with a tab named `Expenses` and these headers in row 1:

   | Date | Amount | Category | Description | Original Message |
   |---|---|---|---|---|

## Build from scratch

For each `{{ ... }}` value, switch the field to **Expression** before pasting. Name nodes exactly as shown, because expressions refer to these names. Labels can differ slightly between n8n versions.

### 1. Telegram Message
Add **Telegram Trigger** (On message).

- Credential: your bot token
- Trigger On: `Message`

### 2. Read Expense
Add **Information Extractor** and connect it after the trigger.

- Text:
```
{{ $json.message.text || 'no text' }}
```
- Schema Type: `From Attribute Descriptions`
- Add these three attributes, with **Required** off:

| Name | Type | Description (prompt) |
|---|---|---|
| `amount` | Number | `Amount spent. Use 0 if the message is not an expense.` |
| `category` | String | `One of: Food, Travel, Shopping, Bills, Health, Education, Other` |
| `description` | String | `Short description of what the money was spent on` |

These descriptions are the AI prompts. You don't need to write a separate system prompt.

### 3. Gemini Model
Click **Model** under Read Expense and add **Google Gemini Chat Model**. Add your API key and choose an available Flash model.

### 4. Is Expense?
Add an **If** node after Read Expense.

- Value 1: `{{ $json.output.amount }}`
- Operation: Number → `is greater than`
- Value 2: `0`
- Turn on **Convert types where required**

### 5. Save Expense
Add **Google Sheets** to the **true** output.

- Resource: `Sheet Within Document`
- Operation: `Append Row`
- Document: By URL (paste your sheet URL)
- Sheet: By Name, `Expenses`
- Mapping Column Mode: `Map Each Column Manually`

| Column | Value |
|---|---|
| Date | `{{ $now.format('yyyy-MM-dd') }}` |
| Amount | `{{ $json.output.amount }}` |
| Category | `{{ $json.output.category \|\| 'Other' }}` |
| Description | `{{ $json.output.description }}` |
| Original Message | `{{ $('Telegram Message').item.json.message.text }}` |

### 6. Confirm
Add **Telegram → Send a text message** after Save Expense.

- Chat ID:
```
{{ $('Telegram Message').item.json.message.chat.id }}
```
- Text:
```
Saved: {{ $('Read Expense').item.json.output.amount }} ({{ $('Read Expense').item.json.output.category || 'Other' }})
```

### 7. Ask Again
Add **Telegram → Send a text message** to the **false** output of Is Expense?.

- Chat ID: same as Confirm
- Text:
```
Please send an expense with an amount, for example: Spent 250 on lunch
```

In both send nodes, under **Additional Fields**, you can turn off **Append n8n Attribution**.

## Quick option: import instead

Import `07_telegram_expense_tracker.json` using **⋯ → Import from File**, then add your credentials, model and sheet URL.

## Publish

When all nodes are ready, publish (activate) the workflow.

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
