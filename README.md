# announcer

An agent skill that writes the post for something you just shipped: a headline, then two sentences, with nothing made up.

## Install

```bash
npx skills add kleenpulse/announcer
```

Works with Claude Code, Codex, Cursor, Copilot, and anything else that reads `SKILL.md`.

## Why this one

Ask an agent to announce something and you get a rocket emoji, "excited to share" and a list of adjectives. A reader finishes it without knowing what the thing is.

This skill holds the agent to one shape:

```
New Skill for your AI Agent: Animate Demo

It's an agent skill for small animated diagrams that show how something works one step at a time, and it installs into Claude Code, Codex, Cursor, Copilot and anything else that reads SKILL.md. Every scene is a pure function of time, so you can pause it, jump to any step, and get still pictures when motion is turned off.
```

- **The headline names the news.** `New <Kind> for <Home>: <Name>`.
- **Sentence one** says what it is and where it works.
- **Sentence two** gives the one design choice behind it, then "so", then what that choice gives the reader.

The agent reads the README, changelog or diff before it writes, and every claim in the post has to be found there.

## What it does

- Reads the real source: README, `SKILL.md`, changelog, release notes, pull request or your notes
- Checks the thing is live before calling it new
- Fills seven slots (kind, home, name, what, where, choice, gains) and asks once for any that are missing
- Tests that each gain really follows from the design choice
- Works for skills, tools, features, releases, components, integrations and guides
- Reports the character count, and tells you when the post needs a long-post account on X
- Hands you the link or install command apart from the post, for the first reply

## What it refuses to do

- Invent a platform, number, version or benefit
- Announce something a reader cannot get today
- Use hype words, emoji, hashtags, exclamation marks or "excited to share"
- Say "faster" or "smaller" without the measured figure
- Pad the post past two sentences

## Usage

- "/announcer"
- "Announce this skill"
- "Write the post for this release"
- "I just shipped offline mode, write the announcement"
- "Fix this launch post: `<draft>`"

## License

MIT. See [LICENSE](LICENSE).
