# How to Use promptiply

This guide covers all the ways to use promptiply for refining your prompts on ChatGPT and Claude.

## Basic Usage

### Step 1: Visit ChatGPT or Claude

Navigate to:
- [chat.openai.com](https://chat.openai.com)
- [chatgpt.com](https://chatgpt.com)
- [claude.ai](https://claude.ai)

### Step 2: Start Typing Your Prompt

Type your prompt in the chat input box as usual. You don't need to finish or polish it - that's what promptiply does!

Example prompt (before refining):
```
i want to learn python but dont know where to start can u help
```

### Step 3: Refine Your Prompt

You have three ways to trigger refinement:

#### Option A: Click the Refine Button

A **Refine** button appears near your input field. Simply click it.

#### Option B: Use Keyboard Shortcut

Press your keyboard shortcut (default: **Alt+T** on Windows/Linux, **Ctrl+T** on Mac).

The shortcut can be customized in Settings → General → Refine Hotkey.

#### Option C: Use the Popup

1. Click the promptiply icon in your browser toolbar
2. Click **Refine Now**

### Step 4: Review the Refined Prompt

A popup overlay appears showing:
- Your **original prompt** (not shown, but it's what was refined)
- The **refined version** in an editable text area

Take a moment to review:
- ✅ Does it preserve your intent?
- ✅ Is it clearer and more effective?
- ✅ Does it match your desired style (if using a profile)?

You can even **edit the refined version** directly in the text area before applying.

### Step 5: Apply or Cancel

- **Apply**: Click **Apply** to replace your original prompt with the refined version
- **Cancel**: Click **Cancel** to keep your original prompt unchanged

After clicking Apply, you can send the refined prompt to ChatGPT or Claude as normal.

## Example Workflow

Here's a complete example:

### Original Prompt:
```
make me a recipe for chocolate cake
```

### After Refining:
```
Create a detailed recipe for a rich, moist chocolate cake including:
- A complete list of ingredients with exact measurements
- Step-by-step baking instructions
- Recommended baking time and temperature
- Tips for achieving the best texture and flavor
- Optional variations or substitutions
```

### Result:
The refined prompt will get you a much more detailed, comprehensive recipe instead of a basic one-liner.

## Advanced Features

### Using Profiles

If you've created profiles (see [Creating and Using Profiles](Creating-and-Using-Profiles.md)):

1. Select your profile from the promptiply popup dropdown
2. Or select it in Settings → General
3. All refinements will now use that profile's style

**Example**: If you have a "Technical Writer" profile active, a prompt like "explain api" becomes:
```
Provide a comprehensive technical explanation of APIs (Application Programming Interfaces), including their purpose, architecture, common use cases, and integration patterns.
```

### Switching Modes

You can switch refinement modes on the fly:

1. Click the promptiply icon
2. Change the **Mode** dropdown:
   - **API**: Fast, requires API keys
   - **WebUI**: Slower, uses provider website
   - **Local**: Private, runs in browser
3. The change takes effect immediately

See [Understanding Modes](Understanding-Modes.md) for details on each mode.

### Customizing Keyboard Shortcuts

1. Open Settings → General tab
2. Find **Refine Hotkey**
3. Click **Change**
4. Press your desired key combination
5. The shortcut is saved automatically

**Example combinations**:
- `Ctrl+Shift+R`
- `Alt+R`
- `Cmd+R` (Mac)

## Tips for Best Results

### Start with a Rough Draft

Don't worry about grammar or structure - promptiply will fix that. Just get your ideas down.

### Be Clear About Intent

Even rough prompts should convey your intent:
- ✅ "explain how neural networks work"
- ❌ "ai stuff"

### Use Profiles for Consistency

If you always write in a specific style (e.g., technical documentation), create a matching profile for consistent refinements.

### Review Before Applying

Always review the refined prompt. Sometimes the original was already good, or the refinement might change your intent. You can always:
- Edit the refined version directly
- Click Cancel to keep the original
- Refine again with different settings

### Refine Multiple Times

You can refine a prompt multiple times to keep improving it:
1. Refine once → Apply
2. Refine again → Apply
3. Keep iterating until you're happy

**Note**: Each refinement uses API credits (in API mode) or time (in WebUI/Local mode).

## Common Use Cases

### Use Case 1: Improving Clarity

**Before**: "help with code"

**After**: "Provide a detailed code solution for [specific problem], including explanations of key functions and best practices"

### Use Case 2: Adding Specificity

**Before**: "write a blog post"

**After**: "Write a comprehensive, engaging blog post about [topic], targeting [audience], with a [tone] style, approximately [length] words, including a compelling headline, introduction, main content with examples, and conclusion"

### Use Case 3: Professional Tone

**Before**: "can you do this for me"

**After**: "I would like to request assistance with [task]. Please provide a detailed explanation of the process, including any prerequisites, step-by-step instructions, and expected outcomes."

### Use Case 4: Technical Documentation

**Before**: "explain docker"

**After**: "Provide a comprehensive technical explanation of Docker, including its architecture, core concepts (containers, images, Dockerfile), common use cases, best practices, and a practical example demonstrating container creation and management."

## Understanding the Refinement Process

When promptiply refines your prompt, it:

1. **Preserves your intent**: The core meaning stays the same
2. **Improves clarity**: Makes the prompt clearer and more specific
3. **Adds structure**: Organizes thoughts better
4. **Applies style**: If using a profile, applies your preferred tone and guidelines
5. **Enhances effectiveness**: Makes the prompt more likely to get good results from AI

**Important**: promptiply refines **the prompt itself**, not the AI's response. It makes your prompt better so that when you send it to ChatGPT/Claude, you get better answers.

## Troubleshooting

### Refine Button Not Appearing

- Make sure you're on chat.openai.com, chatgpt.com, or claude.ai
- Refresh the page
- Check that the extension is enabled in chrome://extensions

### Refinement Not Working

- Check your mode settings (API keys configured for API mode?)
- Check browser console for errors (F12 → Console)
- See [Troubleshooting](Troubleshooting.md) for more help

### Refined Prompt Doesn't Match Intent

- Try editing the refined version directly
- Consider creating a more specific profile
- Try refining again - results can vary slightly

### Keyboard Shortcut Not Working

- Make sure no other extension is using the same shortcut
- Check Settings → General to verify the shortcut
- Try a different shortcut combination

For more troubleshooting help, see [Troubleshooting](Troubleshooting.md).
