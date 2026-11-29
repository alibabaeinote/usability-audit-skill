# Maintainer publishing workflow

Apply only after an explicitly authorized change to this personal skill, never during an ordinary UI inspection. The owner authorized updating the GitHub mirror with every skill update on 2026-11-29. This rule is an agent-run completion workflow; it does not install a daemon, scheduled task or filesystem watcher.

## Fixed destination and boundaries

- Repository: `alibabaeinote/usability-audit-skill`; verify the authenticated account and current repository before writes.
- Distributable folder: `skills/usability-audit/` containing SKILL.md, referenced resources, assets and agents metadata.
- Human docs at repository root: README.md, README.fa.md, CHANGELOG.md and CONTRIBUTING.md.
- Mirror only this skill and relevant documentation. Do not copy the personal-skills repository, private source-document URLs, session metadata, credentials, client research, audit reports or screenshots.
- Retain the repository's existing visibility and license unless separately authorized to change them. Do not call a private repository public or an unlicensed repository open source.

## Required update transaction

1. Read current personal skill and current GitHub versions of files to change. Preserve unrelated upstream edits, files and license choices. Resolve drift explicitly; do not overwrite newer content from a stale local export.
2. Update the skill in its canonical personal-skills checkout using the skill-creator workflow. Keep the `usability-audit` name and stable criterion IDs. Bump semantic version in Revision and CHANGELOG together; use major for incompatible changes, minor for compatible capability additions and patch for editorial fixes.
3. Validate frontmatter, metadata paths, local Markdown links, protocol consistency and release version. If behavior changes, perform a relevant scoped evaluation and state its real limits. Do not claim real-user or cross-client validation from structural checks.
4. Save and verify the personal-skill update through its normal persistence workflow.
5. Export the complete distributable folder to the fixed GitHub path. Include newly referenced files. Update both READMEs when capabilities/install/output behavior changes and add an accurate changelog entry. Keep maintainer workflow references present so the exported package has no broken links.
6. Write through an available authorized GitHub connector or authenticated CLI. For file writes fetch each current blob SHA before replacement; create new paths explicitly. For a tree commit preserve the current base tree and unrelated paths, and use an expected-head lease. Do not force-push or recreate the repository from a guessed file list.
7. Read the changed GitHub files back and compare their contents with the intended export, including version and relative references. Record the final commit or verified file links. A successful local commit alone does not mean the GitHub mirror is updated.
8. Report personal-skill and mirror outcomes separately if either fails. Preserve the completed update and say what remains pending; never claim automatic synchronization succeeded when access or tools prevented it. On a later authorized update, reconcile pending drift before publishing the new version.

Future edits made outside an agent following this workflow are not automatically detected. Do not promise continuous background synchronization without an actual separately configured trigger and authorized credentials.
