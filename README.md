# frontend-designt

A design skill for Claude Code. Claude reads it whenever it builds or changes something people look at: a website, a dashboard, a chart, an interactive toy.

The name is a joke about Anthropic's own `frontend-design` skill. Read it as *design't*.

Most design advice for AI is about picking nicer fonts and colors. This one is mostly about judgment:

- Is the loudest thing on the screen also the most important thing?
- Does every element earn its place, or is it there because pages usually have one?
- Could the design explain itself, so you can delete the paragraph explaining it?
- Is this really a list, or did it just come out as one?

## Install

In Terminal:

```bash
git clone https://github.com/taskcat-dev/frontend-designt.git ~/.claude/skills/frontend-designt
```

Then start a new Claude Code session.

To get the latest version later:

```bash
git -C ~/.claude/skills/frontend-designt pull
```

## Use it

Ask Claude for any design work and it should load the skill by itself. You can also call it by name:

> /frontend-designt Build me a page that ranks the hikes I've done at my local parks.

It works best as a conversation. Tell Claude what bugs you about a draft, even if you can't say why yet.

## Before you share your site: accessibility

This skill doesn't check whether everyone can actually use what you made: people with low vision, people who use a keyboard instead of a mouse, people on a small phone. For that, get [impeccable](https://github.com/pbakaus/impeccable) by Paul Bakaus. It's genuinely good in its own right, well beyond accessibility.

Run this inside your project folder (it needs [Node](https://nodejs.org)):

```bash
npx impeccable install
```

Reload Claude Code, and when your page is nearly finished, ask for:

> /impeccable audit

It checks accessibility, performance, theming and how the page behaves at different sizes, and ranks what to fix first.

## What's in here

- [`SKILL.md`](SKILL.md): the skill itself. It's plain English, so you can read it too.
- [`references/prose-to-visual.md`](references/prose-to-visual.md): ways to turn a wall of text into something you can see.

## License

[MIT](LICENSE). Use it, change it, share it.
