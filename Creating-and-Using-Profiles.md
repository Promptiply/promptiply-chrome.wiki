# Creating and Using Profiles

Profiles are custom refinement styles that tell promptiply how to refine your prompts. With profiles, you can tailor the refinement to match different writing needs - from technical documentation to creative writing to educational content.

## What Are Profiles?

A profile contains:
- **Name**: A descriptive name (e.g., "Technical Writer", "Creative Assistant")
- **Persona**: The role/identity to adopt (e.g., "Senior Software Engineer", "Creative Writing Tutor")
- **Tone**: The writing style (e.g., "concise, professional", "friendly, conversational")
- **Style Guidelines**: Specific rules or preferences (e.g., "use active voice", "include examples")

When you refine a prompt with an active profile, promptiply applies these settings to make the refinement match your style.

## Creating Your First Profile

### Step 1: Open Settings

1. Click the promptiply icon in your browser toolbar
2. Click **Settings**
3. Navigate to the **Profiles** tab

### Step 2: Start Profile Wizard

Click the **New Profile** button in the top-right corner.

### Step 3: Step 1 - Basics

Fill in the basic information:

- **Name**: Give your profile a clear name (e.g., "Technical Tutor", "Marketing Copywriter")
  - Example: "Academic Research Assistant"
  
- **Tone**: Describe the tone you want (e.g., "formal and precise", "casual and friendly", "professional yet approachable")
  - Example: "scholarly, clear, and detailed"
  
- **Persona**: Describe who the AI should act like (e.g., "Expert Python Developer", "Creative Writing Teacher")
  - Example: "University Research Professor"

Click **Next** to continue.

### Step 4: Step 2 - Guidelines

Add style guidelines - these are specific rules or preferences, one per line:

Examples:
```
Use active voice
Include practical examples
Avoid jargon when possible
Break complex topics into steps
Cite sources when relevant
```

Click **Next** to continue.

### Step 5: Step 3 - Review

Review all your settings:
- Name
- Tone
- Persona
- Guidelines

If everything looks good, click **Save**. Otherwise, click **Back** to make changes.

## Example Profiles

Here are some example profiles to inspire you:

### Example 1: Technical Writer

- **Name**: Technical Writer
- **Tone**: Concise, precise, professional
- **Persona**: Senior Technical Documentation Specialist
- **Guidelines**:
```
Use clear, simple language
Include code examples where relevant
Structure information hierarchically
Define acronyms on first use
Use active voice
```

### Example 2: Creative Writing Assistant

- **Name**: Creative Assistant
- **Tone**: Expressive, detailed, engaging
- **Persona**: Professional Creative Writing Coach
- **Guidelines**:
```
Use vivid, descriptive language
Show rather than tell
Include sensory details
Vary sentence structure
Create compelling narratives
```

### Example 3: Educational Content Creator

- **Name**: Educator
- **Tone**: Clear, friendly, encouraging
- **Persona**: Experienced High School Teacher
- **Guidelines**:
```
Break complex topics into simple steps
Use analogies and examples
Ask engaging questions
Provide real-world context
Make learning accessible
```

### Example 4: Business Professional

- **Name**: Business Professional
- **Tone**: Professional, confident, results-oriented
- **Persona**: Executive Business Consultant
- **Guidelines**:
```
Focus on outcomes and value
Use data-driven language
Be concise and direct
Include action items
Emphasize ROI and benefits
```

## Using Profiles

### Activating a Profile

1. Open the promptiply **popup** (click the extension icon)
2. Or open **Settings** → **General** tab
3. Select your desired profile from the **Profile** dropdown
4. The profile is now active and will be used for all refinements

### Switching Profiles

You can switch profiles anytime:
- From the **popup**: Change the profile dropdown
- From **Settings** → **General**: Change the profile dropdown

The change takes effect immediately for your next refinement.

### Using No Profile

Select **(no profile)** from the dropdown to use default refinement settings. This is useful if you want generic refinements without a specific style.

## Editing Profiles

1. Go to **Settings** → **Profiles** tab
2. Find your profile in the list
3. Click **Edit**
4. Make your changes in the wizard
5. Click **Save** when done

## Managing Profiles

In the **Profiles** tab, you can:

- **Set Active**: Click **Set Active** to make a profile the default
- **Edit**: Click **Edit** to modify the profile
- **Delete**: Click **Delete** to remove the profile

**Note**: You must have at least one profile to activate. If you delete the active profile, the next profile in the list becomes active automatically.

## Profile Best Practices

### Be Specific

Instead of:
- ❌ "Be clear"

Try:
- ✅ "Use simple language, avoid jargon, explain technical terms"

### Match Your Use Case

Create profiles that match how you actually use prompts:
- **Code prompts**: Technical profile with code examples
- **Writing prompts**: Creative profile with style guidelines
- **Learning prompts**: Educational profile with step-by-step structure

### Test and Refine

1. Create a profile
2. Use it for a few refinements
3. Edit the profile based on what works and what doesn't
4. Iterate until you're happy with the results

### Use Multiple Profiles

Don't limit yourself to one profile! Create different profiles for:
- Different types of content (technical vs. creative)
- Different audiences (expert vs. beginner)
- Different purposes (research vs. marketing)

## Tips for Effective Profiles

### Persona Tips

- Be specific: "Senior AI Researcher" is better than "Expert"
- Match the expertise level to your needs
- Consider the target audience

### Tone Tips

- Combine 2-3 adjectives for clarity (e.g., "friendly, professional, concise")
- Match tone to context (formal for academic, casual for social)
- Consider your brand voice if applicable

### Guidelines Tips

- Be actionable: "Use active voice" not "good writing"
- Be specific: "Include 2-3 examples" not "give examples"
- Prioritize: Put most important guidelines first
- Limit: 5-10 guidelines work best (too many can conflict)

## Profile Limitations

- Profiles work best with API Mode and Local Mode
- WebUI Mode may apply profiles less consistently
- Profiles guide refinement but don't guarantee specific outputs
- Complex or conflicting guidelines may produce unexpected results

## Troubleshooting

**Profile not applying**:
- Make sure the profile is selected in the popup or Settings
- Try switching profiles and switching back
- Verify the profile is saved (edit and check)

**Refinement doesn't match profile**:
- Make your profile guidelines more specific
- Test with different prompts to see if it's consistent
- Consider editing the profile to be clearer

**Can't create profile**:
- Make sure you've filled in at least the Name field
- Check that you've clicked through all wizard steps
- Try refreshing the Settings page

For more help, see [Troubleshooting](Troubleshooting.md).
