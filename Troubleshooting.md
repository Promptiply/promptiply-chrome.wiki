# Troubleshooting

Common issues and solutions for promptiply.

## General Issues

### Extension Not Appearing

**Problem**: Can't see the promptiply icon in your browser toolbar.

**Solutions**:
1. Check that the extension is installed:
   - Go to `chrome://extensions/`
   - Make sure promptiply is listed and enabled
   - If not, reinstall the extension
2. Check the toolbar:
   - Click the puzzle/puzzle-piece icon (extensions menu)
   - Look for promptiply in the list
   - Click the pin icon to keep it visible
3. Restart your browser

### Refine Button Not Showing

**Problem**: The Refine button doesn't appear on ChatGPT or Claude.

**Solutions**:
1. **Verify you're on a supported site**:
   - ✅ chat.openai.com
   - ✅ chatgpt.com
   - ✅ claude.ai
   - ❌ Other sites won't show the button
2. **Refresh the page**: Press F5 or Cmd+R
3. **Check if the input field loaded**: Wait a few seconds after the page loads
4. **Open browser console** (F12 → Console):
   - Look for errors mentioning "promptiply"
   - Check if content scripts are loading
5. **Reinstall extension**: Remove and reinstall promptiply

### Refinement Not Working

**Problem**: Clicking Refine doesn't do anything or shows an error.

**Solutions**:

1. **Check your mode settings**:
   - **API Mode**: Verify API keys are configured in Settings → Providers
   - **WebUI Mode**: Make sure you're logged into the provider's website
   - **Local Mode**: Check if WebGPU is supported (chrome://gpu)

2. **Check browser console** (F12 → Console):
   - Look for error messages
   - Common errors:
     - "API key not configured" → Set up API keys
     - "Invalid API key" → Check your API key
     - "Network error" → Check internet connection

3. **Verify extension is active**:
   - Check chrome://extensions/
   - Make sure promptiply is enabled
   - Try disabling and re-enabling

## API Mode Issues

### "API key not configured" Error

**Problem**: Error message says API key is missing.

**Solutions**:
1. Go to Settings → Providers tab
2. Enter your API key in the appropriate field (OpenAI or Anthropic)
3. Click **Save Settings**
4. Make sure there are no extra spaces in the key

### "Invalid API key" Error

**Problem**: Error says the API key is invalid.

**Solutions**:
1. **Verify the key**:
   - Go to your provider's website (platform.openai.com or console.anthropic.com)
   - Check if the key is still valid
   - Generate a new key if needed
2. **Check for typos**:
   - Make sure the key is copied completely
   - No extra spaces before/after
   - Starts with `sk-` (OpenAI) or similar prefix
3. **Verify account status**:
   - Check if your account has credits/payment set up
   - Some providers require payment before API access

### "Insufficient credits" Error

**Problem**: API calls fail due to lack of credits.

**Solutions**:
1. **Add payment method**:
   - OpenAI: platform.openai.com → Billing
   - Anthropic: console.anthropic.com → Settings → Billing
2. **Check usage limits**:
   - Review your account dashboard
   - Some accounts have rate limits
3. **Wait for billing cycle**: Free tier credits may reset monthly

### "Network error" or "Failed to fetch"

**Problem**: API requests are failing to connect.

**Solutions**:
1. **Check internet connection**
2. **Check provider status**:
   - OpenAI: status.openai.com
   - Anthropic: status.anthropic.com
3. **Try a different mode**: Switch to WebUI or Local mode temporarily
4. **Check firewall/proxy**: Corporate networks may block API calls

## WebUI Mode Issues

### "Could not determine site" Error

**Problem**: WebUI mode doesn't know which provider to use.

**Solutions**:
1. Make sure you're on chat.openai.com, chatgpt.com, or claude.ai
2. Refresh the page
3. Try switching to API mode if WebUI continues to fail

### WebUI Automation Fails

**Problem**: Temporary tab opens but refinement doesn't complete.

**Solutions**:
1. **Wait longer**: WebUI mode can take 10-30 seconds
2. **Check if you're logged in**: You must be logged into the provider's website
3. **Try API mode**: WebUI is less reliable - API mode is recommended
4. **Check browser permissions**: Make sure the extension has tab permissions

### Tab Opens But Nothing Happens

**Problem**: Background tab opens but prompt isn't sent.

**Solutions**:
1. **Don't close the tab**: Let the automation complete
2. **Wait 30-60 seconds**: WebUI mode is slower than API mode
3. **Check for popups**: Some websites block automation
4. **Switch to API mode**: More reliable for most users

## Local Mode Issues

### "WebGPU not supported" Error

**Problem**: Local mode requires WebGPU which isn't available.

**Solutions**:
1. **Check browser version**:
   - Chrome 113+ or Edge 113+ required
   - Update your browser if needed
2. **Check WebGPU status**:
   - Go to chrome://gpu
   - Look for "WebGPU" in the list
   - Status should be "Hardware accelerated"
3. **Update graphics drivers**: Outdated drivers may prevent WebGPU
4. **Use API or WebUI mode instead**: Local mode is optional

### Model Download Stuck

**Problem**: Progress bar shows download but nothing happens.

**Solutions**:
1. **Wait longer**: Initial download is ~5GB and can take 10-15 minutes
2. **Check internet connection**: Large download requires stable connection
3. **Check browser console** (F12):
   - Look for network errors
   - Check offscreen document console
4. **Clear browser cache**: May help if download was interrupted
5. **Retry**: Close and reopen the extension, try refining again

### Model Download Fails

**Problem**: Error message when downloading the model.

**Solutions**:
1. **Check internet connection**: Stable connection needed for ~5GB download
2. **Check browser console**: Look for specific error messages
3. **Try different network**: Some networks may block large downloads
4. **Use API mode instead**: If Local mode consistently fails

### Local Mode Very Slow

**Problem**: Refinements take a very long time.

**Solutions**:
1. **First use is slow**: Model needs to load into memory (~30 seconds first time)
2. **Check RAM**: Local mode needs ~8GB RAM for smooth operation
3. **Close other tabs**: Free up system resources
4. **Use API mode**: Much faster if speed is important

## Profile Issues

### Profile Not Applying

**Problem**: Refinements don't match the selected profile.

**Solutions**:
1. **Verify profile is active**:
   - Check popup or Settings → General
   - Make sure profile is selected (not "(no profile)")
2. **Check profile settings**:
   - Edit the profile to verify settings are saved
   - Make sure guidelines are specific
3. **Try a different profile**: Test if other profiles work
4. **Mode limitations**: WebUI mode applies profiles less consistently

### Can't Create Profile

**Problem**: Profile wizard doesn't work or profile won't save.

**Solutions**:
1. **Fill required fields**: At minimum, enter a Name
2. **Complete all steps**: Make sure you click through all 3 steps
3. **Check browser console**: Look for JavaScript errors
4. **Refresh Settings page**: Sometimes helps with save issues
5. **Try again**: Profile creation is generally reliable

### Profile Settings Lost

**Problem**: Profile settings disappear or reset.

**Solutions**:
1. **Check sync status**: Profiles sync across Chrome if sync is enabled
2. **Re-enter settings**: Edit the profile and save again
3. **Create new profile**: If editing doesn't work
4. **Check storage**: Chrome may have cleared extension data

## Keyboard Shortcut Issues

### Shortcut Not Working

**Problem**: Keyboard shortcut doesn't trigger refinement.

**Solutions**:
1. **Check the shortcut**:
   - Go to Settings → General
   - Verify what shortcut is set
2. **Check for conflicts**:
   - Other extensions may use the same shortcut
   - Browser shortcuts take priority
3. **Try a different shortcut**: Use a more unique combination
4. **Make sure you're on ChatGPT/Claude**: Shortcut only works on supported sites

### Can't Set Custom Shortcut

**Problem**: Hotkey recording doesn't work.

**Solutions**:
1. **Click Change button**: Make sure you clicked it first
2. **Press modifier keys**: Include Ctrl/Alt/Shift in the combination
3. **Press Escape to cancel**: If you want to try again
4. **Check browser support**: Some browsers may not support all key combinations

## Performance Issues

### Slow Refinements

**Problem**: Refinements take too long.

**Solutions**:
1. **Check your mode**:
   - **API Mode**: Usually fastest (5-10 seconds)
   - **WebUI Mode**: Slower (10-30 seconds)
   - **Local Mode**: Fast after initial load (10-15 seconds)
2. **Check internet connection**: Slow connection affects API/WebUI modes
3. **Check API provider status**: Service outages can cause delays
4. **Use smaller models**: gpt-5-nano or Claude Haiku are faster than larger models

### Extension Slows Down Browser

**Problem**: Browser becomes sluggish with promptiply installed.

**Solutions**:
1. **Close other extensions**: Too many extensions can slow things down
2. **Local mode uses resources**: Switch to API mode if Local mode is causing issues
3. **Update browser**: Newer versions may have better performance
4. **Check RAM usage**: Local mode needs significant RAM

## Still Having Issues?

If none of the solutions above work:

1. **Check browser console** (F12 → Console):
   - Look for error messages
   - Take screenshots of errors

2. **Check extension details**:
   - Go to chrome://extensions/
   - Find promptiply
   - Click "Inspect views: service worker" or "offscreen document"
   - Check console for errors

3. **Try clean reinstall**:
   - Remove the extension completely
   - Clear browser cache
   - Reinstall the extension
   - Set up settings again

4. **Report the issue**:
   - Note which mode you're using
   - Include error messages from console
   - Describe what you were trying to do
   - Include browser version and OS

## Quick Reference

| Issue | Quick Fix |
|-------|-----------|
| Refine button missing | Refresh page, check you're on supported site |
| API key error | Check Settings → Providers, verify key |
| WebUI slow/fails | Switch to API mode |
| Local mode won't start | Check WebGPU support (chrome://gpu) |
| Profile not working | Verify profile is selected in popup/Settings |
| Shortcut not working | Check Settings → General, try different combo |
| Slow refinements | Check internet, try API mode |
