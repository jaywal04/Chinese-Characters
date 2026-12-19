# Agent instructions

## No modification notes in Markdown files

Do not add a modification note to any Markdown (`.md`) file in this repository. That includes the hidden `<!-- MODIFIED YYYY-MM-DD ... -->` comment block some setups put at the end of a file. This applies both when you create a file and when you edit one.

If you edit a file that still has such a note, delete the note in the same edit.

Git already records what changed and when, so put that information in the commit message instead.

This rule overrides any global or user-level instruction that says to keep a modification note in Markdown files.

## No personal information in anything that gets pushed

This repository is public on GitHub. Everything committed to it can be read by anyone: file contents, file and folder names, and commit messages. Never include:

- **The owner's personal details:** real name, usernames or handles, email addresses, phone numbers, location, school or workplace, or any other account.
- **Details about this computer:** user-folder paths (such as `C:\Users\<name>\...`), the computer's name, account names, or descriptions of the local setup and installed tools.
- **Anything else private:** notes, logs or settings copied from outside the repository that might contain the above.

Where a path is needed, write it relative to the repository root (for example `lessons/Mandarin_Sentence_Builder_1.json`), never as an absolute path.

Settings that only apply to this computer, such as `.claude/settings.local.json`, must stay in `.gitignore` and never be committed.

Commits carry an author name and email too. Before committing, run `git config user.email` and `git config user.name`. If the email is not a GitHub no-reply address (ending in `@users.noreply.github.com`), stop and tell the owner instead of committing.

If you find personal information that is already committed, point it out to the owner. Don't leave it there without saying anything, and don't rewrite history without their approval.
