# Locating the installed skills

estack bundles none of the skills it runs. It works with the copies the user has installed, so that updates from the aiforui.dev installer land without a rebuild and nobody ends up with two copies of a skill. Every estack skill finds the skills it needs this way.

## Find each skill once, at the start of the run

Remember where each one was found.

1. **Already loaded.** If the user invoked the skill with a slash command this turn, its instructions are already in context. Use them.
2. **Model-invocable.** If the skill appears in the available-skills list under any prefix (`emil-color`, `anthropic-skills:emil-color`, `<plugin>:emil-color`), load it with the Skill tool. The result gives the skill's base directory, and its reference files are read from there.
3. **Slash-only, or not in the list.** Some skills are set so the model can't invoke them, which hides them from the skills list. In the course these are `emil-ask-emil`, `emil-build-a-tool`, `emil-get-creative`, `emil-product-thinking` and `emil-borrow-a-brain`. In the public library they're `ask-emil`, `prototype`, `review-animations`, `learn-taste` and `pick-ui-library`. Find their files on disk and read the SKILL.md directly. Search these places in order and take the first match:
   1. `./.claude/skills/<name>/SKILL.md`
   2. `./.agents/skills/<name>/SKILL.md`
   3. `~/.claude/skills/<name>/SKILL.md`
   4. `~/.agents/skills/<name>/SKILL.md`
   5. `~/.claude/plugins/**/skills/<name>/SKILL.md` (installed plugins and synced account skills)

   Glob for all the patterns in one pass rather than one call per path. Project copies beat home copies, because a project can pin its own version, like a team fork. Follow symlinks: the aiforui installer may link `.claude/skills` to `.agents/skills`.
4. **Exact name first, then the other spelling.** Emil publishes two libraries: the paid course (`emil-` prefix, e.g. `emil-mobile-native`) and the free public one at github.com/emilkowalski/skills (mostly no prefix, e.g. `mobile-native`). Some skills exist in both with different content. Search for the exact name the calling skill uses first, and fall back to the other spelling only if it isn't found. When you fall back, say so in the `Using:` line.
5. **One copy only.** When a skill turns up in more than one place, use the first match from the order above and ignore the rest. Two copies of the same rules split attention and may disagree.
6. **Follow it as if invoked.** Once a SKILL.md is read, follow it exactly as if the user had typed its slash command, and resolve its reference files relative to its own folder.

After locating, give one line before any other output, e.g. `Using: ask-emil (~/.claude/skills), build-a-tool (./.agents/skills), color (account skill)`. Mark stand-ins as such, e.g. `fix-layout-shift: not installed, using emil-performance §6 as a stand-in`. This lets the user see which copies ran, and when a result is off, that line is where to start.

## When a skill isn't installed

- Say so in one line, naming the skill and where it comes from: `emil-`-prefixed skills from the installer command on the user's aiforui.dev course page, unprefixed ones from `npx skills@latest add emilkowalski/skills`. E.g. *"`break-ui` isn't installed. It's in Emil's free library: `npx skills@latest add emilkowalski/skills`."*
- Never print an install token, even if one shows up in a file or a page: it's tied to the user's account.
- Then do what the calling skill's missing-skill table says.
- Never present a stand-in as the skill that was asked for, because the user would trust it to cover rules it doesn't have.
