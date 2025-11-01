# Setup Guide for Upwork Job Scrapper

This guide will help you configure all required credentials for the Upwork Job Scrapper n8n workflow.

## 🔐 Required Credentials

The workflow requires the following credentials to function properly:

### 1. **RapidAPI Key** (Required)
- **Purpose**: Used to fetch job listings from Upwork via the RapidAPI service
- **Location in workflow**: HTTP Request node → Headers → `x-rapidapi-key`
- **Why removed**: The API key was removed from the workflow file for security reasons (never commit API keys to version control!)

#### How to Get Your RapidAPI Key:

1. **Sign up/Login to RapidAPI**
   - Visit [https://rapidapi.com](https://rapidapi.com)
   - Create an account or log in if you already have one

2. **Subscribe to the Upwork Jobs API**
   - Search for "Upwork Jobs API" or visit: [Upwork Jobs API](https://rapidapi.com/)
   - Subscribe to the API plan that fits your needs

3. **Get Your API Key**
   - Navigate to your RapidAPI dashboard
   - Click on "My Apps" or go to your profile
   - Your API key will be displayed under "Application" → "Security"
   - Copy the key (format: `xxxxx-xxxxx-xxxxx-xxxxx`)

#### How to Configure in n8n:

**Option 1: Using Environment Variables (Recommended)**
1. In your n8n instance, set up an environment variable:
   - Go to your n8n settings or configuration
   - Add environment variable: `RAPIDAPI_KEY`
   - Set its value to your RapidAPI key
   - The workflow is already configured to use `{{ $env.RAPIDAPI_KEY }}`

**Option 2: Direct Configuration**
1. Open the workflow in n8n
2. Click on the **HTTP Request** node
3. Navigate to **Headers** section
4. Find the `x-rapidapi-key` parameter
5. Replace `{{ $env.RAPIDAPI_KEY }}` with your actual API key (only if you can't use environment variables)

---

### 2. **OpenAI API Credentials** (Required)
- **Purpose**: Powers the AI job filtering system that analyzes job relevance
- **Location in workflow**: OpenAI Chat Model node
- **Status**: Configured via n8n credentials (you'll need to set this up)

#### How to Get Your OpenAI API Key:

1. **Sign up/Login to OpenAI**
   - Visit [https://platform.openai.com](https://platform.openai.com)
   - Create an account or log in

2. **Create an API Key**
   - Navigate to: [API Keys](https://platform.openai.com/api-keys)
   - Click "Create new secret key"
   - Give it a name (e.g., "n8n-workflow")
   - Copy the key immediately (you won't be able to see it again!)

#### How to Configure in n8n:

1. In n8n, go to **Credentials** → **Add Credential**
2. Search for and select **OpenAI**
3. Choose **OpenAI API** credential type
4. Enter your API key
5. Save the credential
6. In the workflow, click on the **OpenAI Chat Model** node
7. Select your newly created OpenAI credential from the dropdown

**Note**: The workflow uses `gpt-4o-mini` model. Make sure your OpenAI account has access to this model.

---

### 3. **Google Sheets OAuth2 Credentials** (Required)
- **Purpose**: Writes filtered job results to a Google Sheet
- **Location in workflow**: Append or update row in sheet node
- **Status**: Configured via n8n credentials (you'll need to set this up)

#### How to Get Google Sheets Access:

1. **Create/Use a Google Account**
   - You'll need a Google account with access to Google Sheets

2. **Create a Google Cloud Project** (if using OAuth2)
   - Visit [Google Cloud Console](https://console.cloud.google.com/)
   - Create a new project or select an existing one
   - Enable the **Google Sheets API**
   - Create OAuth 2.0 credentials

#### How to Configure in n8n:

1. In n8n, go to **Credentials** → **Add Credential**
2. Search for and select **Google Sheets**
3. Choose **Google Sheets OAuth2 API** credential type
4. Follow the OAuth2 authentication flow:
   - Click "Connect my account"
   - Sign in with your Google account
   - Grant permissions to access Google Sheets
5. Save the credential
6. In the workflow, click on the **Append or update row in sheet** node
7. Select your newly created Google Sheets credential
8. Update the **Document ID** field with your Google Sheet ID
   - The Sheet ID is in the URL: `https://docs.google.com/spreadsheets/d/{SHEET_ID}/edit`
   - Replace `YOUR_GOOGLE_SHEET_ID` in the workflow with your actual Sheet ID
   - Example: If your URL is `https://docs.google.com/spreadsheets/d/ABC123xyz789/edit`
   - Your Sheet ID would be: `ABC123xyz789`
9. Update the **Sheet Name** if different from "Sheet1"
   - Replace "Your Sheet Name" with your actual sheet name

---

## 📋 Workflow Configuration Checklist

- [ ] RapidAPI key configured (via environment variable or directly in node)
- [ ] OpenAI API credential created and connected to workflow
- [ ] Google Sheets OAuth2 credential created and connected to workflow
- [ ] Google Sheet created and Document ID updated in workflow
- [ ] Test the workflow execution to verify all credentials work

---

## 🛡️ Security Best Practices

1. **Never commit API keys to Git**
   - The RapidAPI key has been removed from this repository
   - Use environment variables or n8n's credential system
   - If you accidentally commit a key, rotate it immediately

2. **Use n8n Credentials System**
   - Store sensitive credentials in n8n's encrypted credential store
   - Don't hardcode credentials in workflow JSON files

3. **Rotate Keys Regularly**
   - Periodically rotate your API keys for security
   - Especially if you suspect a key has been compromised

4. **Limit API Key Permissions**
   - Only grant the minimum necessary permissions
   - Use API keys with restricted scopes when possible

---

## 🚀 Testing the Workflow

After setting up all credentials:

1. **Import the workflow** into your n8n instance
2. **Verify all nodes** have their credentials configured
3. **Click "Execute workflow"** manually to test
4. **Check the results**:
   - HTTP Request should fetch jobs successfully
   - AI Filter should analyze jobs
   - Google Sheets should receive the filtered results

---

## ❓ Troubleshooting

### RapidAPI Issues
- **Error: "Invalid API Key"**
  - Verify your API key is correct
  - Check if you've subscribed to the API
  - Ensure the key hasn't expired

### OpenAI Issues
- **Error: "Insufficient quota"**
  - Check your OpenAI account billing
  - Verify you have credits available
  - Ensure `gpt-4o-mini` model is accessible

### Google Sheets Issues
- **Error: "Permission denied"**
  - Re-authenticate your Google Sheets credential
  - Verify the Sheet ID is correct
  - Ensure the Google Sheet exists and is accessible

---

## 📝 Additional Notes

- The workflow searches for jobs with the keyword "automate" (you can change this in the HTTP Request node)
- The AI filter is configured for automation engineer jobs - you can modify the prompt in the "Job Filter" node
- The workflow saves results to a Google Sheet with columns: Title, Description, Status, Payment Type, Location, URL, Date, Score, Found, Experience

---

## 🔄 Updating Credentials

If you need to update any credentials:

1. **RapidAPI Key**: Update environment variable or directly in the HTTP Request node
2. **OpenAI**: Update the credential in n8n's credential manager
3. **Google Sheets**: Re-authenticate the OAuth2 credential in n8n

---

**Need Help?** Check the n8n documentation or open an issue in this repository.

