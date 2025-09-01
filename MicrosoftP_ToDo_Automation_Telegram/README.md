# Microsoft TO DO Automation with Telegram Chatbot

An intelligent n8n workflow that transforms your Telegram chat into a powerful Microsoft TO DO task manager. This automation supports both text and voice commands, using AI to interpret your natural language requests and manage your tasks seamlessly.

## 🚀 Features

- **📱 Text Commands**: Send text messages to create, update, delete, and manage tasks and lists
- **🎤 Voice Commands**: Send voice messages that are automatically transcribed and processed
- **🤖 AI-Powered**: Uses Claude Sonnet 3.7 to understand natural language and execute appropriate actions
- **📝 Task Management**: Create, read, update, delete tasks with reminders and notes
- **📋 List Management**: Organize tasks into custom lists, rename, and delete lists
- **💾 Memory**: Maintains conversation context for more natural interactions
- **⚡ Real-time**: Instant responses via Telegram webhook

## 🏗️ Architecture Overview

The workflow consists of several key components:

1. **Telegram Trigger**: Receives messages from your Telegram bot
2. **Switch Node**: Routes text vs. voice messages
3. **Voice Processing**: Google Gemini transcribes audio to text
4. **AI Agent**: Claude Sonnet interprets requests and decides actions
5. **Microsoft TO DO Integration**: Executes CRUD operations on tasks and lists
6. **Response**: Sends confirmation messages back to Telegram

## 📋 Prerequisites

Before setting up this workflow, ensure you have:

- [n8n](https://n8n.io/) instance (cloud or self-hosted)
- [Microsoft 365](https://www.office.com/) account with TO DO access
- [Telegram Bot](https://core.telegram.org/bots) created via BotFather
- [Anthropic API](https://console.anthropic.com/) key for Claude
- [Google AI Studio](https://aistudio.google.com/) API key for Gemini (voice transcription)

## 🔧 Setup Instructions

### 1. API Keys and Credentials

#### Microsoft TO DO OAuth2 Setup
1. Go to [Azure App Registrations](https://portal.azure.com/#blade/Microsoft_AAD_RegisteredApps)
2. Create new registration:
   - Name: `n8n-todo-bot`
   - Redirect URI: `https://your-n8n-instance.com/rest/oauth2-credential/callback`
3. Note down Application (client) ID
4. Generate client secret under "Certificates & secrets"
5. Add API permissions: `Microsoft Graph` > `Tasks.ReadWrite`

#### Telegram Bot Setup
1. Message [@BotFather](https://t.me/botfather) on Telegram
2. Create new bot: `/newbot`
3. Choose name and username
4. **🔐 SECURE THE TOKEN**: Save the bot token provided securely
5. **⚠️ NEVER** commit the bot token to version control
6. Consider setting bot privacy mode with `/setprivacy`

#### Anthropic API Setup
1. Create account at [Anthropic Console](https://console.anthropic.com/)
2. Generate API key from dashboard
3. **🔐 SECURE THE KEY**: Store API key securely
4. Set up usage limits and monitoring
5. Ensure you have Claude access and sufficient credits

#### Google Gemini API Setup
1. Visit [Google AI Studio](https://aistudio.google.com/)
2. Create new project or use existing
3. Generate API key
4. **🔐 SECURE THE KEY**: Store API key securely
5. Enable necessary quotas for audio transcription
6. Set up usage monitoring and alerts

### 2. n8n Credentials Configuration

⚠️ **SECURITY NOTE**: Never commit actual API keys or credentials to version control. Use environment variables or secure credential storage.

In your n8n instance, create the following credentials:

#### Microsoft TO DO OAuth2 API
- **Name**: `Microsoft To Do account`
- **Client ID**: Your Azure app client ID
- **Client Secret**: Your Azure app secret
- **Authorization URL**: `https://login.microsoftonline.com/common/oauth2/v2.0/authorize`
- **Access Token URL**: `https://login.microsoftonline.com/common/oauth2/v2.0/token`
- **Scope**: `https://graph.microsoft.com/Tasks.ReadWrite offline_access`
- **⚠️ Note**: After creating this credential, copy the credential ID and replace `YOUR_MICROSOFT_TODO_CREDENTIAL_ID` in all workflow nodes.

#### Telegram API
- **Name**: `Telegram Bot`
- **Access Token**: Your bot token from BotFather
- **⚠️ Note**: After creating this credential, copy the credential ID and replace `YOUR_TELEGRAM_CREDENTIAL_ID` in all workflow nodes.

#### Anthropic API
- **Name**: `Anthropic account`
- **API Key**: Your Anthropic API key
- **⚠️ Note**: After creating this credential, copy the credential ID and replace `YOUR_ANTHROPIC_CREDENTIAL_ID` in the AI Agent node.

#### Google Gemini API
- **Name**: `Google Gemini`
- **API Key**: Your Google AI Studio API key
- **⚠️ Note**: After creating this credential, copy the credential ID and replace `YOUR_GOOGLE_GEMINI_CREDENTIAL_ID` in the Transcribe node.

### 3. Import and Configure Workflow

1. **Import Workflow**:
   - Copy the JSON content from `MicrosoftP_ToDo_Automation_Telegram.json`
   - In n8n, go to Workflows > Import from JSON
   - Paste the JSON and import

2. **Update Credentials**:
   - Open each node and select your configured credentials
   - Ensure all credential references match your setup

3. **Configure URLs and IDs**:
   
   **🔧 Update MCP Server URLs:**
   - In "Manage Lists MCP" and "Manage Tasks MCP" nodes:
   - Replace `YOUR_N8N_INSTANCE_URL` with your actual n8n instance URL
   - Example: `https://your-domain.com/mcp/manage-tasks-list`
   
   **📱 Set Telegram Webhook:**
   - Go to `https://api.telegram.org/bot<YOUR_BOT_TOKEN>/setWebhook`
   - Set URL to your n8n Telegram Trigger webhook URL
   - Example: `https://your-n8n-instance.com/webhook/telegram-trigger-id`
   
   **📋 Update Task List ID:**
   - In Microsoft TO DO, create a default list or note an existing list ID
   - Replace `YOUR_DEFAULT_TASK_LIST_ID` in all task-related nodes with your actual list ID
   - To get list ID: Use Microsoft Graph Explorer or the "Get many lists" node first
   - ⚠️ **IMPORTANT**: Never commit your actual list ID to version control

### 4. Test Setup

1. **Activate Workflow**: Enable the workflow in n8n
2. **Test Text**: Send "Create task: Test my setup" to your bot
3. **Test Voice**: Send a voice message saying "Show my tasks"
4. **Verify**: Check your Microsoft TO DO for the created task

## 💬 Usage Examples

### Text Commands

**Task Management:**
- `Create task: Buy groceries for dinner`
- `Add task "Call mom" to Personal list`
- `Mark task "Submit report" as complete`
- `Delete task with ID abc123`
- `Show all my tasks`
- `Update task "Meeting prep" add note "Bring presentation"`

**List Management:**
- `Create new list called "Work Projects"`
- `Rename "Personal" list to "Home Tasks"`
- `Delete "Old Projects" list`
- `Show all my lists`

**Advanced Operations:**
- `Move task "Design review" to "Work Projects" list`
- `Set reminder for "Doctor appointment" tomorrow at 2pm`
- `Show incomplete tasks from this week`

### Voice Commands

Send voice messages with the same natural language:
- 🎤 "Create a task to pick up dry cleaning"
- 🎤 "What tasks do I have for today?"
- 🎤 "Mark the grocery shopping task as done"
- 🎤 "Create a new list for vacation planning"

## 🔧 Customization Options

### AI Agent Behavior
Modify the system message in the "AI Agent" node to change how the bot responds:
- Adjust verbosity level
- Change emoji usage
- Modify confirmation style
- Add custom commands

### Default Task List
Update the hardcoded list ID in task nodes to use a different default list:
1. Get your preferred list ID from Microsoft TO DO
2. Replace in nodes: "Get many tasks", "Create a task", "Get a task", "Delete a task", "Update a task"

### Memory Settings
Adjust conversation memory in "Simple Memory" node:
- Increase/decrease buffer size
- Change session timeout
- Modify session key format

## 🛠️ Troubleshooting

### Common Issues

**Bot not responding:**
- Check webhook URL is correctly set
- Verify Telegram credentials
- Ensure workflow is activated

**Voice transcription failing:**
- Confirm Google Gemini credentials
- Check API quotas and limits
- Verify audio format compatibility

**Microsoft TO DO errors:**
- Refresh OAuth2 credentials
- Verify API permissions in Azure
- Check list ID validity

**AI agent confusion:**
- Review system message clarity
- Check input text processing
- Verify Claude API credits

### Debug Steps

1. **Check Execution History**: Review n8n execution logs for errors
2. **Test Individual Nodes**: Run nodes manually to isolate issues
3. **Verify Credentials**: Test each API connection separately
4. **Check Quotas**: Ensure all services have sufficient quotas

## 📈 Advanced Features

### Multi-user Support
To support multiple users:
1. Modify session key to include user ID
2. Add user authentication logic
3. Implement per-user list management

### Custom Integrations
Extend functionality by adding:
- Calendar integration for due dates
- Slack notifications
- Email summaries
- Priority scoring

### Workflow Optimization
- Add error handling nodes
- Implement retry logic
- Add logging for analytics
- Set up monitoring alerts

## 🚀 Deployment Tips

### Production Considerations
- Use environment variables for sensitive data
- Set up proper error notifications
- Monitor API rate limits
- Regular backup of workflow configuration

### Scaling
- Use n8n cloud for automatic scaling
- Implement queue management for high volume
- Consider webhook reliability patterns

## 📚 Additional Resources

- [n8n Documentation](https://docs.n8n.io/)
- [Microsoft Graph TO DO API](https://docs.microsoft.com/en-us/graph/api/resources/todo-overview)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [Claude API Documentation](https://docs.anthropic.com/claude/reference/)

## 🤝 Contributing

Feel free to:
- Report issues and bugs
- Suggest new features
- Submit improvements
- Share usage examples

## 🔒 Security Best Practices

**🚨 CRITICAL SECURITY REMINDERS:**

1. **Credential Management**:
   - Never commit API keys, tokens, or credential IDs to version control
   - Use environment variables for sensitive configuration
   - Regularly rotate API keys and tokens
   - Monitor credential usage for suspicious activity

2. **Access Control**:
   - Implement user authentication for multi-user setups
   - Use webhook authentication where possible
   - Limit API permissions to minimum required scope
   - Monitor and log all API calls

3. **Network Security**:
   - Use HTTPS for all webhook URLs
   - Consider IP whitelisting for webhook endpoints
   - Never expose internal n8n URLs publicly
   - Use secure connection strings

4. **Data Protection**:
   - This workflow handles personal task data - ensure compliance with privacy laws
   - Implement data retention policies
   - Consider encrypting sensitive data at rest
   - Audit data access patterns

5. **Monitoring**:
   - Set up alerts for failed authentications
   - Monitor for unusual API usage patterns
   - Log security events for audit purposes
   - Regularly review access logs

---

**⚠️ DISCLAIMER**: This workflow processes personal task data through multiple third-party APIs. Ensure your n8n instance, API credentials, and webhook endpoints are properly secured. The authors are not responsible for data breaches or security incidents resulting from improper configuration or deployment.