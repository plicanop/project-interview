# Publishing and maintaining Project Interview

This document is for repository maintainers. It is not required by people who only want to install or use the skill.

## Repository layout

The installable skill is located at:

```text
skills/interview/
├── SKILL.md
├── references/
│   └── interview-method.md
└── templates/
    ├── PROJECT.md
    ├── TASKS.md
    └── DECISIONS.md
```

Keep `SKILL.md` at the root of the skill directory. Do not rename the directory without updating installation instructions and references.

## Local validation

Before publishing changes:

1. Check that `skills/interview/SKILL.md` exists and contains valid YAML frontmatter.
2. Confirm that `name` is `interview` and matches the directory name.
3. Check that every referenced file exists.
4. Test the skill in at least one supported agent.
5. Test a new interview, a resumed interview, and a concept review.
6. Verify that project records are not written before explicit concept approval.
7. Review the final diff to ensure no personal project data, credentials, or local paths were added.

The Agent Skills specification is documented at <https://agentskills.io/>.

## Publish to GitHub

The repository is intended to be published at `plicanop/project-interview`.

If setting up the remote for the first time:

```bash
git init
git add README.md docs skills .gitignore
git commit -m "Initial release: project interview skill"
git branch -M main
git remote add origin https://github.com/plicanop/project-interview.git
git push -u origin main
```

If the repository already exists locally, do not run `git init` or add a second remote. Commit and push the reviewed changes using the existing repository setup.

## Release checklist

- Update the skill and supporting references together.
- Keep installation instructions accurate for the default branch and repository path.
- Test the updated package before publishing.
- Add a GitHub release or tag when a versioned release is useful.
- Mention user-visible behaviour changes in the release notes.

## Scope of compatibility claims

Do not describe every Agent Skills-compatible host as fully supported without testing it. Distinguish between:

- **Format-compatible:** the host can load the Agent Skills directory structure.
- **Workflow-capable:** the host also provides workspace reading and file-writing tools.
- **Tested:** the current version has been checked against the project's interview and documentation workflow.

Model-provider compatibility is separate from host compatibility. Avoid naming a model provider as a requirement unless a genuine provider-specific dependency is introduced.
