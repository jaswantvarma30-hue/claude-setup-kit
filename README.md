# Claude Setup Kit

Claude gives average answers when it doesn't know you. This kit fixes that in about five minutes.

By [@buildlazy.07](https://instagram.com/buildlazy.07). Free.

## The 4 layers

| Layer | What it does | Where it goes |
|---|---|---|
| 1. Instructions | Who you are and how you want answers, in every chat | Settings > Your Claude > Instructions |
| 2. Taste skill | Your rules (design, code or writing) that Claude loads when the task needs them | Customize > Skills > upload |
| 3. Projects | One per client or product, with its files and its own instructions | Sidebar > Projects > New project |
| 4. Memory | Carries context between chats | Settings > Your Claude > "Generate memory from chats" |

Menu names change sometimes. If you can't find one, search Claude's settings for the bold word.

## Fastest way: the interview

Open [`01-setup-interview.md`](01-setup-interview.md), paste the prompt into a new chat, and answer the questions. Claude writes all four layers for your use case.

## Or start from a template

- `instructions/` - designer, developer, creator, student, founder
- `skills/design-taste/` - a filled-in example of a UI taste skill. Change the values to yours.
- `projects/` - project instructions template with a real example
- `skills/` - 7 ready-made skills: brand-voice, reel-script-writer, resume-tailor, inbox-triage, research-brief, meeting-to-tasks, pr-reviewer
- `zips/` - every skill zipped, ready to upload

## Installing a skill

**Claude app:** Customize > Skills, upload the zip from `zips/`, switch it on. Skills need file creation / code execution turned on in Settings > Capabilities.

**Claude Code:** copy the folder to `~/.claude/skills/<skill-name>/SKILL.md` (all your projects) or `.claude/skills/` inside one project.

## Make it better over time
Every time you correct Claude twice for the same thing, add that rule to your instructions or your taste skill.

**Claude Code, all skills at once**
```bash
git clone https://github.com/jaswantvarma30-hue/claude-setup-kit
cp -r claude-setup-kit/skills/*/ ~/.claude/skills/
```
