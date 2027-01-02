---
name: docs-check
description: >
  Check that existing documentation still matches the code, in any project.
  Looks for classes, methods, config options, commands, packages, file paths
  and defaults that changed or disappeared, and reports them with evidence.
  Use before a release, after a rename, a removal or a deprecation, when a user
  reports a wrong example, or when the user says "check the docs" or "are the
  docs up to date". To write or rewrite a page, use docs-writing instead.
---

# Checking documentation against the code

Documentation breaks silently. A rename leaves the old name in a page, and no test fails. This skill finds such references and proves that they are wrong.

Report the findings by default. Edit the docs only when the user asks for it. Never commit, push or open a pull request without being asked.

The project decides where its docs live and how it validates them. When its rules disagree with this skill, the project wins.

The lists below are examples to start from, not limits.

## Step 1: Find out how the project documents

Read the AGENTS.md, the contribution rules and the CI workflows, and answer three questions:

- **Where are the docs?** They can be in `docs/`, in a `doc/` directory per package, in the READMEs, or in another repository.
- **What do they describe?** Count the kinds of references in a few pages. The docs of a PHP library name classes and config options. The docs of a frontend package name Twig components, Stimulus controllers and JavaScript events, and a check of the PHP classes finds almost nothing there.
- **What does the CI check?** A style linter such as DOCtor-RST doesn't know the code. A build finds broken `:doc:` and `:ref:` targets, but it accepts a `:class:` role for a class that doesn't exist. Run these tools, and don't redo by hand what they check.

Then set the scope:

- **The docs are in the repository.** Compare them with the code of the same checkout.
- **The docs are in another repository.** Check out the branch of the docs that matches the branch of the code. Check the READMEs in the code repository too. Report which repository each finding belongs to, because the fix is a separate pull request there.
- **After a change**, take the names that the diff removes or renames, and search all the pages for them, in both repositories. Check the whole documentation only when the user asks for it, or before a release.

Skip the files that describe the past or that nobody edits:

- changelogs, upgrade notes, and the "before" part of an upgrade example;
- generated files, `vendor/` and `node_modules/`;
- test fixtures, and the instructions for agents.

Done when you have the list of the pages, the version of the code to compare them with, and the kinds of references to check.

## Step 2: Extract the references and check them

Start with the kinds of references that the project uses most. Look up each one where the code defines it:

| Reference | Where to check it |
| --- | --- |
| Class, interface, attribute, `use` statement, `:class:` role | The file that declares it. |
| Method, `:method:` role, constant | The class, its parents, its interfaces and its traits. |
| Arguments of a constructor, a method or an attribute | The signature: names, order, types and required arguments. |
| Config option | The `Configuration` class, or the `configure()` method of the bundle or its extension, and the code that reads the option. |
| DSN and its options | The transport factory of the bridge. |
| Default value, unit or limit | The code that applies it. |
| Exception | The code that throws it, and any wrapper that catches or converts it. |
| Service id, container parameter, tag | The service definitions of the bundle. |
| Command and its options | The command class, or the output of `--help`. |
| Twig function, filter, tag or block | The extension or the template. |
| Twig component and its props | The class with `#[AsTwigComponent]`, or the `{% props %}` tag of the template. |
| Stimulus value, target or action, `data-*` attribute | The `static values` and `static targets` of the controller, in the TypeScript source. |
| JavaScript event and its payload | The `dispatch()` call in the controller. Its prefix can differ from the name of the controller. |
| Composer or npm package | The `name` in its `composer.json` or `package.json`. |
| Model, provider feature | The model catalog of the bridge. |
| Path of a file, link to an example | The file. |

A script can extract the class names and the paths and check that they exist. Validate the script before you trust its result. Give it a reference that you know is wrong, and watch it fail.

A reference that exists can still be wrong. Read the examples too, and check that:

- the config has an effect, since some options are ignored when another one is set;
- the example uses no deprecated code;
- the lists are complete. When a page says "only", "all", "currently" or "the following", search the code for the whole family;
- two pages don't give different values for the same option.

Run the examples that need no credentials. Ask before you call a paid service.

Done when each reference in the scope is confirmed, wrong, or listed as not checked.

## Step 3: Rule out the false positives

Before you report a reference as missing, check whether:

- it belongs to another package, even in the same namespace. For example, `Symfony\Component\Panther` and `Symfony\Component\Mercure` are not in symfony/symfony. Look in `vendor/`, or in the source of the version that the project allows;
- it is a namespace or a function, not a class. Pages often link to a namespace instead of listing its classes, and `use function` imports names such as `Symfony\Component\String\u`;
- it is an example name, for example in the `App\` or `Acme\` namespace;
- it is created at runtime, such as a class alias, a magic method or a generated service id;
- it exists on another maintained branch. The page can then be right on that branch;
- the code is wrong and the page is right. When the code changed by accident, report a bug, not a documentation problem.

Find the commit that removed or renamed the reference, for example with `git log -S`. It proves the finding, and it often names the replacement.

Done when each finding has its evidence in the code.

## Step 4: Report

Group the findings by page, and start with the ones that break the setup of a reader. For each one, give:

- the file and the line;
- what the page says;
- what the code says, with the file and the line;
- the correction, or a question when several corrections are possible.

End with the number of pages checked, and with what you did not check and why. When nothing is wrong, say so.

## Step 5: Fix, when asked

- Change only the wrong reference, and the sentences that depend on it. Don't rewrite the page on the way.
- Search the other pages for the same reference, and fix them together. Regenerate the committed files that are built from the pages.
- When a fix needs new prose, follow `docs-writing`.
- Fix the oldest maintained branch where the page is wrong, unless the project says otherwise.
- Run the linter and the build of the docs, then check the new references as in step 2.
