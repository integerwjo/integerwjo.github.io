# integerwjo.github.io

Personal portfolio and blog, published with GitHub Pages at
**https://integerwjo.github.io/**

The entire site is a single static file: [`index.html`](index.html). There is no
build step and no framework to install.

## Updating content

All site content lives in the `DEFAULT_CONFIG` object near the top of the
script in `index.html` (search for `const DEFAULT_CONFIG`).

You can edit it directly on GitHub:

1. Open https://github.com/integerwjo/integerwjo.github.io/edit/main/index.html
2. Change the fields below.
3. Commit the change to `main` (the default commit message is fine).
4. GitHub Pages redeploys automatically in roughly a minute.

### Profile fields

| Field | Meaning |
| --- | --- |
| `brandName` | Text in the center nav polygon and footer |
| `authorName` | Name shown on the About page and in the page title |
| `githubUrl` | GitHub profile link |
| `email` | Contact email |
| `avatarUrl` | Optional avatar image URL (shown on the GitHub page) |
| `websiteUrl` | Optional personal website link |
| `aboutParagraphs` | Array of strings; each string is a paragraph |
| `theme` | `obsidian-dark`, `aphyr-light`, or `midnight-blueprint` |

### Posts

Posts are objects in the `posts` array. To publish a new one, add an object at
the top of the array:

```js
{
  id: "unique-slug",
  title: "Post title",
  date: "2026-12-11",
  tags: ["Concurrency", "Rust"],
  summary: "One-line summary for the index.",
  body: `Markdown body goes here.

## A heading

A paragraph with **bold** and \`inline code\`.

\`\`\`rust
fn main() {}
\`\`\`

> Block quote line.
> Another quote line.`
}
```

Supported Markdown: `## headings`, fenced code blocks, `> quotes`,
`**bold**`, and `` `inline code` ``. Posts are listed under "More Writing" and
the most recent/current post is shown first.

### Projects

Projects are objects in the `projects` array:

```js
{
  name: "Project name",
  stack: "Rust · Tokio",
  url: "https://github.com/...", // optional
  desc: "Short description."
}
```

They appear on both the Projects page and the GitHub page.

## Notes

- The `#/admin` editor was removed. Theme choice is still remembered in the
  visitor's browser, but all content always comes from `index.html`.
- The previous site is preserved under [`old-site/`](old-site/).
- Preview locally by opening `index.html` in a browser, or run
  `python3 -m http.server` in this folder.
