# Posts

Add one Markdown file per post in this directory. Use a date-prefixed filename, for example `2026-11-27-my-post.md`.

Start each post with front matter:

```yaml
---
title: "My post title"
date: "2026-11-27"
excerpt: "A short summary shown in the posts index."
# Optional: click-through destination, for example a Substack article URL
externalUrl: "https://yourname.substack.com/p/your-post"
---
```

Write the article below the closing `---` using Markdown. Posts appear newest first. Add `externalUrl` when you want the listing entry to open an external article directly; omit it for a post hosted on this site. The filename date determines the local URL slug; `2026-11-27-my-post.md` is available at `/#/posts/my-post`.

Images and other downloadable assets can be placed in `public/posts` or another directory under `public`; refer to them from Markdown with root-relative paths such as `/posts/my-image.png`.
