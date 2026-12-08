# Meta + Google Ads skill for Claude

A Claude skill that helps beginners and small business owners run Meta (Facebook, Instagram) and Google ads through Claude: planning, campaign setup, audiences, budgets, ad copy, reporting and optimization.

- **Meta**: works through a connected Meta Ads connector when one is available, otherwise guides you step by step in Ads Manager.
- **Google**: uses a Google Ads connector if you have one, otherwise walks you through Google Ads one click at a time and writes your keywords, headlines and descriptions.
- **Safe by default**: everything is created paused, and Claude shows a cost summary and waits for your "yes" before any change that could spend money.

## Install

### Claude Code

```
/plugin marketplace add rajwinderpal82-boop/meta-google-ads-skill
/plugin install meta-google-ads@meta-google-ads-skill
```

Or copy the skill folder by hand:

```
git clone https://github.com/rajwinderpal82-boop/meta-google-ads-skill
cp -r meta-google-ads-skill/skills/meta-google-ads ~/.claude/skills/
```

### Claude.ai and the Claude desktop app

1. Download `skills/meta-google-ads` as a zip (or zip that folder yourself, with `SKILL.md` inside it).
2. Go to **Settings > Capabilities > Skills** and choose **Upload skill**.
3. Pick the zip. The skill turns on for your account.

Skills must be enabled on your plan. For Meta, connect the Meta Ads connector in **Settings > Connectors** to let Claude work in your ad account directly.

## Use it

Just ask, for example:

- "Help me launch my first Facebook ad for my bakery, budget 500 a day."
- "Give me a report on my Meta ads for the last 7 days."
- "Set up a Google Search campaign for my plumbing business."
- "Why are my ads not running?"

## Safety

Claude never creates, turns on or changes the budget of an ad without showing you a summary and getting your yes. You stay in control of spend. Always review ads before activating them.

## License

MIT
