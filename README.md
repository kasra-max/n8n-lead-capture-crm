# Lead Capture & Mini-CRM (n8n + Google Sheets + Gmail + Telegram)

An n8n automation that turns a web form into a small, reliable CRM: every submission is validated, cleaned, de-duplicated, saved to Google Sheets, answered with a welcome email, and announced to the admin on Telegram. Every failure is logged instead of silently lost.

> **Demo video:** _add link here_

## The problem

Small businesses often copy leads into a spreadsheet by hand, reply late, and end up with duplicate entries. This workflow removes the manual steps and makes failures visible.

## What it does

- Collects leads through an n8n **Form Trigger**
- **Validates and cleans** the input (name, email, phone, message length)
- **Rejects invalid input**, logs it to an `Errors` sheet, and alerts the admin on Telegram
- **Detects duplicate emails** and logs them without creating a second lead
- Saves new leads to a **Google Sheets** "CRM"
- Sends an **HTML welcome email** (Gmail) personalized with the lead's name
- Notifies the admin on **Telegram** with the lead's details
- Updates the lead's row: `email_sent = yes`, or `status = failed` with the error text if the email or the Telegram step fails
- Retries Google Sheets calls automatically on temporary network errors

## Workflow

```
Form Trigger
   |
Code: validate & clean
   |
IF valid?
   |-- no  -> Errors sheet + Telegram alert (invalid lead)
   |-- yes -> Google Sheets: look up email
                |
              IF duplicate?
                |-- yes -> Leads sheet: log status = duplicate
                |-- no  -> Append row (status = new)
                            |
                          Gmail: welcome email
                            |-- error   -> Update row: status = failed, error = "Email: ..."
                            |-- success -> Telegram: notify admin
                                            |-- error   -> Update row: status = failed, error = "Telegram: ..."
                                            |-- success -> Update row: email_sent = yes
```

## Google Sheet structure

Create a spreadsheet with two tabs. Row 1 must contain these exact headers.

**`Leads`**

| Column | Purpose |
|---|---|
| id | Unique id (timestamp-based) |
| created_at | Submission time (`YYYY-MM-DD HH:mm`) |
| name | Cleaned name |
| email | Lowercased email |
| phone | Normalized phone number |
| message | Lead's message |
| status | `new` / `duplicate` / `failed` |
| email_sent | `yes` / `no` |
| error | Error text, if any |

**`Errors`** (rejected submissions)

| Column | Purpose |
|---|---|
| created_at | Time of rejection |
| raw_name | Name as submitted |
| raw_email | Email as submitted |
| raw_phone | Phone as submitted |
| reason | Why it was rejected |

## Validation rules

| Field | Rule |
|---|---|
| Name | At least 2 characters; extra spaces are collapsed |
| Email | Must match a valid format; converted to lowercase |
| Phone | Optional. Spaces, dashes and parentheses are removed; digits only (leading `+` allowed); 7 to 15 digits |
| Message | Maximum 1000 characters |

The Code node returns `{ valid, reason, cleanedData, raw }`, which drives the rest of the workflow.

## Setup

1. **Import the workflow.** In n8n open a new workflow, then `... > Import > From file` and choose `lead-capture-workflow.json`.
2. **Create the Google Sheet** described above (tabs `Leads` and `Errors`).
3. **Connect credentials** in n8n:
   - Google Sheets (OAuth2)
   - Gmail (OAuth2)
   - Telegram (bot token from [@BotFather](https://t.me/BotFather))
   
   The exported file contains no credentials, so select your own in every Google Sheets, Gmail and Telegram node.
4. **Replace the placeholders:**
   - `YOUR_SHEET_ID` in every Google Sheets node: pick your spreadsheet in the Document field (and the `Leads` / `Errors` tabs in the Sheet field).
   - `YOUR_CHAT_ID` in both Telegram nodes: your numeric chat id (message your bot with `/start`, then get the id from a bot such as @userinfobot).
5. **Test it.** Click `Execute workflow`, open the form's Test URL, and submit a lead. For permanent use, publish/activate the workflow and share the Production URL.

### Google OAuth notes

- Enable the **Google Sheets API** and the **Gmail API** in your Google Cloud project.
- If the OAuth app stays in *Testing* mode, tokens expire after 7 days. Set the app to *In production* to avoid re-connecting.
- An unverified app shows a warning screen on first sign-in. For personal or client-owned projects you can continue past it.

## Tested scenarios

| # | Scenario | Expected result |
|---|---|---|
| 1 | Valid new lead | Row added, welcome email sent, Telegram alert, `email_sent = yes` |
| 2 | Duplicate email | No second lead; a row with `status = duplicate` is logged |
| 3 | Email without `@` | Rejected, logged in `Errors`, Telegram alert |
| 4 | Empty name | Rejected with a reason |
| 5 | Phone with letters | Rejected with a reason |
| 6 | Message over 1000 characters | Rejected with "Message is longer than 1000 characters" |
| 7 | Email in uppercase | Saved in lowercase |
| 8 | Phone with spaces and dashes | Saved normalized (digits only) |
| 9 | Wrong Telegram chat id | Lead saved, `status = failed`, error `Telegram: ...` |
| 10 | Invalid recipient / email failure | Lead saved, `status = failed`, `email_sent = no`, error `Email: ...` |

## Known limitations

- Duplicates are detected by **email only**.
- n8n must be running (self-hosted or n8n Cloud) for the workflow to execute.
- Gmail sending is subject to Google's daily sending limits; for high volume, use a transactional email service.
- Google Sheets is a convenient CRM for small volumes, not a replacement for a database at scale.
- Two submissions with the same email at exactly the same moment could both pass the duplicate check.

## Files

- `Lead-Capture-Technical-Report.pdf` - technical report (architecture, problems and solutions, test results, limitations)

## Tech stack

n8n, Google Sheets API, Gmail API, Telegram Bot API, JavaScript (validation in the n8n Code node)
