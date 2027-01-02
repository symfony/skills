---
name: docs-writing
description: >
  Write or edit user documentation in the style of the Symfony docs, in any
  project. Covers what to document and what to leave out, how to verify each
  claim in the code, the structure of a page, and plain English for readers who
  are not native speakers. Use when writing or rewriting a documentation page,
  a README or a cookbook, when documenting a new feature, and when reviewing a
  documentation change. Use it also when the user only says "document this" or
  "make this readable". To look for outdated references in existing pages, use
  docs-check instead.
---

# Writing documentation

The readers come from all over the world. Many read English as a second language. Write so that they understand each sentence on the first read, and so that each instruction works when they follow it.

The project decides the conventions, such as the format, the heading case, the line length, the target branch and the tools to run. Read its AGENTS.md, its contribution rules and a few neighboring pages first. When they disagree with this skill, the project wins. When the project doesn't say, follow the [documentation standards of Symfony](https://symfony.com/doc/current/contributing/documentation/standards.html).

The lists below are examples to start from, not limits.

## Get the content right first

A fluent text hides its errors, from the author and from the reviewers. Before you polish a sentence, make sure that it's true and that the reader needs it.

- Trace each value to the code. That means each option, default, class, method, exception and command. Find the line that reads the option or throws the exception. The name of an option or the description of a PR proves nothing.
- Run each example and load each config block. When you can't, for example without an API key, tell the user which ones you didn't run.
- Don't infer how one bridge, adapter or driver behaves from another one. Check each one that the text covers.
- Don't build a list from the diff. Before you write "only", "all", "currently" or "the following", search the code for the whole family, such as all the classes that implement the interface. A PR that touches three of ten stores easily leads to a page that names three. When the list will grow, link to the namespace or describe the rule instead.
- Give rules before reasons. Each option needs its default, its unit and its limits. Cut an explanation of the design when it gives the reader nothing to do or to decide.
- Document the usage, not the internals or the history. When a sentence would not change what the reader does, move it to the description of the PR. Words like "now", "new", "as before" and "previously" often announce such a sentence. Version directives and upgrade notes are the exception.
- Say it once. Search the docs for the class or the option before you write. When another page explains it, link to that page. Copies drift apart.
- Leave out what the reader knows or finds alone, such as basic PHP, self-explanatory errors and complete lists of methods.
- Claim only what you verified. Link to the source of a rule that comes from a specification or a provider. Don't promise performance, savings or security without a proof.

## Put it in the right place

- Find out where the project keeps its docs. Some projects want them in the same pull request as the feature. Others keep them in another repository, and need a second pull request there.
- A reference page says what something is, and follows the structure of the software. A cookbook reaches a goal, and follows the problem of the user. Don't mix them. Some projects, such as symfony/symfony-docs, don't accept cookbooks.
- Add to the page that already covers the topic before you create a new one. Don't insert a section in the middle of another one, or after the closing links.
- Go from the basics to the configuration, then to the extension points, then to testing and debugging.

## Build a section

1. Say why and when to use the feature, in one or two sentences. Start from the situation of the reader. Don't repeat the title.
2. Show a small, realistic example early. Introduce it with a sentence that says what it does.
3. Say what the reader will see, then the edge cases, then how to change the behavior.
4. Stop when the content ends, without a summary.

When you introduce a concept, show the need first. Then name the concept in one sentence, with a concrete example, and show the code. This is how the Messenger docs do it: "A transport is capable of sending messages (e.g. to a queueing system) and then receiving them via a worker."

Name a section after the task of the reader, such as "Storing the Conversation History". Avoid "Understanding ..." and titles that try to be clever.

## Write the examples

- Use realistic names, such as `Acme`, `example.com`, `$userMessage` or an order lookup. Avoid `foo`, `bar` and `demo`.
- Include the `use` statements that the example needs, and define each variable. Fold the rest with `// ...`.
- Show the best way only. Mention the other ways in a sentence or a note.
- Never use deprecated code in an example, except to show an upgrade.
- Put the details in short comments, next to the line they describe:

  ```yaml
  # multiplier applied to the delay on each retry
  # (e.g. with a 1000 ms delay, a 2 multiplier means: 1s, 2s, 4s, ...)
  multiplier: 2
  ```

## Write plain sentences

- Talk to the reader. Write "you", and use the imperative for the actions. Avoid "we", "let's" and "the developer".
- Put one idea in a sentence, and aim for 10 to 20 words. Split a sentence that has a dash, a semicolon or a long parenthesis. Most paragraphs need one to three sentences.
- Say who does what. "The agent calls the tool" is better than "The invocation of the tool is performed".
- Use common words, such as use, create, pass, run, return and store. Avoid idioms, metaphors and jokes. They don't translate.
- Say what happens. Add "not X" or "rather than X" only when readers really expect X.
- Use one name for each concept, on every page, and take the name from the code or the specification. Define it before its first use. Don't bring in words that you made up while writing the code.
- Replace praise with facts. Words like "powerful", "robust", "seamless" and "flexible" say nothing. A default, a limit or a number does.
- Don't belittle the reader with "simply", "just", "easy", "obviously" or "of course".
- Drop the phrases that announce a sentence, such as "It's important to note that".
- Use bold and italics rarely. A list where each item starts with a bold label is often a set of paragraphs or code comments in disguise.

Plain prose is the goal. Don't make a text fancier to make it look less like AI.

## Use admonitions with care

A note, a tip or a warning has one to three short sentences. A warning gives the cause, the symptom that the reader will see, and the fix:

> ``x-max-priority`` cannot be changed on an existing RabbitMQ queue. Messenger will fail to auto-setup, and priorities won't work. Create a new queue instead.

When an admonition grows, turn it into a section. Don't mention a concept there before the page explains it.

## Before you hand it over

- Read the whole page from the top, as a newcomer, not only your change. Check the order of the sections, and that the first example follows the rules given later.
- Search the other pages for the feature, and fix what your change contradicts.
- Check each claim again that has a number, a default, or a word like "only", "all" or "always".
- Cut it once more. Reviewers ask for shorter docs more often than for longer ones.
- Run the documentation tools of the project, such as its linter and its build.
- Tell the user what you verified, and what you could not.
