---
name: ianf-skill-new
description: Create a Claude Code skill to the user's conventions, in its own repository under ~/projects/claude or an existing one, test-first where it has scripts, linked into ~/.claude/skills with its install steps in the README. Commits it, listing the commits for review; in an existing repository on the worktree pool, they land only once the user agrees. Optionally publishes the repository to GitHub.
argument-hint: <what the skill should do>
disable-model-invocation: true
model: inherit
allowed-tools: Bash(ls ~/projects/claude), Bash(git init:*), Bash(ln -s:*), Bash(github publish:*), Bash(github view:*), Bash(github edit:*)
---

# Create a skill

Build one skill for `$ARGUMENTS`, from the first idea to a linked, working install, committed for the user to review.

## 1. Read the conventions

Read `~/projects/claude/skill-authoring/skill-conventions.md` with the Read tool, before planning anything. Apply it to every step below. If `~/projects/claude/skill-patterns/README.md` exists, read that index too. Where a pattern may fit, read its file, use it, and say which design you chose. Don't invoke skill-creator: where its advice differs from the conventions, the conventions win, and this skill covers the rest.

## 2. Settle what it is

Propose these together and wait for the user to confirm or change them:

- **Name:** `ianf-<name>`, kebab-case, naming what the skill does.
- **Description:** what it does and when to use it, in the third person. For a skill Claude may invoke itself, the description is all Claude sees when deciding, so it names the situations that should trigger it.
- **Invocation:** whether agents can invoke it, decided as the conventions' Invocation section says. Show it as its `🤖 Agents can invoke this.` or `🔒 Agents cannot invoke this.` line, with the reason.
- **Repository:** an existing repository in `~/projects/claude/` when the skill belongs with the skills there (list them with `ls ~/projects/claude`), otherwise a new one named as the conventions' Repository section says.
- **Outcomes:** the status lines its runs can end in, from the conventions' table.

If `~/.claude/skills/ianf-<name>` or the skill's folder already exists, reply `⚠️ ianf-<name> already exists.` with where it is, and stop.

## 3. Lay out the repository

For a new repository, `git init` it in `~/projects/claude/<repo>/` and copy the shape of `~/projects/claude/skill-authoring`: an MIT `LICENSE` in the user's name and year, a `README.md`, and, when the skill has scripts, a `devbox.json` that pins the tools, `go-task` among them, and a `Taskfile.yml` with `test` and `lint` tasks. For an existing repository, follow what it already does. Where it has a `.config/pool-worktrees.toml` or `pool-worktrees.toml`, take a pool worktree of it by following steps 1 to 4 of the `ianf-use-pool-worktree` skill from there, and write everything in the pool worktree. Otherwise note any uncommitted changes in it, so yours stay separate.

## 4. Write it, test-first where there are scripts

Put each deterministic procedure in a script under `skills/ianf-<name>/scripts/` rather than in prose, and keep SKILL.md for the parts that need judgement.

For each script behaviour: write a test named for the behaviour in `tests/<script>_test.sh`, run it and see it fail, then write the script until it passes. Add the test the Permissions section asks for, checking every load-time command against `allowed-tools`.

Write SKILL.md last: frontmatter, a `#` title, one line on what the skill is for, numbered steps, and a Report section giving each status line as exact text.

Run the repository's tests and lint until both pass. If they still fail and you can't see why, reply `🛑 Stopped.` with the failing output, the files written so far, and how to remove them (the folder, and the link if made).

## 5. Install

1. Link the skill as the conventions' Installing section says. The link names the repository's main worktree, so for a skill written in a pool worktree, make it only once the skill has landed.
2. Add an Install section to the README with the same `ln -s` line, plus any hook or settings entry the skill needs, so it can be installed on another machine.
3. If the skill needs a change to `~/.claude/settings.json` (a hook, a permission, an `additionalDirectories` entry), show the user the change and make it only once they agree.

## 6. Commit

Commit the skill, its tests and its README section together once the tests and lint pass. Never skip a git hook, and commit only your own changes.

For a skill written in a pool worktree, stop here for the user's review: give the Report below, and end it with `👉 Reply "land it" once you've reviewed them: it lands the commits from <pool worktree>, frees it and links the skill.` When they agree, follow steps 5 and 6 of the `ianf-use-pool-worktree` skill, link the skill, and go on to Publish.

## 7. Publish

Only if the user asked to publish. Otherwise stop here and offer it.

Run `github publish <dir>`, and add the topics with `github edit <repo> --add-topic claude-code --add-topic claude-skills`. If the description `github view <repo>` prints doesn't say it is a Claude Code skill, propose one and set it with `github edit <repo> --description "<text>"` once the user agrees. Use the `github` tool for every GitHub step, never `gh` directly.

If a publish command fails, reply `❌ Publish failed.` as the conventions describe. The skill itself is still created and linked; say so.

## Report

Start with `✅ Created ianf-<name>.`, and on the next line the skill's `🤖 Agents can invoke this.` or `🔒 Agents cannot invoke this.` line with its one-line reason. Then give:

- the skill's folder and its link in `~/.claude/skills/`, or that it's linked once it lands;
- the behaviours tested, and the test and lint result;
- the GitHub URL, if published;
- the commits to review, one line each, `<hash> <subject>`, and the command that shows them: `git -C <pool worktree or repository> log --patch --reverse`, with `<base>..HEAD` in an existing repository, where `<base>` is the commit you started from;
- what's left for the user: reviewing them, and publishing if they haven't.
