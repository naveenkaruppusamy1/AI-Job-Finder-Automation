# AI Job Finder Automation

An n8n workflow that fetches remote job postings, analyses them with Google Gemini, filters valid opportunities, and saves the results to Google Sheets.

## Workflow

`Schedule Trigger → HTTP Request → Code → Loop Over Items → Wait → AI Agent (Google Gemini) → IF → Google Sheets`

## Features

- Fetches job listings from the Remote OK API.
- Normalizes job details with a JavaScript Code node.
- Uses Google Gemini to analyse each posting.
- Extracts job category, required experience, candidate level, required skills, location eligibility, and an explanation.
- Filters postings using the AI `suitable` Boolean.
- Appends suitable jobs to Google Sheets.
- Includes a daily schedule trigger configured for 9:00 (workflow timezone).

## Requirements

- n8n
- Google Gemini API credentials connected in n8n
- Google Sheets OAuth2 credentials connected in n8n
- A Google Sheet with matching column headers

## Setup

1. Download `AI Job Finder - GitHub Safe.json`.
2. In n8n, open **Workflows** and choose **Import from File**.
3. Select the downloaded JSON file.
4. Open the **Google Gemini Chat Model** node and select your own Gemini credential.
5. Open **Append row in sheet** and select your own Google Sheets credential.
6. Select your own spreadsheet and worksheet.
7. Make sure the worksheet headers match the mapped column names in the Google Sheets node:
   - Job ID
   - Job Title
   - Company
   - Location
   - Job Type
   - Salary
   - Application Link
   - Published Date
   - AI Analysis
   - Category
   - Requried Skills
   - Experience Required
   - Location Eligibility
   - Category Level
8. Test the workflow manually before activating it.
9. Set the workflow timezone under **Workflow Settings** if needed, then activate/publish the workflow to enable the schedule.

## Important notes

- The exported workflow has account-specific credentials and spreadsheet identifiers removed. You must reconnect your own credentials and select your own spreadsheet after importing.
- The current column labels `Requried Skills` and `Category Level` intentionally match the exported workflow mapping. If you correct these labels in Google Sheets, update the corresponding column mappings in the Google Sheets node too.
- The workflow currently processes up to 20 jobs per execution.
- A 5-second Wait node is used to reduce the chance of Gemini rate-limit errors.
- The workflow export does not include API secrets. Never commit API keys, OAuth tokens, passwords, or private spreadsheet links.
- The workflow is exported inactive. Test it first, then activate it in your own n8n instance.
- This version does not yet include a Remove Duplicates node.

## Data source

- Remote OK public job board API: `https://remoteok.com/api`

## License

Choose a license before making the repository public. If you are unsure, you can leave the repository without a license for now.
