# Symfony Skills

Agent skills that the maintainers of Symfony, Twig, the polyfills, Symfony UX
and Symfony AI use across these projects.

| Skill | What it does |
| --- | --- |
| [pr-review](skills/pr-review/SKILL.md) | Reviews a pull request rigorously and makes it merge-ready, in any project. |
| [pr-merge](skills/pr-merge/SKILL.md) | Merges a reviewed pull request the way the Symfony core team does, with one merge commit that archives the discussion. |
| [public-api](skills/public-api/SKILL.md) | Names, changes, deprecates and removes public API without breaking users, following the Symfony backward compatibility promise. |
| [docs-writing](skills/docs-writing/SKILL.md) | Writes user documentation that is correct and easy to read, in the style of the Symfony docs. |
| [docs-check](skills/docs-check/SKILL.md) | Finds the places where existing documentation no longer matches the code. |
| [security-triage](skills/security-triage/SKILL.md) | Decides whether a report is a vulnerability, a hardening or not a security issue. |
| [security-variant-analysis](skills/security-variant-analysis/SKILL.md) | Looks for other ways to reach a flaw that a fix doesn't cover. |
| [security-advisory](skills/security-advisory/SKILL.md) | Takes a vulnerability from its private report to a published advisory and CVE Record. |

To report a vulnerability, follow https://symfony.com/security. Never open an
issue or a pull request here for that.

The rules of a single project stay in the repository of that project, in its
AGENTS.md or in its own skills. For example, `pr-review` contains the method,
and symfony/symfony has the rules on its branches, its CHANGELOG files and its
CI. The rules of the project win over the skills of this repository.

## Install

Install the skills once, in your home directory. They then work in the checkout
of any project, on any branch:

```bash
npx skills add symfony/skills -g
```

You can also clone this repository and link the skills in the directory of your
agent:

```bash
git clone https://github.com/symfony/skills.git symfony-skills
for skill in "$PWD"/symfony-skills/skills/*/; do ln -s "${skill%/}" ~/.claude/skills/; done
```

The scripts need PHP 8.1 or higher, and the [GitHub CLI](https://cli.github.com/)
with your account logged in. `pr-merge` pushes with your credentials, so read
the changes of its script before you update.

## Projects that copy these skills

Some projects keep a copy of a skill in `.agents/skills/`. Contributors then get
the skill with the code, without installing anything. `skills-lock.json` tells
which commit the copy comes from.

| Project | Branch to update | Copied skills |
| --- | --- | --- |
| [symfony/symfony](https://github.com/symfony/symfony) | 7.4 | `pr-review`, `public-api` |
| [symfony/ux](https://github.com/symfony/ux) | 3.x | `pr-review`, `public-api` |
| [symfony/ai](https://github.com/symfony/ai) | main | `pr-review` |
| [twigphp/Twig](https://github.com/twigphp/Twig) | 3.x | `pr-review` |

Never edit a copy. Change the skill here instead. Every Monday, a workflow in each
project opens a pull request with the changes of the week. If the previous pull
request is still open, the workflow updates it. Check whether the AGENTS.md of the
project needs a change too, then merge the pull request like any other.

If you don't want to wait for Monday, run the workflow by hand from the "Actions"
tab of the project. You can also run this command in the project and open the pull
request yourself:

```bash
npx skills update -p -y
```

When a project has several maintained branches, update the oldest one that has the
copy, then merge it up.

To add a copy to a project, run this command. Then put the rules of the project in
its AGENTS.md, and add the project to the list above:

```bash
npx skills add symfony/skills --skill pr-review -p -a codex -y
```

Then add this workflow to the default branch of the project, for example in
`.github/workflows/update-skills.yml`:

```yaml
name: Update the shared agent skills

on:
    schedule:
        - cron: '23 6 * * 1'
    workflow_dispatch:

permissions: {}

jobs:
    update-skills:
        permissions:
            contents: write
            pull-requests: write
        uses: symfony/skills/.github/workflows/update-copies.yml@main
        with:
            branch: '7.4' # the branch to update
```

The settings of the project must allow GitHub Actions to create pull requests.

Copy only the skills that contributors need. Maintainers install the other ones
in their home directory.

## Contribute

When a skill misses something that you learned, open a pull request. Keep the
skills short, and introduce their lists as examples.

A skill works for every project. When a step only applies to some projects, say
which ones. When a rule only makes sense in one project, add it to that project
instead.

This repository is public. Never add a lesson from a security report before its
advisory is published, even when you don't mention the report. An example or a
hint can be enough to find the flaw.

## License

The skills are released under the [MIT license](LICENSE).
