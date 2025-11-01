# Understanding Modes

promptiply offers three different modes for refining prompts, each with its own advantages and use cases. This guide will help you choose the right mode for your needs.

## Overview

| Feature | API Mode | WebUI Mode | Local Mode |
|---------|----------|------------|------------|
| **Speed** | ⚡ Very Fast | 🐌 Slow | 🚀 Fast (after setup) |
| **Reliability** | ✅ Very High | ⚠️ Medium | ✅ High |
| **Privacy** | 🔒 Good | 🔒 Good | 🔒 Excellent |
| **API Keys Required** | ✅ Yes | ❌ No | ❌ No |
| **Internet Required** | ✅ Yes | ✅ Yes | ❌ No (after setup) |
| **WebGPU Required** | ❌ No | ❌ No | ✅ Yes |
| **Initial Setup** | 🟢 Easy | 🟢 Easy | 🟡 Moderate |
| **Cost** | 💰 Pay per use | ❌ Free | ❌ Free |

## API Mode

**Best for**: Most users who want fast, reliable refinements

API Mode uses the official OpenAI or Anthropic APIs to refine your prompts. This is the fastest and most reliable option.

### Advantages

- ⚡ **Fastest**: Refinements complete in seconds
- ✅ **Most Reliable**: Uses official APIs with error handling
- 🎯 **Best Quality**: Direct access to the latest models
- 🔄 **Consistent**: Same experience every time
- 📊 **Model Selection**: Choose from available models (gpt-5-nano, Claude Haiku, etc.)

### Requirements

- API keys from OpenAI or Anthropic
- Active internet connection
- Small cost per refinement (varies by model)

### How It Works

When you click Refine, promptiply:
1. Sends your prompt to the selected API (OpenAI or Anthropic)
2. Includes your active profile settings (if any)
3. Receives the refined prompt in seconds
4. Displays it for you to review

### Setup

1. Get your API key:
   - **OpenAI**: [platform.openai.com/api-keys](https://platform.openai.com/api-keys)
   - **Anthropic**: [console.anthropic.com](https://console.anthropic.com/)
2. Enter the key in the **Providers** tab in Settings
3. Select your preferred model
4. Save settings

**Note**: API keys are stored locally and never shared with anyone except the API provider during refinements.

## WebUI Mode

**Best for**: Users who don't want to use API keys or prefer the free provider interfaces

WebUI Mode automates the refinement process by using ChatGPT or Claude's web interface directly. It opens a temporary background tab, sends your prompt, reads the response, and closes the tab automatically.

### Advantages

- ❌ **No API Keys**: Works with your existing ChatGPT/Claude account
- 💰 **Free**: Uses the provider's free tier
- 🔄 **Flexible**: Can work on either ChatGPT or Claude depending on which site you're on

### Limitations

- 🐌 **Slower**: Takes 10-30 seconds (depends on response time)
- ⚠️ **Less Reliable**: May fail if the website's structure changes
- 🖱️ **Requires Account**: You must be logged into the provider's website
- 📱 **Automation**: Works by automating the website, which can occasionally fail

### How It Works

When you click Refine, promptiply:
1. Creates a temporary background tab to the provider's website (ChatGPT or Claude)
2. Automatically types your prompt and refinement instruction
3. Clicks send and waits for the response
4. Extracts the refined prompt from the response
5. Closes the temporary tab
6. Shows you the refined prompt

### Setup

1. Make sure you're logged into **chat.openai.com** or **claude.ai** in your browser
2. Select **WebUI** mode in Settings
3. No API keys needed!

**Note**: The mode uses whichever provider's website you're currently visiting. If you're on ChatGPT, it uses ChatGPT's WebUI. If you're on Claude, it uses Claude's WebUI.

## Local Mode

**Best for**: Users who prioritize privacy and want completely offline refinement

Local Mode runs an AI model entirely in your browser using WebGPU. The model (Llama 3.1 8B Instruct) is downloaded once (~5GB) and then cached locally. After the initial download, refinements work completely offline with zero data leaving your device.

### Advantages

- 🔒 **Complete Privacy**: Nothing leaves your device
- 🚫 **No Internet Required**: Works offline after initial setup
- 💰 **No Cost**: Free to use
- ⚡ **Fast**: Quick refinements after model loads
- 🔐 **Secure**: Your prompts never touch external servers

### Requirements

- **WebGPU Support**: Chrome/Edge 113+ or compatible browser
- **Sufficient RAM**: ~8GB recommended for smooth operation
- **Initial Download**: ~5GB model download (one-time, takes 5-15 minutes depending on connection)
- **Storage**: ~5GB for model cache

### How It Works

When you click Refine, promptiply:
1. Loads the Llama 3.1 model in an offscreen document (if not already loaded)
2. Runs inference locally using WebGPU
3. Refines your prompt completely offline
4. Shows you the result

**First Time Setup**:
1. Select **Local** mode in Settings
2. Click Refine on your first prompt
3. A progress bar will show the model download (~5GB)
4. Wait for download to complete (5-15 minutes)
5. Model is cached locally - future refinements are instant!

### Setup

1. Ensure you're using Chrome/Edge 113+ (or compatible browser)
2. Select **Local (Llama 3 via web-llm)** mode in Settings
3. On first use, the model will download automatically with a progress indicator
4. After download, refinements work instantly and offline

**Note**: The model download happens automatically on first use. You'll see a progress bar indicating download status. The model is cached in your browser's storage, so you only download it once.

## Choosing the Right Mode

**Choose API Mode if:**
- You want the fastest, most reliable experience
- You don't mind paying a small amount per refinement
- You have API keys available

**Choose WebUI Mode if:**
- You don't want to use API keys
- You prefer using the free provider interfaces
- You're okay with slower but free refinements

**Choose Local Mode if:**
- Privacy is your top priority
- You want to work offline
- You don't mind the initial setup time
- Your browser supports WebGPU

## Switching Modes

You can switch between modes at any time:

1. Open promptiply Settings
2. Go to the **General** tab
3. Select a different mode from the dropdown
4. The change takes effect immediately

**Note**: Switching modes doesn't delete your settings. You can switch back and forth as needed.
