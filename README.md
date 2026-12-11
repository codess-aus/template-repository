# template-repository

## Agent skills

Each skill lives in its own directory under `.github/skills/`, with a `SKILL.md`
and any supporting resources:

```text
.github/
|-- copilot-instructions.md
`-- skills/
    |-- immersive-story-pitch/
    |   |-- SKILL.md
    |   |-- references/
    |   |   |-- docs.md
    |   |   |-- engine-patterns.md
    |   |   `-- benchmark/
    |   |       `-- ... existing images and readme.md
    |   `-- scripts/
    |       `-- optional.md
    `-- another-skill/
        |-- SKILL.md
        |-- references/
        |   `-- .gitkeep
        `-- scripts/
            `-- .gitkeep
```

`immersive-story-pitch` contains the existing skill and its resources. Paths such
as `references/engine-patterns.md` are relative to that skill's directory.

`another-skill` is a placeholder, not a configured skill: its `SKILL.md` is
intentionally blank. Before using it, rename its directory and add YAML
frontmatter with a matching lowercase, hyphenated `name` and a `description`
explaining what the skill does and when to use it, followed by its instructions.

Only `SKILL.md` is required. The `.gitkeep` files keep otherwise empty resource
directories in Git; remove them when adding actual resources.

# Prompt to copy to skill to another repo from the new repo
Copy the complete .github/skills/immersive-story-pitch/ directory from the default branch of codess-aus/template-repository into the same path in this repository. Include all nested files, benchmark images, references, and scripts. Preserve relative paths, leave unrelated files unchanged, and open a pull request.
