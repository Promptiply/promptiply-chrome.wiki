# Getting Started

This guide will help you install and set up promptiply for the first time.

## Installation

promptiply is a Chrome extension (also works in Chromium-based browsers like Edge, Brave, etc.).

### Installing from Source

If you have the extension source code:

1. Open Chrome and navigate to `chrome://extensions/`
2. Enable **Developer Mode** (toggle in top-right corner)
3. Click **Load Unpacked**
4. Select the `extension` folder from the promptiply project
5. The extension should now appear in your extensions list

## Initial Setup

### Step 1: Open Settings

Click the promptiply icon in your browser toolbar (usually near the address bar) to open the popup, then click **Settings** to open the full options page.

Alternatively, right-click the promptiply icon and select **Options**.

### Step 2: Choose Your Refinement Mode

In the **General** tab, select your preferred **Refinement Mode**:

- **API Mode**: Best performance and reliability. Requires API keys but is the fastest option.
- **WebUI Mode**: No API keys needed, uses the provider's website. Slower and may require manual interaction.
- **Local Mode**: Completely private, runs in your browser. First-time setup requires downloading ~5GB model.

For most users, we recommend starting with **API Mode**. See [Understanding Modes](Understanding-Modes.md) for detailed comparisons.

### Step 3: Configure API Keys (API Mode)

If you chose API Mode:

1. Go to the **Providers** tab
2. Enter your **OpenAI API Key** or **Anthropic API Key**
   - **OpenAI**: Get your key from [platform.openai.com/api-keys](https://platform.openai.com/api-keys)
   - **Anthropic**: Get your key from [console.anthropic.com](https://console.anthropic.com/)
3. Select your preferred model (or enter a custom model ID)
4. Click **Save Settings**

**Important**: Your API keys are stored locally on your device only. They never leave your computer.

### Step 4: Set Your Keyboard Shortcut (Optional)

In the **General** tab, you can customize the keyboard shortcut for triggering refinements:

1. Click **Change** next to the current hotkey
2. Press your desired key combination
3. Press **Escape** to cancel if needed
4. Click **Save Settings**

Default shortcuts:
- **Windows/Linux**: `Alt+T`
- **Mac**: `Ctrl+T`

### Step 5: Create a Profile (Optional but Recommended)

Profiles let you customize how promptiply refines your prompts. For example:
- **Technical Writer**: Concise, professional, technical terminology
- **Creative Writer**: Expressive, detailed, storytelling-focused
- **Educator**: Clear explanations, step-by-step format

See [Creating and Using Profiles](Creating-and-Using-Profiles.md) for detailed instructions.

## First Use

1. Visit **chat.openai.com** or **claude.ai**
2. Start typing a prompt in the chat input
3. Click the **Refine** button that appears next to the input, or press your keyboard shortcut
4. Review the refined version in the popup overlay
5. Click **Apply** to replace your original prompt, or **Cancel** to keep the original

## Next Steps

- Learn about the different modes in [Understanding Modes](Understanding-Modes.md)
- Set up API providers in [Setting Up API Providers](Setting-Up-API-Providers.md)
- Create custom profiles in [Creating and Using Profiles](Creating-and-Using-Profiles.md)
- Master all features in [How to Use promptiply](How-to-Use-promptiply.md)
