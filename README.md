# n8n-workflow-testing

## How to Set Up the Workflow

### Import the Workflow

1. Open n8n interface (usually at http://localhost:5678)
2. Click "Start from scratch" or go to Workflows
3. Click the menu (⋯) → "Import from File"
4. Select the `workflow.json` file from this repository
5. The workflow will appear in your n8n editor

### Configure the Workflow

After importing, you need to update the following:

1. **"Setup ENV" node** - insert your values:
   - `ttApiKey` - your Testomat.io token
   - `ttProjectId` - your Testomat.io project ID

2. **Create credentials:**
   - In "ChatGPT Improve TC" node - add your OpenAI API key
   - In "Claude Review" node - add your Anthropic API key
   - In "Report results" node - set up Gmail OAuth credentials

3. **"Report results" node** - change recipient email to yours

You're ready to run the workflow!
