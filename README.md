# Tech News Digest n8n Workflow

This n8n workflow fetches and summarizes major Big Tech news (Market Leaders, AI & Innovation, Industry & Workforce, Regulation & Policy) using a Gemini chat model and emails the digest. It can run on a schedule or be executed manually.

## Files
- workflow.json.json — exported n8n workflow (contains node wiring only; credentials must be set inside n8n)

## What the workflow does
- Triggers: Manual trigger and a daily schedule at 09:00.
- Processing: LangChain AI Agent backed by Google Gemini with a buffer memory window.
- Output: Sends the generated news summary via Gmail to the configured recipient.

## Prerequisites
- An n8n instance where you can import workflows.
- Google Gemini (PaLM) API key configured in n8n credentials.
- Gmail OAuth2 credential configured in n8n with send permission.

## Setup
1) Import the workflow
- In n8n, choose **Import from File** and select workflow.json.json (rename to workflow.json if you prefer).

2) Configure credentials in n8n
- Set the **Google Gemini (PaLM) API** credential for the `Google Gemini Chat Model` node.
- Set the **Gmail OAuth2** credential for the `Send a message` node and adjust the recipient address if needed.

3) Adjust schedule or prompt
- Edit the Schedule Trigger (defaults to 09:00 daily) or use the manual trigger for ad-hoc runs.
- Update the prompt text inside the AI Agent node if you want different categories or wording.

4) Test and activate
- Run the workflow manually to verify the email arrives.
- Activate the workflow in n8n once it looks good.

## Environment variables (optional)
If you prefer to reference env vars in credentials or expressions, copy .env.example to .env and fill the values, then load them into n8n as needed.

## Notes
- The exported file includes credential IDs but not secrets. Real secrets live in your n8n credential store; avoid committing actual keys.
- Update the recipient email in the Gmail node to your own address.
