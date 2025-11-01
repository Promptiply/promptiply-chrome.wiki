# Setting Up API Providers

This guide explains how to configure API providers for promptiply's API Mode. If you're using WebUI Mode or Local Mode, you can skip this guide.

## Why API Mode?

API Mode provides the fastest and most reliable prompt refinements. It uses the official OpenAI or Anthropic APIs directly, giving you:
- ⚡ Lightning-fast refinements (usually under 5 seconds)
- ✅ Consistent, high-quality results
- 🎯 Access to the latest models
- 📊 Control over which model to use

## Getting API Keys

### OpenAI API Key

1. Visit [platform.openai.com](https://platform.openai.com)
2. Sign in or create an account
3. Navigate to **API Keys** in the left sidebar
4. Click **Create new secret key**
5. Give it a name (e.g., "promptiply") and click **Create**
6. **Copy the key immediately** - you won't be able to see it again!

**Important Notes**:
- OpenAI may require you to add payment information first
- You'll be charged per API call (very small amounts, typically $0.001-0.01 per refinement)
- The free tier gives you a credit to start with
- Keys are tied to your account and usage is billed monthly

### Anthropic API Key

1. Visit [console.anthropic.com](https://console.anthropic.com)
2. Sign in or create an account
3. Navigate to **API Keys** in the settings
4. Click **Create Key**
5. Give it a name (e.g., "promptiply") and copy the key

**Important Notes**:
- Anthropic may require payment setup for API access
- Usage is billed per API call
- Keys are tied to your account

## Configuring in promptiply

### Step 1: Open Settings

1. Click the promptiply icon in your browser toolbar
2. Click **Settings** (or right-click the icon and select **Options**)

### Step 2: Navigate to Providers Tab

Click on the **Providers** tab in the settings page.

### Step 3: Enter Your API Keys

#### For OpenAI:

1. Paste your OpenAI API key into the **OpenAI API Key** field
2. Select your preferred model:
   - **gpt-5-nano**: Fastest and cheapest, good quality
   - **gpt-5-mini**: Balanced speed and quality
   - **gpt-5**: Best quality, slower and more expensive
   - **Custom**: Enter your own model ID if needed
3. Click **Save Settings**

#### For Anthropic:

1. Paste your Anthropic API key into the **Anthropic API Key** field
2. Select your preferred model:
   - **Claude Haiku 4.5**: Fast and efficient
   - **Claude Sonnet 4.5**: Better quality, slightly slower
   - **Custom**: Enter your own model ID if needed
3. Click **Save Settings**

### Step 4: Select Default Provider

1. Go to the **General** tab
2. Under **Provider**, select which API to use by default:
   - **OpenAI (ChatGPT)**: Uses your OpenAI key
   - **Anthropic (Claude)**: Uses your Anthropic key
3. Click **Save Settings**

## Security and Privacy

### Where Are My Keys Stored?

- ✅ **Stored locally**: API keys are stored only on your device
- ✅ **Never transmitted**: Keys are never sent anywhere except to the API provider during refinements
- ✅ **Browser storage**: Keys use Chrome's secure local storage
- ❌ **Not synced**: Keys are NOT synced across devices for security

### Best Practices

1. **Don't share your keys**: Treat API keys like passwords
2. **Rotate regularly**: Generate new keys periodically for security
3. **Monitor usage**: Check your API provider dashboard for usage and costs
4. **Delete unused keys**: If you stop using promptiply, delete the keys from your provider account

## Using Custom Models

If you want to use a model that's not in the dropdown:

1. Select **Custom…** from the model dropdown
2. Enter the exact model ID in the text field that appears
3. For OpenAI: e.g., `gpt-4-turbo`, `gpt-3.5-turbo`
4. For Anthropic: e.g., `claude-3-opus-20240229`
5. Click **Save Settings**

**Note**: Custom models must be available in your API provider account and may have different pricing.

## Testing Your Setup

After configuring your API keys:

1. Visit **chat.openai.com** or **claude.ai**
2. Type a simple prompt like "explain quantum computing"
3. Click the **Refine** button or press `Alt+T`
4. You should see a refined version appear

If you see an error:
- Check that your API key is correct (no extra spaces)
- Verify your API account has credits/payment set up
- Check the browser console for detailed error messages
- See [Troubleshooting](Troubleshooting.md) for more help

## Cost Management

API refinements are typically very cheap, but costs can add up with heavy use:

- **OpenAI gpt-5-nano**: ~$0.001-0.002 per refinement
- **OpenAI gpt-5-mini**: ~$0.005-0.01 per refinement  
- **Anthropic Haiku**: ~$0.002-0.005 per refinement

**Tips to minimize costs**:
- Use smaller models (nano/mini) for routine refinements
- Reserve larger models for important prompts
- Monitor usage in your provider dashboard
- Set usage limits in your provider account if available

## Troubleshooting

**"API key not configured" error**:
- Make sure you've entered the key in the Providers tab
- Verify the key doesn't have extra spaces at the beginning/end
- Click **Save Settings** after entering the key

**"Invalid API key" error**:
- Verify the key is correct on your provider's website
- Check if the key was revoked or expired
- Generate a new key and update it in promptiply

**"Insufficient credits" error**:
- Add payment method to your API provider account
- Check your usage limits in the provider dashboard

For more troubleshooting help, see [Troubleshooting](Troubleshooting.md).
