# n8n Personalized AI Language Tutor MVP

A two-part n8n application that acts as a personalized, conversational language tutor with memory and adaptive teaching styles.

## Overview

This project consists of two main workflows:
1. **User Onboarding Workflow**: Sets up user preferences and learning configuration
2. **Conversational Tutor Workflow**: Handles interactive learning sessions with context memory

## Features

- ✅ Personalized learning based on user preferences
- ✅ Conversation memory (last 10 messages)
- ✅ Adaptive AI mood/teaching style
- ✅ Text-to-Speech audio responses
- ✅ Persistent data storage
- ✅ RESTful webhook API

## Database Schema

### Users Table
```sql
CREATE TABLE users (
    user_id VARCHAR(255) PRIMARY KEY,
    native_language VARCHAR(100) NOT NULL,
    target_language VARCHAR(100) NOT NULL,
    topic VARCHAR(255) NOT NULL,
    ai_mood VARCHAR(50) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### Conversations Table
```sql
CREATE TABLE conversations (
    id SERIAL PRIMARY KEY,
    user_id VARCHAR(255) NOT NULL,
    message_type ENUM('user', 'ai') NOT NULL,
    message_content TEXT NOT NULL,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    INDEX idx_user_timestamp (user_id, timestamp)
);
```

## Workflow 1: User Onboarding

**Endpoint**: `POST /webhook/onboard`

**Payload**:
```json
{
    "user_id": "unique_user_identifier",
    "native_language": "English",
    "target_language": "Spanish",
    "topic": "Travel vocabulary",
    "ai_mood": "friendly"
}
```

**Response**:
```json
{
    "success": true,
    "message": "User preferences saved successfully",
    "user_id": "unique_user_identifier"
}
```

## Workflow 2: Conversational Tutor

**Endpoint**: `POST /webhook/chat`

**Payload**:
```json
{
    "user_id": "unique_user_identifier",
    "message": "Hello, I want to learn about ordering food in Spanish"
}
```

**Response**:
- **Content-Type**: `audio/mpeg`
- **Body**: Audio file (MP3) of the AI tutor's response

## Setup Instructions

1. Import the workflow JSON files into your n8n instance
2. Configure database credentials (Supabase/Airtable/Google Sheets)
3. Set up OpenAI API credentials for AI responses
4. Configure Text-to-Speech service (ElevenLabs/Google TTS/AWS Polly)
5. Activate both workflows
6. Test with the provided example payloads

## API Usage Examples

### 1. Onboard a new user:
```bash
curl -X POST https://your-n8n-instance.com/webhook/onboard \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "john_doe_123",
    "native_language": "English",
    "target_language": "French",
    "topic": "Business conversations",
    "ai_mood": "professional"
  }'
```

### 2. Start a conversation:
```bash
curl -X POST https://your-n8n-instance.com/webhook/chat \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "john_doe_123",
    "message": "How do I introduce myself in a business meeting?"
  }' \
  --output response.mp3
```

## Technology Stack

- **n8n**: Workflow automation platform
- **Database**: Supabase (recommended) / Airtable / Google Sheets
- **AI**: Google Gemini API - **FREE**
- **TTS**: Google Translate TTS - **FREE**
- **Webhooks**: n8n native webhook nodes

### 🆓 Free APIs Used
- **Google Gemini API**: 45,000 requests/month FREE
- **Google Translate TTS**: Unlimited free usage
- **Supabase Database**: Free tier with 2 databases
- **Total Cost**: $0/month 🎉

## License

MIT License - Feel free to use and modify for your projects.
