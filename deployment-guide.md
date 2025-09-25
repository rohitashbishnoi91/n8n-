# n8n Language Tutor Deployment Guide

## Prerequisites

Before deploying the language tutor workflows, ensure you have:

1. **n8n Instance**: Cloud (n8n.cloud) or self-hosted n8n instance
2. **Google Account**: For Gemini API access
3. **Supabase Account**: For database (free tier)
4. **Domain/URL**: Public URL for webhook endpoints

### Free APIs Used:
- **AI Model**: Google Gemini API (45,000 requests/month FREE)
- **Text-to-Speech**: Google Translate TTS (unlimited FREE)
- **Database**: Supabase PostgreSQL (free tier)

## Step 1: Database Setup (Supabase)

### 1.1 Create Supabase Project
1. Go to [supabase.com](https://supabase.com) and create new project
2. Note your project URL and API keys

### 1.2 Create Database Tables
Run these SQL commands in Supabase SQL Editor:

```sql
-- Users table for storing learning preferences
CREATE TABLE users (
    user_id VARCHAR(255) PRIMARY KEY,
    native_language VARCHAR(100) NOT NULL,
    target_language VARCHAR(100) NOT NULL,
    topic VARCHAR(255) NOT NULL,
    ai_mood VARCHAR(50) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Conversations table for chat history
CREATE TABLE conversations (
    id SERIAL PRIMARY KEY,
    user_id VARCHAR(255) NOT NULL,
    message_type VARCHAR(10) CHECK (message_type IN ('user', 'ai')) NOT NULL,
    message_content TEXT NOT NULL,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);

-- Index for faster queries
CREATE INDEX idx_user_timestamp ON conversations(user_id, timestamp);
CREATE INDEX idx_user_id ON conversations(user_id);
```

### 1.3 Configure Row Level Security (Optional but Recommended)
```sql
-- Enable RLS
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
ALTER TABLE conversations ENABLE ROW LEVEL SECURITY;

-- Create policies for API access
CREATE POLICY "API access for users" ON users FOR ALL USING (true);
CREATE POLICY "API access for conversations" ON conversations FOR ALL USING (true);
```

## Step 2: n8n Workflow Import

### 2.1 Import Workflows
1. Open your n8n instance
2. Go to **Workflows** → **Import from File**
3. Import `workflow-1-user-onboarding.json`
4. Import `workflow-2-conversational-tutor.json`

### 2.2 Configure Credentials

#### Supabase Credentials
1. Go to **Credentials** → **Create New**
2. Select **Supabase**
3. Add your Supabase:
   - **Host**: `your-project.supabase.co`
   - **Database**: `postgres`
   - **Port**: `5432`
   - **User**: `postgres`
   - **Password**: Your database password
   - **Service Role Key**: Your service role API key

#### Google Gemini API Credentials  
1. Go to **Credentials** → **Create New**
2. Select **Google Gemini (PaLM) API**
3. Add your Gemini API key:
   - Get free key from [Google AI Studio](https://aistudio.google.com/)
   - Click "Get API Key" → Create in new project
   - Copy the key (starts with `AIza...`)

## Step 3: Workflow Configuration

### 3.1 Configure Webhook URLs
1. In each workflow, click the webhook node
2. Note the generated webhook URLs:
   - Onboarding: `https://your-n8n-instance.com/webhook/onboard`
   - Chat: `https://your-n8n-instance.com/webhook/chat`

### 3.2 Test Database Connections
1. Activate both workflows
2. Use **Test** mode to verify database connections
3. Check that Supabase nodes can connect successfully

## Step 4: Testing the Deployment

### 4.1 Test User Onboarding
```bash
curl -X POST https://your-n8n-instance.com/webhook/onboard \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "test_user_001",
    "native_language": "English",
    "target_language": "Spanish",
    "topic": "Travel conversations",
    "ai_mood": "friendly"
  }'
```

Expected response:
```json
{
  "success": true,
  "message": "User preferences saved successfully",
  "user_id": "test_user_001"
}
```

### 4.2 Test Chat Functionality
```bash
curl -X POST https://your-n8n-instance.com/webhook/chat \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "test_user_001", 
    "message": "Hello! Can you teach me basic Spanish greetings?"
  }' \
  --output response.mp3
```

Expected result: MP3 audio file with Spanish lesson

### 4.3 Verify Database Storage
Check Supabase tables to confirm:
1. User preferences saved in `users` table
2. Conversation history in `conversations` table

## Step 5: Production Considerations

### 5.1 Security
- [ ] Enable webhook authentication if needed
- [ ] Set up API rate limiting
- [ ] Configure CORS headers for web integration
- [ ] Use environment variables for sensitive data

### 5.2 Monitoring
- [ ] Set up n8n execution logging
- [ ] Monitor database performance
- [ ] Track OpenAI API usage and costs
- [ ] Set up error alerting

### 5.3 Scaling
- [ ] Consider database connection pooling
- [ ] Monitor workflow execution times
- [ ] Set up caching for frequent user data
- [ ] Consider CDN for audio file delivery

## Step 6: Integration Options

### 6.1 Web Application
```javascript
// Frontend integration example
async function onboardUser(userData) {
  const response = await fetch('https://your-n8n-instance.com/webhook/onboard', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(userData)
  });
  return response.json();
}

async function chatWithTutor(userId, message) {
  const response = await fetch('https://your-n8n-instance.com/webhook/chat', {
    method: 'POST', 
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ user_id: userId, message })
  });
  return response.blob(); // Audio file
}
```

### 6.2 Mobile App Integration
Use the same REST API endpoints with appropriate HTTP clients for iOS/Android.

### 6.3 Chatbot Integration
Integrate with platforms like:
- Discord
- Slack  
- Telegram
- WhatsApp Business API

## Troubleshooting

### Common Issues

1. **Database Connection Errors**
   - Verify Supabase credentials
   - Check network connectivity
   - Confirm table permissions

2. **OpenAI API Errors**
   - Verify API key validity
   - Check account usage limits
   - Confirm model availability

3. **Webhook Not Responding**
   - Check workflow activation status
   - Verify webhook URL format
   - Test with n8n test mode

4. **Audio Generation Issues**
   - Verify TTS service limits
   - Check audio format compatibility
   - Monitor API response times

### Logs and Debugging
- Check n8n execution logs
- Monitor Supabase logs
- Review OpenAI API usage dashboard
- Test individual nodes in isolation

## Support and Maintenance

- **Documentation**: Keep this guide updated with any changes
- **Backups**: Regular database backups via Supabase
- **Updates**: Monitor n8n and dependency updates
- **Performance**: Regular monitoring of response times and costs

## Public Workflow Links

Once deployed, your public workflow URLs will be:

1. **User Onboarding**: `https://your-n8n-instance.com/webhook/onboard`
2. **Conversational Tutor**: `https://your-n8n-instance.com/webhook/chat`

Replace `your-n8n-instance.com` with your actual n8n instance URL.
