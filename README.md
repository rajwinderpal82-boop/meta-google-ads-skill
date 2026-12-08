# Meta + Google Ads skill for Claude

A free Claude skill that helps **beginners and small business owners** run ads on Meta (Facebook, Instagram) and Google, just by chatting with Claude.

It helps you:
- **Launch your first campaign** step by step: goal, audience, budget, ad text and images
- **Get a simple weekly report** in plain language, with up to 3 next steps
- **Fix problems** like ads not running or costs going up

**Safe by default:** everything is created paused. Claude shows you a cost summary and waits for your "yes" before anything that could spend money.

---

## Get started in 3 steps

### Step 1: Download the skill

On this page, click the green **Code** button, then **Download ZIP**, and unzip it.
Inside, find the folder `skills/meta-google-ads`. Zip **that folder** on its own (right-click > Compress / Send to > Compressed folder). You now have `meta-google-ads.zip`.

### Step 2: Add the skill to Claude

**On claude.ai or the Claude desktop app**
1. Make sure file creation is on: **Settings > Capabilities > "Code execution and file creation"** (or "Create and edit files").
2. Go to **Customize > Skills** ([claude.ai/customize/skills](https://claude.ai/customize/skills)).
3. Click **+**, then **Create skill**, then **Upload a skill**.
4. Choose `meta-google-ads.zip`. Make sure the skill is switched on.

Skills work on Free, Pro, Max, Team and Enterprise plans. On Team or Enterprise, your admin may need to allow custom skills.

**In Claude Code** (no zip needed)
```
/plugin marketplace add rajwinderpal82-boop/meta-google-ads-skill
/plugin install meta-google-ads@meta-google-ads-skill
```

### Step 3: Connect your ad accounts (optional, but recommended)

**Meta (Facebook and Instagram) ads**
1. In Claude, go to **Customize > Connectors**.
2. Click **+**, then **Add custom connector**.
3. Name it `Meta Ads` and paste this URL: `https://mcp.facebook.com/ads`. Click **Add**.
4. Click **Connect**, log in with Facebook, and pick the business account(s) to share.
5. In a new chat, click **+ > Connectors** and check Meta Ads is switched on.

Free plans can have one custom connector at a time. On Team or Enterprise, an owner has to add the connector first. Meta's connector is in beta, so some accounts may not have access yet.

**Google Ads**
No setup needed. Claude walks you through Google Ads one click at a time and writes your keywords, headlines and descriptions for you.
Advanced: Google offers a [read-only Google Ads MCP server](https://developers.google.com/google-ads/api/docs/developer-toolkit/mcp-server) you can host yourself and add as a custom connector for reports.

Without any connector, the skill still works: Claude guides you through Ads Manager and Google Ads step by step.

---

## Try saying

- "Help me launch my first Facebook ad for my bakery. My budget is 500 a day."
- "Set up a Google Search campaign for my plumbing business in my city."
- "Write 3 Instagram ads for my new skincare product."
- "Give me my weekly report for my Meta ads."
- "Why are my ads not running?"

## Safety

Claude never creates, turns on or changes the budget of an ad without showing you a summary and getting your "yes". New ads are always created paused. You stay in control of your money, so review every ad before you activate it.

## License

MIT. Free to use, share and change.
