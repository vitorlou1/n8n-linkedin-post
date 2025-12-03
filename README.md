# Technical Test Task: Multi-Agent AI Automation Workflow

This repository contains the automation workflow built to address the technical challenge for the AI Automation Developer role, as specified in the provided task document. The core objective is to automate the creation and refinement of professional LinkedIn posts using two distinct Gemini Agents with specialized personas.

## Prerequisites and Tools

The successful deployment and execution of this workflow rely on the following technology stack and prerequisites:

| Component | Technology | Purpose |
| --- | --- | --- |
| **Automation Platform** | n8n | Orchestration and execution of the multi-step process. |
| **Artificial Intelligence** | Google Gemini API | Content generation and critical review by the AI agents. |
| **Data Persistence** | Google Sheets | Structured storage of final content and operational metrics. |
| **Trigger** | Webhook | Initiates the workflow upon receiving an external HTTP GET request. |

**Prerequisites:**

1. An active account on **n8n**.

1. A valid **Google Gemini API Key** obtainable from Google AI Studio.

1. A **Google Account** with access to Google Sheets for data storage.

## Configuration and Execution Guide

To deploy and run this workflow, please follow the steps below:

### 1. Workflow Importation

Download the exported workflow file (e.g., `workflow_export.json`) and import it into n8n.

#### 1.1 File import
1. Acess n8n
2. Create a new workflow
3. Click "..." on the up right hud bar
4. Select "Import from File..."
5. Select `workflow_export.json`.


### 2. Credential Configuration

This flow requires two external credentials to be configured within your platform:

#### [Google Gemini API Key](https://www.youtube.com/watch?v=QqAV_Nr_utE)

- Create a new credential for the Gemini API.

- Insert your personal API key.

- Associate this new credential with both Gemini nodes in the workflow (Agent A and Agent B).

#### [Google Sheets Connection](https://www.youtube.com/watch?v=_UIc81uD9mE)

- Create a new Google Sheets connection (via OAuth 2.0).

- Ensure the connected Google Account has write permissions for the results spreadsheet.

- Update the Google Sheets node in the workflow with the **Spreadsheet ID** and the correct sheet name.

### 3. Workflow Activation and Trigger

The flow is initiated by an external Webhook.

- **Save and Activate** the deployed workflow.

- Obtain the **Webhook URL** from the initial Webhook node.

- In the end of, add the */"topic"*, you can use as an example:

```
ProductionWebhookURL.../The Future of AI Agents in Business
```

After you input this URL on your browser, the flow will run and after completed, the page will be redirected to the sheet.

## Multi-Agent Flow Details

The workflow meticulously implements the required scenario:

- **Agent A (The Writer):** Receives the topic and generates the initial LinkedIn post draft.

- **Agent B (The Editor):** Receives the draft and operates as a "Strict Editor," critiquing the content and providing a revised, "punchier version" based on guidelines that explicitly reject generic buzzwords.

- **Data Persistence:** The system concludes by saving the processed data, including the final post and metrics, to the Google Sheet.

## Error Handling
1. Webhook Response to null topic inputs
2. Agent A Verify for Agent A to make a double check on the generated draft.
3. Agent B Verify for Agent B to make a double check on the critique and final_post.

## 🔗 Delivery Links

Please ensure the following deliverables are accessible via the links below:

| Deliverable | Link |
| --- | --- |
| **GitHub Repository Link** (Containing this README) | [GitHub Repo](https://github.com/vitorlou1/n8n-linkedin-post.git) |
| **Workflow Export File** (JSON) | `workflow_export.json` (Located in this repository) |
| **Loom/Video Presentation Link** (3-5 mins walkthrough) | [Video](https://youtu.be/7VRaHHlS1j4) |
| **Google Sheet Link** (Execution Results - Viewable) | [GoogleSheet](https://docs.google.com/spreadsheets/d/1Y_bPGvovby-CWO0ZR5JPuB89thYBJATwKcv1lPLi4yM/edit?usp=sharing) |

