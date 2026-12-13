# Personal Assistant Workflow (n8n)

An n8n AI Personal Assistant workflow (`Personal_Assistant_Workflow`) triggered via HTTP POST webhook that uses an AI Agent with buffer memory and integrated Google Workspace + web search tools to manage calendar events, emails, tasks, notes, and expense tracking.

## Repository Structure

```text
n8n-personal-assisstant-workflow/
│
├── workflows/
│   └── Personal_Assistant_Workflow.json
│
├── screenshots/
│   ├── workflow-overview.png      # (add your workflow overview screenshot)
│   └── workflow-execution.png     # (add your workflow execution screenshot)
│
├── README.md
└── .gitignore
```

## Workflow Architecture

- **Trigger & Response**
  - **Webhook** (`POST`): Receives requests with `body.message`.
  - **Respond to Webhook**: Returns the AI Agent's output items to the caller.
- **Core Agent & Memory**
  - **AI Agent** (powered by `OpenRouter Chat Model` using `openai/gpt-5-mini` + **Simple Memory** buffer window with `contextWindowLength: 15`).
- **Connected Tools**
  - **Web Search**: `Google search in SerpApi`
  - **Google Calendar**: `Create_Calendar_Event`, `Get_Calander_Events`, `Get_Single_Calander_Event`
  - **Gmail**: `Get_Messages_gmail`, `Get_Single_Message_gmail`, `Send_Message_gmail`
  - **Google Tasks**: `Create_Tasks`, `Get_Single_Task`, `Get_Multiple_Tasks`, `Delete_Task`
  - **Google Docs (Notes)**: `Create_Notes_File`, `Updates_Notes`, `Get_Notes`
  - **Google Sheets (Expense Tracking)** & Math: `Add_Expense`, `Get_Expenses` (`Finance_Tracking` sheet), and `Calculator`

## Prerequisites & Setup

1. Import `workflows/Personal_Assistant_Workflow.json` into your n8n instance.
2. Configure the required credentials in n8n:
   - **OpenRouter API** (`openRouterApi`)
   - **SerpApi** (`serpApi`)
   - **Google Calendar OAuth2** (`googleCalendarOAuth2Api`)
   - **Gmail OAuth2** (`gmailOAuth2`)
   - **Google Docs OAuth2** (`googleDocsOAuth2Api`)
   - **Google Tasks OAuth2** (`googleTasksOAuth2Api`)
   - **Google Sheets OAuth2** (`googleSheetsOAuth2Api`)
3. Update the Google Calendar IDs, Google Tasks list ID, and `Finance_Tracking` Google Sheet `documentId` to match your own Google Workspace resources.
4. Send a `POST` request to the Webhook URL with a JSON body such as `{ "message": "What is on my calendar today?" }`.

## Screenshots

Add `workflow-overview.png` and `workflow-execution.png` to the `screenshots/` directory to document your n8n canvas and execution runs.
