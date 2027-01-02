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

Read the AGENTS.md of the project first, and look for its documentation tools. Run them before you start, and don't redo by hand what they already check.

The lists below are examples to start from, not limits.

## Step 1: Set the scope

- Find the pages, for example in `docs/`, `doc/`, `src/*/doc/`, the READMEs of the packages and their bridges, and the examples.
- Compare each page with the code of the same version. When the docs live in another repository, such as symfony/symfony-docs, check out the matching branches of both.
- After a change, search for what it touched. Take the old names from the diff and search all the pages for them. Check the whole documentation only when the user asks for it, or before a release.

Skip the files that describe the past or that nobody edits:

- `CHANGELOG.md`, `UPGRADE.md` and the "before" part of an upgrade example;
- generated files, `vendor/` and `node_modules/`;
- test fixtures, and the instructions for agents.

Done when you have the list of the pages and the version of the code to compare them with.

## Step 2: Extract the references and check them

Look up each reference where the code defines it:

| Reference | Where to check it |
| --- | --- |
| Class, interface, attribute, `use` statement, `:class:` role | The file that declares it. |
| Method, `:method:` role, constant | The class, its parents, its interfaces and its traits. |
| Arguments of a constructor, a method or an attribute | The signature: names, order, types and required arguments. |
| Config option | The `Configuration` class or the `configure()` method of the bundle, and the code that reads the option. |
| Default value, unit or limit | The code that applies it. |
| Exception | The code that throws it, and any wrapper that catches or converts it. |
| Service id, container parameter, tag | The service definitions of the bundle. |
| Command and its options | The command class, or the output of `--help`. |
| Twig function, filter or block | The extension or the template. |
| Composer or npm package | The `name` in its `composer.json` or `package.json`. |
| Path of a file, link to an example, `:doc:` and `:ref:` targets | The file or the label. |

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

- it belongs to a dependency. Look in `vendor/`, or in the source of the version that the project allows;
- it is a namespace, not a class. Pages often link to one instead of listing its classes;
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
- Search the other pages for the same reference, and fix them together.
- When a fix needs new prose, follow `docs-writing`.
- Fix the oldest maintained branch where the page is wrong, unless the project says otherwise.
- Run the linter and the build of the docs, then check the new references as in step 2.
