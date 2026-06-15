# Vehicle Intake Assistant - Declarative Agent

A Microsoft 365 Copilot declarative agent that automates vehicle report processing and inventory management using SharePoint and Azure Functions.

## Overview

The **Vehicle Intake Assistant** is an AI-powered agent that helps you:

- Process vehicle report PDFs from a SharePoint document library
- Extract vehicle details (make, model, year, VIN, odometer, price, and images)
- Record vehicles in a SharePoint list
- Query your recorded vehicle inventory by VIN or list all vehicles

This agent runs as a **Declarative Agent** in Microsoft 365 Copilot and can be accessed from Teams, Outlook, or the Microsoft 365 app.

---

## Features

✅ **Automated PDF Processing** — Process single or batch vehicle reports from SharePoint  
✅ **Data Extraction** — Automatically extract vehicle details and images from PDFs  
✅ **SharePoint Integration** — Store extracted data directly in a SharePoint list  
✅ **Inventory Query** — Search and browse recorded vehicles by VIN or list all  
✅ **API Key Authentication** — Secure calls to Azure Functions using registered API keys  
✅ **Error Handling** — Clear, user-friendly error messages without exposing secrets

---

## Architecture & Data Flow

```mermaid
graph TD
    A["User prompt<br/>Process reports in library"] -->|Natural language| B["M365 Copilot Agent<br/>Agent Toolkit · declarative agent + plugin"]

    B -->|List & fetch PDFs| C["SharePoint Doc Library<br/>Graph API"]
    B -->|HTTP trigger| D["Azure Function Python<br/>Plugin endpoint"]

    C -->|PDF files| E["PDF Processor<br/>pdfplumber + PyMuPDF<br/>Extract text · parse fields · extract header image · normalize data"]
    D -->|Receives request| E

    E -->|VehicleRecord| F["VehicleRecord<br/>Title, Make, VIN, Odometer, Price"]
    E -->|Header image| G["Header Image<br/>PyMuPDF · top 15% crop"]
    E -->|Source PDF| H["Source PDF<br/>Base64 · list attachment"]

    F -->|Create/patch item| I["SharePoint List Vehicles<br/>Graph API · VehicleImage column · PDF attachment"]
    G -->|Upload image| I
    H -->|Attach PDF| I
```

**Flow Steps:**

1. User asks agent to process reports (natural language)
2. Agent calls Azure Function via plugin endpoint (with API key authentication)
3. Function lists PDFs from SharePoint Doc Library via Graph API
4. PDF Processor extracts vehicle details, header image, and source PDF
5. Results written back to SharePoint List via Graph API:
   - Vehicle record (make, model, VIN, odometer, price)
   - Header image (top 15% of first page)
   - Source PDF as attachment
6. SharePoint list updated, source PDFs marked "Completed"

---

### For Deployment

- **SharePoint site** with:
  - A document library for storing vehicle report PDFs
  - A list for recording vehicle inventory
- **Azure Function App** configured to process vehicle PDFs
- **Proper permissions** to read/write SharePoint lists and documents

---

## Quick Start

### 1. **Open the Project**

Clone or open this project in VS Code with the Microsoft 365 Agents Toolkit extension enabled.

### 2. **Sign In to Microsoft 365**

1. Click the **Microsoft 365 Agents Toolkit** icon in the VS Code sidebar
2. Select **Account** and sign in with your development tenant credentials
3. Ensure your account has **Microsoft 365 Copilot license**

### 3. **Local Testing (Recommended)**

#### Using Agents Playground (Fastest)

1. Select **Preview Local in Copilot (Edge)** or **Preview Local in Copilot (Chrome)** from the launch dropdown
2. The agent opens in Agents Playground — no tunnel or Teams setup needed
3. Try conversation starters like:
   - "Process all the new vehicle PDFs waiting in SharePoint."
   - "Show me the vehicles we've recorded so far."
   - "Find the vehicle with VIN 1HGCM82633A004352."

#### Using Teams Local Debug

1. Select **Start Agent Locally** from the launch configuration dropdown
2. The toolkit runs:
   - `Validate prerequisites` (checks Copilot access)
   - `Create resources` (provisions Teams app locally)
3. Once complete, Teams opens with your agent ready to test

### 4. **Deploy to Cloud (Production)**

1. Run **Provision** in the Microsoft 365 Agents Toolkit panel
2. Run **Publish** to deploy the agent to your tenant
3. Share the agent link with end users

---

## Project Structure

```
vehilce-agent-demo/
├── README_AGENT.md              # This file
├── README.md                     # Template documentation
├── m365agents.yml               # Team Toolkit config (production)
├── m365agents.local.yml         # Team Toolkit config (local debug)
├── appPackage/
│   ├── declarativeAgent.json    # Agent definition, instructions, capabilities
│   ├── manifest.json            # Teams app manifest
│   ├── instruction.txt          # Agent behavior rules
│   ├── ai-plugin.json           # AI plugin definition (API spec reference)
│   ├── vehiclePlugin.json       # Vehicle processing plugin definition
│   ├── apiSpecificationFile/
│   │   ├── openapi.yaml         # OpenAPI spec (functions, endpoints)
│   │   └── openapi.yaml.original # Backup
│   └── adaptiveCards/           # Response formatting templates
│       ├── listVehicles.json
│       ├── processNewVehiclePdfs.json
│       └── processVehicleDocument.json
├── env/
│   ├── .env.dev                 # Production environment variables
│   ├── .env.dev.user            # User-specific dev overrides (secret)
│   └── .env.local               # Local debug environment variables
└── evals/
    └── prompts.json             # Agent evaluation test cases
```

---

## Configuration

### Environment Variables

Stored in `env/.env.dev` (production) and `env/.env.local` (local debug):

| Variable                      | Meaning                            | Set By                         |
| ----------------------------- | ---------------------------------- | ------------------------------ |
| `TEAMSFX_ENV`                 | Environment (dev, local, prod)     | Toolkit                        |
| `TEAMS_APP_ID`                | Unique app ID                      | Toolkit (auto-provisioned)     |
| `TEAMS_APP_TENANT_ID`         | Microsoft 365 tenant               | Toolkit (auto-detected)        |
| `AGENT_SCOPE`                 | Deployment scope (personal/shared) | `.env.dev` (set to `personal`) |
| `FUNCTIONKEY_REGISTRATION_ID` | API key secret ID                  | Toolkit (auto-registered)      |
| `AZURE_AI_OPENAI_ENDPOINT`    | (Optional) For evals               | User-provided                  |
| `AZURE_AI_API_KEY`            | (Optional) For evals               | User-provided                  |

### API Key Registration

The agent uses **API Key authentication** to call Azure Functions:

**Where it's registered:**

- `m365agents.yml` (line 16-25): `apiKey/register` action
- `m365agents.local.yml` (line 16-22): Same for local debug

**How it works:**

1. During provisioning, the toolkit creates an API key secret
2. The secret ID is stored as `FUNCTIONKEY_REGISTRATION_ID`
3. OpenAPI spec references this key via `x-functions-key` header (see `appPackage/apiSpecificationFile/openapi.yaml`)
4. Plugin runtime uses `${{FUNCTIONKEY_REGISTRATION_ID}}` to inject the key on every call

**To update the key:**

- Regenerate in Azure Function App → Settings → Function keys
- Re-provision with `m365agents.yml` to register the new key

---

## Agent Capabilities

### 1. **Process New Vehicle PDFs**

**Action:** `processNewVehiclePdfs`

Processes all vehicle report PDFs marked as "New" in the SharePoint document library.

**What it does:**

- Finds all PDFs with status = "New"
- Extracts: make, model, year, VIN, odometer reading, price, and vehicle image
- Creates a row in the SharePoint vehicle list for each vehicle
- Marks source PDFs as "Completed"
- Returns a summary of processed vehicles and any errors

**Conversation examples:**

- "Process all new vehicle PDFs"
- "Import the pending vehicle reports"
- "Ingest the vehicle documents waiting in SharePoint"

---

### 2. **Process Single Vehicle Document**

**Action:** `processVehicleDocument`

Processes one specific vehicle report PDF by its SharePoint item ID.

**What it does:**

- Takes the SharePoint item ID as input
- Extracts vehicle details from that one PDF
- Creates a row in the vehicle list
- Returns the extracted details

**Conversation examples:**

- "Process the vehicle PDF with item id 42"
- "Extract details from document 105"

---

### 3. **List Vehicles**

**Action:** `listVehicles`

Returns all recorded vehicles or filters by VIN.

**What it does:**

- Returns all vehicles from the SharePoint list
- Optionally filters to a single VIN if provided
- Includes make, model, year, VIN, odometer reading, and price

**Conversation examples:**

- "Show me all vehicles we've recorded"
- "Find the vehicle with VIN 1HGCM82633A004352"
- "List the inventory"

---

## Authentication Setup

### Step 1: Ensure API Key is Registered

Your API key is already configured to register during provisioning. To verify:

```bash
# Check if FUNCTIONKEY_REGISTRATION_ID exists
cat env/.env.dev | grep FUNCTIONKEY_REGISTRATION_ID
```

You should see:

```
FUNCTIONKEY_REGISTRATION_ID=<some-uuid>
```

### Step 2: Create or Retrieve Your Azure Function Key

1. Go to **Azure Portal** → Your **Function App**
2. Navigate to **Settings** → **Function keys** (left sidebar)
3. Click **+ New Function Key** or copy an existing key
4. The key is the value you'll use in the Authorization header

### Step 3: Configure the OpenAPI Spec

The OpenAPI spec (`appPackage/apiSpecificationFile/openapi.yaml`) defines how the key is passed:

```yaml
components:
  securitySchemes:
    functionKey:
      type: apiKey
      name: x-functions-key # Header name
      in: header # Passed in HTTP header
```

Every API call includes: `x-functions-key: <your-function-key>`

### Step 4: Re-Provision (If Needed)

If you change the Azure Function key:

1. Regenerate the key in Azure Portal
2. Run **Provision** in the toolkit
3. The toolkit updates `FUNCTIONKEY_REGISTRATION_ID` automatically

---

## Scope Setting (Personal vs. Shared)

The agent is configured for **personal scope** (set in `env/.env.dev`):

```
AGENT_SCOPE=personal
```

- **Personal** — Available only to you (recommended for development)
- **Shared** — Available to your entire organization (requires tenant permission)

To change to shared scope:

1. Update `env/.env.dev` to `AGENT_SCOPE=shared`
2. Re-provision (the toolkit attempts `teamsApp/extendToM365`)
3. Work with your tenant admin to grant permissions if needed

---

## Troubleshooting

### Issue: "Missing environment variables 'FUNCTIONKEY_REGISTRATION_ID'"

**Cause:** The API key registration failed or env var is missing.

**Fix:**

1. Delete `env/.env.dev.user` (it may have stale values)
2. Run **Provision** again
3. Verify `FUNCTIONKEY_REGISTRATION_ID` appears in `env/.env.dev`

### Issue: "The file or directory is not found: vehiclePlugin.json"

**Cause:** Project structure is incomplete.

**Fix:**

1. Ensure all files in `appPackage/` exist
2. Run `npm install` to restore dependencies
3. Re-run Provision

### Issue: "Deployment blocked: Advanced declarative agent can't be deployed as 'shared' scope"

**Cause:** Your tenant doesn't allow shared declarative agent deployment.

**Fix:**

1. Use `AGENT_SCOPE=personal` (already set)
2. Or contact your M365 tenant admin to enable shared scope
3. Re-provision and test locally first

### Issue: "401 Unauthorized" when calling Azure Function

**Cause:** API key is missing or invalid.

**Fix:**

1. Verify the function key exists in Azure Portal → Function App → Function keys
2. Re-run Provision to register the latest key
3. Check that `x-functions-key` header is being sent (see OpenAPI spec)

### Issue: SharePoint Connection Errors

**Cause:** SharePoint site URL is incorrect or permissions are missing.

**Fix:**

1. Verify the SharePoint site URL in `appPackage/declarativeAgent.json` (under `capabilities`)
2. Ensure you have Read/Write permissions to the document library and list
3. Test the SharePoint connection manually in Teams

---

## Running Agent Evaluations

The project includes a sample evaluation dataset (`evals/prompts.json`) for testing agent quality.

### Prerequisites

1. Install the evaluation CLI:

   ```bash
   npm install -g @microsoft/m365-copilot-eval
   ```

2. Set environment variables for Azure OpenAI:

   ```bash
   export AZURE_AI_OPENAI_ENDPOINT=<your-endpoint>
   export AZURE_AI_API_KEY=<your-key>
   export AZURE_AI_API_VERSION=2024-08-01-preview
   export AZURE_AI_MODEL_NAME=<model-name>
   ```

3. Provision the project first:
   ```bash
   # In the toolkit, select "Provision"
   ```

### Run Evaluations

```bash
# Evaluate with default dataset
runevals

# Evaluate against dev environment
runevals --env dev
```

Results are saved with AI-based scoring and rich reporting.

---

## API Specification

The OpenAPI spec defines three main endpoints:

**File:** `appPackage/apiSpecificationFile/openapi.yaml`

| Endpoint                      | Method | Description                      |
| ----------------------------- | ------ | -------------------------------- |
| `/api/processNewVehiclePdfs`  | POST   | Process all "New" PDFs           |
| `/api/processVehicleDocument` | POST   | Process one PDF by item ID       |
| `/api/listVehicles`           | GET    | List vehicles, optionally by VIN |

Each request includes the API key header:

```
x-functions-key: <FUNCTIONKEY_REGISTRATION_ID>
```

---

## Conversation Starters

Users see these suggested prompts when they open the agent:

- 📋 **"Process all the new vehicle PDFs waiting in SharePoint."** — Batch process queue
- 📊 **"Show me the vehicles we've recorded so far."** — Browse inventory
- 🔍 **"Find the vehicle with VIN 1HGCM82633A004352."** — VIN lookup

---

## Best Practices

✅ **Do:**

- Ask the agent to confirm before processing the entire queue (batch operations)
- Use VIN lookups for precise inventory queries
- Check SharePoint lists are properly configured before calling actions
- Test locally in Agents Playground before deploying

❌ **Don't:**

- Share or expose API keys or secrets
- Hardcode function keys in code (use env vars and Toolkit registration)
- Change scope to "shared" without tenant admin approval
- Assume missing fields are errors (the agent handles missing data gracefully)

---

## Support & Resources

📚 **Documentation:**

- [Declarative Agents for Microsoft 365](https://aka.ms/teams-toolkit-declarative-agent)
- [Microsoft 365 Agents Toolkit Guide](https://aka.ms/teamsfx-v5.0-guide)
- [Teams Toolkit V5 Overview](https://github.com/OfficeDev/TeamsFx/wiki/Teams-Toolkit-Visual-Studio-Code-v5-Guide#overview)

🐛 **Debugging:**

- Enable verbose logging in VS Code settings
- Check extension logs: Help → Logs → Teams Toolkit
- Use Agents Playground for quick testing (no Teams setup needed)

🔐 **Security:**

- Never commit `.env.dev.user` or function keys to git
- Use `.gitignore` to exclude secret files
- Rotate API keys regularly

---

## License

This project is provided as-is under your organization's license agreement.

---

**Last Updated:** June 2026  
**Agent Version:** 1.0.0  
**Toolkit Version:** v5.0.0+
