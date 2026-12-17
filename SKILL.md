---
name: announcer
description: Write a short announcement post for something new (a skill, release, feature, tool, component, integration or guide) in one fixed format - the headline "New <Kind> for <Home>: <Name>", a blank line, then two sentences. Sentence one says what it is and where it works. Sentence two names the one design choice behind it and what that choice gives the reader. Reads the README, changelog or diff first, uses only facts found there, bans hype words, emoji and hashtags, and reports the character count. Use when the user says "/announcer", "announce this", "write an announcement", "announcement post for this skill", "post about this release", "post about the new feature", "launch post", "release post", "write the launch tweet", "tell people about this", "announce v2", "I just shipped this, write the post", or asks for a post "in the announcer format".
license: MIT
---

# Announcer: Say What Is New in Two Honest Sentences

Turns something that just shipped into a short post with a fixed shape: a headline that names the news, then two sentences. The agent reads the real source first and writes only what it finds there. For anyone who ships skills, releases, features or tools and posts about them on X, LinkedIn, Threads, Bluesky or a team channel.

## When to Use

- The user shipped something and wants the post that tells people about it
- The user points at a repo, README, changelog, release, pull request or diff and says "announce this"
- The user has an announcement draft that is hype with no facts and wants it fixed
- The user asks for a post "in the announcer format"

**Do not use for:**

- Stories, lessons, opinions or results (use `viral-x`, `post-hooks` or `linkedin-posts`)
- Full release notes or a changelog. This is the post that points at them.
- Reach and ranking questions (use `x-algorithm-optimizer`)
- A launch video (use `/brag`)
- Something a reader cannot get today. A post that says "New" about a thing that is not live is a broken promise.
- A patch with no change a user would notice. No news, no post.

## Core Principle

Say what it is, where it works, and the one choice that makes it good. A stranger should be able to repeat the post to a friend after one read.

## The Format

```
New <Kind> for <Home>: <Name>

It's a <category> for <what it makes or does>, and it <where it works or how you get it>. <The one design choice>, so <gain>, <gain> and <gain>.
```

| Part | Its job | The reader's question it answers |
|---|---|---|
| Headline | Names the news before anything else | "What kind of thing is this, and is it for me?" |
| Sentence 1, before "and it" | Says what it is in words a stranger knows | "What is it?" |
| Sentence 1, after "and it" | Says where it works or how to get it | "Can I use it?" |
| Sentence 2, before "so" | States the one design choice as a fact | "Why is this one different?" |
| Sentence 2, after "so" | Two or three things that choice gives the reader | "What do I get?" |

## Rules

1. **Three lines, two sentences.** Headline, blank line, one paragraph of exactly two sentences. Nothing before, nothing after.
2. **Headline shape.** `New <Kind> for <Home>: <Name>`. Title Case, with small words ("for", "your", "the", "of") in lowercase. No full stop, no emoji. 60 characters or fewer.
3. **Kind is a word the reader already knows.** Skill, Release, Feature, Tool, Component, Integration, Template, Plugin, Guide. One or two words.
4. **Home is the reader's side.** Who uses it or what it belongs to: "your AI Agent", "Next.js Apps", the product a feature lives in. Home never repeats Name. If the only honest Home is the name itself, drop it: `New Release: Acme UI 2.0`.
5. **Sentence 1 starts with "It's a" or "It's an"** and names the category in its first five words. Its two halves are joined by "and it".
6. **One choice.** Sentence 2 opens with a single design decision, written as a full sentence with a subject and a verb. Pick the decision a reader would not guess from the name.
7. **One "so", and it must be honest.** Every gain after "so" follows from the choice. Test each one aloud: "because of <choice>, <gain>". A true benefit that does not follow from the choice goes in sentence 1 or stays out.
8. **Gains are things the reader can do or see.** "You can pause it" is a gain. "Better experience" is not. Two or three gains, never four.
9. **A number or nothing.** "Faster" and "smaller" need the measured figure from the source. No figure, no comparison.
10. **Truth gate.** Every platform, number, version and gain comes from the source. Never add a platform to a list. If a slot has no fact behind it, ask the user or leave a visible `[slot]`.
11. **No hype, no feelings.** None of these words: excited, thrilled, proud, delighted, happy to, introducing, announcing, finally, game-changer, game-changing, revolutionary, powerful, seamless, effortless, blazing, lightning, supercharge, unlock, unleash, next-level, cutting-edge, best-in-class, world-class, robust, magic, amazing, incredible.
12. **No extras.** No emoji, hashtags, exclamation marks, questions, "I" or "we", calls to action ("check it out", "link below") or links in the post. The link or install command is delivered apart from the post, for the first reply.
13. **Length.** The body is 35 to 65 words.

## What to Keep (Untouchables)

- The real name and its casing. Turn a kebab-case slug into Title Case words ("animate-demo" becomes "Animate Demo") unless the project writes its own name another way. The project's spelling wins.
- Version numbers, exactly as tagged or published.
- File names, commands and code terms such as `SKILL.md`. Never reword them.
- Platform lists. They may be shortened, never extended.
- The user's own line for what the thing does, if they gave one. Tighten it, do not replace it.

## Slots by Kind

| Kind | Home is | "It's a ..." says | "and it ..." says | The choice is |
|---|---|---|---|---|
| Skill, tool, library, plugin | who or what uses it | what it makes or does | where it installs or runs | how it is built |
| Feature | the product it lives in | what the user can now do | where it is and who has it today | how it works underneath |
| Release | the people who use the product | the biggest change in this version | how to get it | what changed underneath |
| Component, template | the kit or stack it belongs to | the job it does on the page | how it is added (copy, CLI, package) | how it is built |
| Integration | the product that gains it | what now connects to what | where to turn it on | how the two sides talk |
| Guide, post, video | who should read it | what it teaches | where to read or watch it | how it was made or tested |

A release with many changes still gets one post about one change. Pick the change most users will notice. The rest live in the release notes.

## Method

1. **Read the source.** The README, `SKILL.md`, changelog, release notes, pull request, diff or the user's notes. Never write from the name alone.
2. **Check it is live.** The repo is public, the version is published, the feature is on. If you cannot check, ask the user. If it is not live, stop and say so.
3. **Fill the slots.** Kind, Home, Name, What, Where, Choice, Gains. Write them down as a list first. If any slot is empty, ask once, for all of them, in one message.
4. **Test the choice.** Say "because of <choice>, <gain>" for each gain. If a gain fails, swap the gain or pick a choice that explains more.
5. **Write** the headline, then sentence 1, then sentence 2.
6. **Run the Self-Check.** Fix every failure before delivering.
7. **Deliver** in this order:
   - The post, in a code block, ready to paste.
   - `Characters:` the count for the whole post. If it is over 280, add "over 280, X needs a long-post account for this". Write a cut under 280 only when the user asks for one, and keep both sentences in it.
   - `Reply:` the install command or link, only if a real one exists in the source.
   - `Sources:` the files or notes the claims came from.
   - `Flags:` any slot that was guessed or left as `[slot]`. Leave this line out if there are none.

Deliver one post. If two design choices are equally strong, add a second version of sentence 2 and say which one you would post.

## Worked Example

**Source:** the `animate-demo` skill's README.

| Slot | Fact from the source |
|---|---|
| Kind | Skill |
| Home | your AI Agent |
| Name | Animate Demo |
| What | small animated diagrams that show how something works, one step at a time |
| Where | Claude Code, Codex, Cursor, Copilot, and anything else that reads `SKILL.md` |
| Choice | every scene is a pure function of time |
| Gains | the reader can pause or jump to a step; people who turn motion off get still pictures |

**Before:**

> 🚀 Excited to announce my new skill, animate-demo! It's a game-changer for explaining how your product works. Check it out below 👇 #AI #agents

**After:**

```
New Skill for your AI Agent: Animate Demo

It's an agent skill for small animated diagrams that show how something works one step at a time, and it installs into Claude Code, Codex, Cursor, Copilot and anything else that reads SKILL.md. Every scene is a pure function of time, so you can pause it, jump to any step, and get still pictures when motion is turned off.
```

Characters: 365 (over 280, X needs a long-post account for this)
Reply: `npx skills add kleenpulse/animate-demo`
Sources: README.md

The "before" names a feeling and a topic. The "after" names the thing, says where it runs, and gives one choice with three gains that follow from it. Every claim is in the README.

**A feature, from the user's notes:** Acme Notes now has offline mode. It is on for all users today on web and desktop. Notes are saved on the device first and synced after. The app opens with no connection, typing never waits for the server, and offline edits merge on reconnect.

```
New Feature for Acme Notes: Offline Mode

It's a way to keep writing with no connection, and it's on for everyone today on web and desktop. Every note is saved to your device first and synced after, so the app opens offline, typing never waits for the server and your edits merge when you're back online.
```

## Self-Check Before You Deliver

1. The post is three lines: headline, blank line, one paragraph.
2. The headline starts with "New ", has exactly one colon, ends on the name with no punctuation, and is 60 characters or fewer.
3. The body has exactly two sentences. Count sentence ends, not the dots inside file names or version numbers.
4. Sentence 1 starts with "It's a" or "It's an" and contains "and it".
5. Search the body for ", so ": exactly one match, and it is in sentence 2.
6. Count the gains after "so": two or three.
7. Count the body's words: 35 to 65.
8. Search for every word in rule 11: zero matches.
9. Search for emoji, "#", "!", "?", "http", " I " and " we ": zero matches.
10. Search the source for every platform, number, version and gain in the post: each one is found.
11. The name and version match the source letter for letter.
12. The `Characters:` line is present and was counted, not guessed.
