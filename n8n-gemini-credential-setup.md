# n8n Google Gemini (PaLM) API Credential Setup

## 🎯 Quick Setup Guide

Since you found the **Google Gemini (PaLM) API** credential option in n8n, setup is super simple!

### Step 1: Get Gemini API Key

1. **Visit**: [Google AI Studio](https://aistudio.google.com/)
2. **Sign in** with Google account
3. **Click "Get API Key"** 
4. **Create API Key** in new project
5. **Copy the key** (format: `AIzaSyA...`)

### Step 2: Configure n8n Credential

1. **Go to**: n8n → Credentials → Add Credential
2. **Select**: "Google Gemini (PaLM) API"
3. **Fill in**:
   - **API Key**: `AIzaSyA...` (your key from Step 1)
4. **Test connection** (should show green checkmark)
5. **Save credential**

### Step 3: Use in Workflow

1. **Import**: `workflow-2-gemini-free.json`
2. **Open**: "Google Gemini AI" node
3. **Select**: Your Gemini credential from dropdown
4. **Save workflow**

## ✅ Verification

Your Google Gemini AI node should show:
- **URL**: `https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent`
- **Authentication**: Google Gemini (PaLM) API credential
- **Status**: Green (no errors)

## 🧪 Test

```bash
curl -X POST https://your-n8n-instance.com/webhook/chat \
  -H "Content-Type: application/json" \
  -d '{
    "user_id": "test_123",
    "message": "Hello! Teach me basic Spanish."
  }' \
  --output test_response.mp3
```

Should return MP3 audio with Gemini-powered Spanish lesson!

## 📊 Your Free Tier Benefits

- ✅ **1,500 requests/day** FREE
- ✅ **45,000 requests/month** FREE  
- ✅ **1 million tokens/month** FREE
- ✅ **No credit card required**
- ✅ **Advanced multilingual AI**

Perfect for your language tutor MVP! 🚀
