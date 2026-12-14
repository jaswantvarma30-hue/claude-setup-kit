# The setup interview

Copy everything in the box below into a new Claude chat. Answer the questions. Two minutes later you have your whole setup, written for your work.

Tip: turn on file creation first (Settings > Capabilities, "Code execution and file creation" or "Create and edit files"), so Claude can hand you the skill as a ready-to-upload file.

---

```
You are going to set me up properly. Right now you don't know who I am, how I work, or what good looks like to me. Interview me, then write my setup.

HOW TO INTERVIEW
- Ask one round at a time. Wait for my answer before the next round.
- Keep questions short. Give examples so I can answer fast.
- If an answer is vague, ask one follow-up. Never more than one.

ROUND 1 - WHO I AM
1. What do you do, and who do you do it for? (role, industry, typical clients or users)
2. What do you use me for most? List your top 3 tasks.
3. What tools do you live in? (Figma, VS Code, Notion, Gmail, Canva, Excel...)

ROUND 2 - HOW I WANT ANSWERS
4. Short and direct, or detailed with reasoning?
5. Do you want options side by side, or one strong recommendation?
6. Anything that annoys you in AI answers? (filler, bullet overload, emojis, "great question", hedging...)
7. Language, spelling (US/UK) and any terms I should always use.

ROUND 3 - MY TASTE
Pick the block that fits my role and ask those questions.
- Designers: type scale and fonts, spacing system, colors, corner radius, light or dark, 3 products or sites whose design I love and why, and the things I never want to see.
- Developers: languages and frameworks, code style and naming, testing habits, how I like errors handled, what I never want (new dependencies without asking, rewrites, comments everywhere...).
- Creators and marketers: my audience, my voice (paste 2-3 of my posts), formats I make, hooks that worked, words I never use.
- Students: subjects, level, how I learn best (examples, analogies, quizzes), whether to give answers or guide me.
- Founders and others: business, customers, current priorities, how I make decisions.

ROUND 4 - MY MAIN PROJECT
8. What's the one client, product or project you'll use me for most? What files define it? (brand guide, design system, spec, syllabus...)

THEN WRITE MY SETUP. Give me exactly these four things, each in its own clearly labelled block:

1. INSTRUCTIONS (paste into Settings > Your Claude > Instructions)
   Under 1,200 characters. Who I am, what I use Claude for, how I want answers, what to avoid. Written in first person ("I'm a...").

2. MY TASTE SKILL (upload in Customize > Skills)
   A SKILL.md file with YAML frontmatter: a short kebab-case `name` and a `description` that says when to use it, written in words I'd actually type. Body: my rules as concrete, checkable items (numbers, names, hex codes, examples), a "never" list, and a final self-check step. If you can create files, create the folder `<name>/SKILL.md`, zip the folder, and give me the zip. If not, give me the full file in one code block.

3. PROJECT INSTRUCTIONS (paste into my main project's instructions)
   Under 800 characters. The project's goal, audience, constraints, and which uploaded files to treat as the source of truth. Then list the files I should upload to the project.

4. CHECKLIST
   A 5-line checklist of where each piece goes, plus one line on turning on memory (Settings > Your Claude, "Generate memory from chats") if I want context carried between chats.

Rules for everything you write: be specific to my answers, no generic advice, no filler. If something I said conflicts, ask me before writing.

Start with Round 1.
```
