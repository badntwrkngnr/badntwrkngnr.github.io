# Vinicius da Silva | Null Route

This repository contains the source code for a bilingual personal blog about networking, technology, and related professional experiences. The site is built with [Hugo](https://gohugo.io/) and the [PaperMod](https://github.com/adityatelange/hugo-PaperMod) theme.

The blog is available in Portuguese and English at [badntwrkngnr.github.io](https://badntwrkngnr.github.io).

## Built with

- Hugo
- Hugo PaperMod theme
- GitHub Actions
- GitHub Pages

## Project structure

```text
content/
  en/         English posts
  pt/         Portuguese posts
static/       Public assets such as images
layouts/      Custom Hugo layout overrides
archetypes/   Templates for new content
themes/       Hugo themes
public/       Generated site output
hugo.toml     Hugo configuration
```

## Requirements

- Hugo Extended 0.163.0 or newer
- Git
- Dart Sass is required for the project's Sass assets

The versions used by GitHub Actions are defined in [`.github/workflows/hugo.yaml`](./.github/workflows/hugo.yaml).

## Local development

Clone the repository with its theme submodule:

```bash
git clone --recurse-submodules https://github.com/badntwrkngnr/badntwrkngnr.github.io.git
cd badntwrkngnr.github.io
```

If the repository was already cloned, initialize the theme submodule with:

```bash
git submodule update --init --recursive
```

Start the local development server:

```bash
hugo server --buildDrafts
```

The site will usually be available at `http://localhost:1313/`.

Build a production copy:

```bash
hugo --gc --minify
```

The generated site is written to `public/`.

## Creating a post

Create a draft in one language:

```bash
hugo new content/pt/posts/post-name.md
```

Use the English content directory for English posts:

```bash
hugo new content/en/posts/post-name.md
```

Posts use Hugo front matter and can share the same `translationKey` to connect localized versions:

```yaml
---
title: "Post title"
slug: "post-name"
date: 2026-12-17
translationKey: "post-name"
categories: ["networking"]
draft: true
---
```

Set `draft: false` before publishing.

## Deployment

Deployments are automated by [`.github/workflows/hugo.yaml`](./.github/workflows/hugo.yaml). Pushing or merging changes into `main` builds the site and publishes it to GitHub Pages.

The workflow also supports manual deployment through GitHub Actions' **Run workflow** option.

## License

The blog content is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [LICENSE.md](./LICENSE.md) for details.
