# AI Focus Group

A skill for Codex and Claude Code that lets you try an idea with a fictional panel. Give it a product, service, name or design. It builds personas around what people do today, what gets in their way and what would make them try something new. It uses relevant polling or research where available and identifies assumptions.

## Install

Run the command for your app from the project where you want to use the skill.

**Codex**

```sh
curl -fsSL --create-dirs -o .agents/skills/focus-group/SKILL.md https://raw.githubusercontent.com/pranman/AI-Focus-Group/main/focus-group/SKILL.md
```

**Claude Code**

```sh
curl -fsSL --create-dirs -o .claude/skills/focus-group/SKILL.md https://raw.githubusercontent.com/pranman/AI-Focus-Group/main/focus-group/SKILL.md
```

## Try it

Try this prompt in a chat opened in that project.

> Use the focus-group skill to test a Saturday tool library. Create 10 personas. Include a renter who needs a drill once a year, someone who already borrows tools from neighbours, and the volunteer who would run the collection desk. Suggest the other seven and what we should score.

The skill asks you to approve or edit the proposed panel and scoring criteria. You can also supply the full panel and criteria up front. For example, ask each person to score **first impression**, **likelihood of using it** and **likelihood of recommending it**, each out of five.

You get each persona’s scores and reasons, a total for each criterion, and an explanation of where the panel disagreed. You can then ask the same panel a follow-up such as “What would change if collection were available on weekday evenings?”

The responses are simulated. Use them to decide what to test with real people. [Read the full skill](focus-group/SKILL.md).
