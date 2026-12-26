# Invoice / Receipt Extractor (n8n + Gemini + Google Drive + Google Sheets)

Upload a PDF invoice through a form. The workflow saves the PDF to Google Drive, uses AI to read the key details and adds them to Google Sheets with a link to the file.

## Workflow

```
Upload Invoice ─┬─ Upload to Drive ─────────────────────────────────┬─ Join Results → Save Invoice
                └─ Extract PDF Text → Read Invoice (+ Gemini Model) ─┘
```

## Requirements

- An n8n instance
- A Google Gemini API key
- A Google account with Drive and Sheets
- A PDF invoice with selectable text (scans and photos need OCR, which this workflow does not include)

## Preparation

Create a Google Sheet with a tab named `Invoices` and these headers in row 1, with no extra spaces:

| Invoice Number | Invoice Date | Vendor | Tax | Total | Currency | File Name | File Link |
|---|---|---|---|---|---|---|---|

## Build from scratch

For each `{{ ... }}` value, switch the field to **Expression** before pasting. Name nodes exactly as shown. Labels can differ slightly between n8n versions.

### 1. Upload Invoice
Add **n8n Form Trigger** (On form submission).

- Form Title: `Upload Invoice`
- Form Description: `Upload a text-based PDF invoice or receipt.`
- Add a form element:
  - Field Name: `Invoice`
  - Element Type: `File`
  - Multiple Files: **off**
  - Accepted File Types: `.pdf`
  - Required: **on**

### 2. Upload to Drive
Add **Google Drive → Upload file** and connect it to Upload Invoice.

- Input Data Field Name: `Invoice`
- File Name:
```
{{ $binary.Invoice.fileName }}
```
- Parent Drive: `My Drive`
- Parent Folder: `/ (Root folder)` or your own folder

### 3. Extract PDF Text
Add a second connection from **Upload Invoice** to **Extract from File → Extract From PDF**.

- Input Binary Field: `Invoice`

### 4. Read Invoice
Add **Information Extractor** after Extract PDF Text.

- Text:
```
{{ $json.text }}
```
- Schema Type: `From Attribute Descriptions`
- Add these attributes, with **Required** off:

| Name | Type | Description (prompt) |
|---|---|---|
| `invoice_number` | String | `Invoice or receipt number. Empty if not present.` |
| `invoice_date` | String | `Invoice date in YYYY-MM-DD format. Empty if not present.` |
| `vendor` | String | `Name of the business that issued the invoice` |
| `tax` | Number | `Total tax amount as a number. Use 0 if not shown.` |
| `total` | Number | `Final total payable including tax, as a number without currency symbols` |
| `currency` | String | `Three letter currency code, for example INR or USD` |

These descriptions are the AI prompts. No separate system prompt is needed.

### 5. Gemini Model
Click **Model** under Read Invoice and add **Google Gemini Chat Model**. Add your API key and choose an available Flash model.

### 6. Join Results
Add a **Merge** node.

- Mode: `Combine`
- Combine By: `Position`
- **Input 1:** connect Upload to Drive
- **Input 2:** connect Read Invoice

This brings the Drive link and the invoice details together.

### 7. Save Invoice
Add **Google Sheets** after Join Results.

- Resource: `Sheet Within Document`
- Operation: `Append Row`
- Document: By URL (paste your sheet URL)
- Sheet: By Name, `Invoices`
- Mapping Column Mode: `Map Each Column Manually`

| Column | Value |
|---|---|
| Invoice Number | `{{ $json.output.invoice_number }}` |
| Invoice Date | `{{ $json.output.invoice_date }}` |
| Vendor | `{{ $json.output.vendor }}` |
| Tax | `{{ $json.output.tax }}` |
| Total | `{{ $json.output.total }}` |
| Currency | `{{ $json.output.currency }}` |
| File Name | `{{ $('Upload Invoice').item.binary.Invoice.fileName }}` |
| File Link | `{{ $json.webViewLink }}` |

## Test

1. Click **Execute workflow**.
2. Upload a dummy PDF invoice in the form.
3. Check that all nodes turn green.
4. Check the new row in your sheet and click the **File Link**.

Publish the workflow when you want to use the Production form URL.

## Troubleshooting

| Problem | Fix |
|---|---|
| File Link is empty | Switch the field to **Expression** and paste `{{ $json.webViewLink }}` |
| `No path back to referenced node` | Check both connections into Join Results |
| No details extracted | Use a PDF with selectable text |
| Gemini `503 Service Unavailable` | Choose another Gemini model or retry after a few minutes |

## Security

Use dummy invoices for practice, because the invoice text is sent to Gemini. Drive links stay private unless you share the file. The form has no authentication by default, so add it before real use. Never commit API keys, sheet URLs or real invoices to GitHub.
