# Contributing to the OSS in Business Guide

Thanks for wanting to help with the OSS in Business Guide! The TODO Group's OSS in Business Working Group writes it, and anyone can join in. You don't have to work at a TODO Group member company, and you don't have to write code. We'd especially love to hear from people in finance, procurement, legal, and product.

## Where we work

Most of our work happens in GitHub [issues](https://github.com/todogroup/ospology/issues?q=is%3Aissue%20is%3Aopen%20label%3Aoss-in-business-guide) and pull requests in this repository. We talk about ideas in issues and review text in pull requests, so anyone can follow along.

We also meet every other Monday. The next call is on the [community calendar](https://todogroup.org/community/meetings/). For quick questions, say hi in `#wg-oss-in-business` on the [TODO Group Slack](https://join.slack.com/t/thetodogroup/shared_invite/zt-2w71kclgx-JOUB4LTXIuVEKehkJk7V0w). If we decide something on a call or in Slack, we write it down in the issue or pull request it's about.

## How to contribute

1. **Find or open an issue.** Have a look at the [open issues](https://github.com/todogroup/ospology/issues?q=is%3Aissue%20is%3Aopen%20label%3Aoss-in-business-guide). To suggest a new chapter, a change, a case study, or a useful link, [open a new issue](https://github.com/todogroup/ospology/issues/new?template=oss-business-guide.yml).
2. **Let us know you're on it.** Leave a comment on the issue, so two people don't end up writing the same section.
3. **Open a pull request.** Make a copy of the repository (a fork), make your changes on a branch, and open a pull request that links to the issue. Smaller pull requests are easier to review. If a big change touches many files, use one issue to keep track of all its pull requests. Not done yet? Open a draft pull request and ask for early feedback.
4. **Review and merge.** The group reviews pull requests on GitHub, and talks about them on a call when needed. Once the group broadly agrees, the pull request is merged, as the [charter](CHARTER.md#workflow) describes.

Please sign off your commits (`git commit -s`), since every pull request is checked for a [DCO](https://developercertificate.org/) sign-off.

Reviewing other people's pull requests helps a lot too. Comments, suggestions, and questions are all welcome.

## How the guide is organized

The [table of contents](https://ossbusinessguide.todogroup.org/010-toc/) shows what's planned and what still needs writing.

Each chapter is a Markdown file in [`content/en`](content/en). The lines between the `---` marks at the top (the front matter) set the chapter's title and its `weight`. Chapters are shown in order of weight. We try to keep the number at the start of the file name the same as the weight:

```markdown
---
title: Open source and digital sovereignty
weight: 80
---
```

Diagrams are written as text in the chapter files, using [Mermaid](https://mermaid.js.org/), so you can edit them like any other text. A few visuals, like the statistics, timelines, and cycles, use the small templates (shortcodes) in [`layouts/_shortcodes`](layouts/_shortcodes).

To preview the guide on your own computer, see the [README](README.md#previewing-the-guide-locally).

## Writing tips

- **Write for business readers.** The guide is for people who explain open source to finance, procurement, legal, and leadership. Use plain words and explain technical terms. If you use a term readers might not know, add it to the [glossary](content/en/120-glossary.md).
- **Back up your claims.** Link to sources for facts, figures, and examples.
- **Don't advertise.** Don't promote a company, product, or service.
- **Be honest about the downsides.** Open source isn't always the right answer, and it's fine for the guide to say so.
- **Mark what's unfinished.** Leave a `TODO:` note where text still needs writing, so someone else can pick it up.

## License and Code of Conduct

The guide is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). By contributing, you agree that anyone can reuse, change, and share your work under that license, as long as they give credit. The [charter](CHARTER.md) has the details.

Everyone taking part follows the [TODO Group Code of Conduct](https://todogroup.org/about/code-of-conduct/).
