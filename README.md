# Discord Intro Manager Bot

A Discord bot for the AI Learners India community that automatically validates and formats member introductions with **AI-powered analysis**.

## Features

- 🎯 **Accepts ANY Format** - No strict format required! Write your intro naturally
- 🤖 **AI-Powered Extraction** - Google Gemini semantically analyzes and structures your intro
- ✍️ **Automatic Correction** - AI fixes spelling and grammar errors automatically
- 🎨 **Smart Role Assignment** - Dynamic roles based on experience:
  - 🟢 Learner (Beginner) - Green embed
  - 🟡 Builder (Intermediate) - Yellow embed  
  - 🔴 Expert (Advanced) - Red embed
- 🖼️ **User Avatars & Mentions** - Tags you and displays your profile picture
- 📋 Posts beautifully formatted embeds to the profiles channel
- 🔄 Updates existing profiles when users resubmit
- ⚠️ Smart error handling for incomplete or off-topic messages
- 💾 Tracks user profiles in a persistent JSON file
- ⚡ **Slash Commands** - `/update_intro` and `/deleteintro` for easy management

## Setup Instructions

### 1. Get Your Channel IDs

You need two Discord channel IDs:

**To get a channel ID:**
1. Enable Developer Mode in Discord (User Settings → Advanced → Developer Mode)
2. Right-click on the channel → Copy ID

You'll need:
- `INTRO_CHANNEL_ID` - The channel where users post their intros (e.g., #introductions)
- `PROFILE_CHANNEL_ID` - The channel where formatted profiles are posted (e.g., #profiles)

### 2. Get Your Discord Bot Token

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications)
2. Select your application (or create a new one)
3. Go to the **Bot** tab
4. Click **Reset Token** or **Copy** to get your bot token
5. Keep this token secure - never share it publicly!

### 3. Get Your Google Gemini API Key (Optional but Recommended)

For AI-powered intro analysis:

1. Visit [Google AI Studio](https://aistudio.google.com/app/apikey)
2. Sign in with your Google account
3. Click **"Create API key"**
4. Copy your API key

**Note:** Gemini API is free with generous rate limits! The bot works without it but provides enhanced features with AI analysis.

### 4. Configure Environment Variables

In Replit, go to the **Secrets** panel (lock icon 🔒) and add these secrets:

| Key | Value | Description |
|-----|-------|-------------|
| `DISCORD_TOKEN` | Your bot token | Token from Discord Developer Portal |
| `INTRO_CHANNEL_ID` | Your channel ID | Channel where users post intros |
| `PROFILE_CHANNEL_ID` | Your channel ID | Channel for formatted profiles |
| `GEMINI_API_KEY` | Your Gemini API key | *(Optional)* For AI-enhanced features |

### 5. Bot Permissions

When inviting your bot to your Discord server, make sure it has these permissions:
- Read Messages/View Channels
- Send Messages
- Embed Links
- Read Message History
- Add Reactions

### 6. Run the Bot

Click the **Run** button in Replit, or use:
```bash
npm start
```

## How It Works

### How to Post Your Introduction

**No Strict Format Required!** Just write naturally about yourself. The AI will extract and structure everything.

**Example 1 - Casual Format:**
```
Hey! I'm Ravi, working on automation using n8n and learning AI. 
I studied at IIT Delhi and want to build automation bots.
```

**Example 2 - Structured Format:**
```
Name: Amit Singh
Role / Study: Computer Science Student
Institution / Organization: IIT Delhi
Interests (AI Fields or Tools): Machine Learning, NLP, LLMs
Skills (Programming, Platforms, etc.): Python, TensorFlow, PyTorch
Experience Level (Beginner / Intermediate / Advanced): Intermediate
Goal or What You Want to Build: Build AI-powered chatbots for education
Portfolio / GitHub / LinkedIn (optional): github.com/amitsingh
```

**Example 3 - Conversational:**
```
Hi everyone! I'm Priya from Mumbai. I'm a data science student at 
BITS Pilani. I love working with Python and pandas. My goal is to 
become a machine learning engineer. Still learning the basics!
```

**All formats work!** The AI intelligently extracts:
- Name, Role/Study, Institution
- Interests, Skills, Experience Level
- Goals, Portfolio links (if mentioned)

### What Happens

**When you post an intro:**
1. 🤖 AI analyzes your message semantically (understands context, not just keywords)
2. ✍️ Fixes spelling mistakes and grammar errors
3. 📊 Assesses your experience level based on skills mentioned
4. 🎯 Assigns appropriate role:
   - **🟢 Learner** (Beginner) - Green embed (#00FF7F)
   - **🟡 Builder** (Intermediate) - Yellow embed (#FFD700)
   - **🔴 Expert** (Advanced) - Red embed (#FF0000)
5. 📋 Creates beautiful embed with all structured information
6. 👤 Tags you (mentions @username) so others can find you easily
7. ✅ Reacts with a checkmark to confirm

**Example Output Embed:**
```
@Ravi

🎓 Member Introduction
AI-Refined Summary:
Ravi is an AI & Automation Developer working with n8n at IIT Delhi. 
Focused on building intelligent automation bots.

🎓 Name: Ravi
💼 Role / Study: AI & Automation Developer
🏢 Institution: IIT Delhi
🤖 Interests: AI, Automation, n8n
🧠 Skills: n8n, AI Automation
📊 Experience Level: 🟡 Builder
💼 AI-Detected Role: AI & Automation Developer
🚀 Goal: Build AI automation bots

Verified by AI Learners India Bot 🤖
```

**Error Handling:**
- ⚠️ **Too short?** Bot asks you to include more details about role, skills, and goals
- 🤐 **Off-topic?** Bot ignores silently (e.g., "hello", "thanks")
- 🔄 **Updating intro?** Bot automatically deletes old profile and posts the new one

## Slash Commands

### `/update_intro`
Update your introduction anytime - accepts ANY format!

**Usage:** `/update_intro intro: [your new intro in any format]`

- ✅ No strict format required - write naturally
- 🤖 AI extracts and structures your information
- 📋 Updates your profile in #profiles channel
- 🔄 Deletes old profile automatically

**Example:**
```
/update_intro intro: Hey! I'm now learning PyTorch and working 
at Google as an ML intern. Want to build computer vision models.
```

### `/deleteintro` (Admin Only)
Allows moderators to delete a user's profile.

**Usage:** `/deleteintro user: @username`

- Requires "Manage Messages" permission
- Deletes profile from #profiles channel
- Removes from database

## Project Structure

```
discord-intro-bot/
├── index.js                 # Main bot logic & command handler
├── package.json             # Dependencies
├── .env.example             # Environment variable template
├── commands/
│   ├── updateIntro.js      # /updateintro slash command
│   └── deleteIntro.js      # /deleteintro slash command
├── utils/
│   ├── validateIntro.js    # Validates intro format
│   ├── geminiAnalyze.js    # AI analysis with Gemini
│   ├── formatEmbed.js      # Creates Discord embeds
│   └── updateProfile.js    # Manages user profiles
└── profiles.json           # Stores user profile data (auto-created)
```

## AI-Enhanced Features

When **GEMINI_API_KEY** is configured, the bot provides:

- 🤖 **Smart Role Detection** - AI analyzes skills and assigns appropriate roles
- 📊 **Experience Leveling** - Automatically categorizes as Beginner/Intermediate/Expert
- 🎨 **Intelligent Color Coding** - Dynamic colors based on skill level
- ✨ **Refined Summaries** - AI creates concise, professional intro descriptions
- 🧠 **Fallback Support** - Gracefully handles API failures

**Without Gemini:** Bot still works perfectly with standard embeds and random colors.

## Troubleshooting

### Bot doesn't respond
- Check that the channel IDs are correct
- Verify the bot has the required permissions
- Make sure the bot is online (check console logs)

### "Missing fields" error
- Ensure all 5 fields are included with the exact emojis
- Check for typos in field names (e.g., "Role / Study" not "Role/Study")

### Profile not updating
- Verify the PROFILE_CHANNEL_ID is correct
- Check bot has permission to delete messages in that channel

### Gemini AI not working
- Verify GEMINI_API_KEY is set in Replit Secrets
- Check console logs for API errors
- Bot will automatically fall back to standard embeds if Gemini fails

## Console Logs

The bot logs all important actions:
- ✅ Bot startup and login
- 📨 New messages received
- ✅ Valid intros detected
- ⚠️ Incomplete intros with missing fields
- ✨ Profiles posted successfully
- 🔄 Old profiles deleted
- ❌ Any errors that occur

## Support

Check the console logs for detailed information about what the bot is doing. All actions are logged for easy debugging.
