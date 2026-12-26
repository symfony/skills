# Symfony Skills

Agent skills that the maintainers of Symfony, Twig, the polyfills, Symfony UX
and Symfony AI use across these projects.

| Skill | What it does |
| --- | --- |
| [pr-review](skills/pr-review/SKILL.md) | Reviews a pull request rigorously and makes it merge-ready, in any project. |
| [pr-merge](skills/pr-merge/SKILL.md) | Merges a reviewed pull request the way the Symfony core team does, with one merge commit that archives the discussion. |
| [public-api](skills/public-api/SKILL.md) | Names, changes, deprecates and removes public API without breaking users, following the Symfony backward compatibility promise. |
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
