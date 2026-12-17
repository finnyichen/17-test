# Carrd Blog Template

## 1. Add a Post

1. Open the `posts/` folder in your GitHub repository.

   **Tip:** The folder already contains a sample post. To use it as a starting point, click the pencil icon to edit it, replace the sample content with your own, and click **Commit changes** to save.

2. To create a new post instead, click **Add file → Create new file**.

3. Name your file after your post title using lowercase letters and hyphens, such as `my-first-post.md`. **The `.md` extension is required.**

4. Copy the following template into your file and replace the example values with your own:

  ### Required Fields

```yaml
---
title: "My First Post"
slug: "my-first-post"
date: "2026-10-27"
---

Write your article here.
```

- `title`: Your post title.
- `slug`: A unique name used in the post URL. Each post must have a different slug.
- `date`: The post date in `YYYY-MM-DD` format. This does not schedule publication.

### Optional Fields

```yaml
cover: "https://example.com/cover.jpg"
excerpt: "A short introduction to my post."
author: "John Doe"
author_url: "https://example.com"
icon: "https://example.com/avatar.jpg"
```

- `cover`: Cover image URL. Optional; omit if not needed.
- `excerpt`: Short summary shown in the post list. Optional; an excerpt is generated automatically if omitted.
- `author`: Author's name. Optional; defaults to your GitHub profile name or username. Set to `null` to hide or enter a custom name to override.
- `author_url`: URL linked to the author name. Optional; defaults to your GitHub website or profile URL. Set to `null` to hide or enter a custom URL to override.
- `icon`: Author avatar or icon. Optional; defaults to your GitHub profile avatar. Set to `null` to hide or enter a custom image URL or emoji to override.

5. Click **Commit changes** to save your post. It may take a few minutes for your post to appear on your Carrd website.

## 2. Deleting a Post

1. Open the `.md` file you want to delete in the `posts/` folder.
2. Click the three-dot menu (`...`) in the top-right corner and select **Delete file**.
3. Click the green **Commit changes** button to confirm.
   
## 3. Supported Formatting

All Carrd-supported text and link syntax is supported.

**Note:** `clipboard:` and `spoiler:` only work if the corresponding elements already exist on your Carrd page.

### Headings

Use `#` to `####` at the beginning of a line to create headings of different levels.

```markdown
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
```

### Images

Use standard Markdown image syntax:

```markdown
![Image description](https://example.com/image.jpg)
```

You can optionally add `{}` to control image width, round and alignment. These settings are not required.

```markdown
![Image](https://example.com/image.jpg){width=50%}
![Image](https://example.com/image.jpg){align=center}
![Image](https://example.com/image.jpg){round=12px}
![Image](https://example.com/image.jpg){width=80% round=50% align=center}
```

### Line Breaks

Line breaks(Enter) work normally on your Carrd website. However, they may not appear in GitHub's preview when you press Enter. If the preview looks different from what you expected, try adding two spaces at the end of a line before pressing Enter. This is optional and only affects the GitHub preview.

---

# What's New in v1.1.1

## Automatic Features

The following features work automatically without any additional configuration.

### 1. Scheduled Publishing

Schedule posts by setting a future date in the `date` field. All dates use UTC. Posts will remain hidden from your Carrd website until the scheduled date.

```yaml
date: 2026-11-25
```

### 2. Dynamic Site Title & Description

When an individual article is loaded, the page's site title and description are automatically updated using the article's `title` and `excerpt`.

### 3. Previous & Next Posts

Previous and next post links are automatically added at the end of each article, allowing visitors to navigate between posts.

## Optional Frontmatter

Add these optional fields to your post's Frontmatter to enable additional features.

### 4. Tags

Add tags to your posts to organize content and enable tag filtering on your Carrd website. Each post can have any number of tags.

```yaml
tags:
  - Carrd
  - Tutorial
  - Web Design
```

You can combine this with Carrd elements to create tag-based filtering for your article list.

### 5. Pinned Posts

Pin important posts to keep them at the top of your article list, regardless of their publication date.

```yaml
pin: true
```

To unpin a post, change the value to `false` or remove the field.

## Additional Markdown Features

### 6. Copy Blocks

Add a copy button to a code block by wrapping your content with three backticks:

\`\`\`  
console.log("Hello, world!");  
\`\`\`

You can also include a language name after the opening three backticks, as you normally would. Syntax highlighting is not currently supported, but this does not affect the copy functionality.

## Navigation Improvement

### 7. Open Articles in a New Tab

Hold `Ctrl` (Windows/Linux) or `⌘ Cmd` (macOS) while clicking an article to open it in a new tab.

---

# What's New in v1.2.0

### Article Sharing
- Added sharing options to each article, including Copy Link and native sharing.
- Share links use the article's current URL. No additional configuration is required.

### Media Embeds
- Added support for embedding external content using HTML `<iframe>`, `<audio>`, and `<video>` elements.

**Iframe**
```html
<iframe src="https://example.com" width="100%" height="500" loading="lazy"></iframe>
```

**Audio**
```html
<audio controls>
  <source src="https://example.com/audio.mp3" type="audio/mpeg">
  Your browser does not support the audio element.
</audio>
```

**Video**
```html
<video controls width="100%">
  <source src="https://example.com/video.mp4" type="video/mp4">
  Your browser does not support the video element.
</video>
```

### Comments - [Setup instructions](https://plugin-kitchen.pkroute.com/article/how-to-add-comments-to-articles)
- Added support for [Giscus](https://giscus.app/) comments, powered by GitHub Discussions.
- Add the Giscus script to your Carrd site to enable comments. Individual articles can then display their own comment sections.
- You can control whether comments appear on an article through its frontmatter.

**Frontmatter**
```yaml
comments: false
```
Set `comments: false` to hide the comment section for an individual article.

### Credit
- Added a small `~Blog powered by PK~` credit at the end of each article.
- Set `data-hide-credit="true"` in your embed configuration to hide the credit.

## Analytics

<!-- ANALYTICS:START timezone=Asia/Taipei -->
<div align="right"><sub>Data through 2026-12-17 21:00 Asia/Taipei</sub></div>

### Site loads · last 28 days

```text
  12 ┤                            
     ┤                            
   8 ┤                            
     ┤                            
   4 ┤                            
     ┤                            
   0 ┴────────────────────────────
      11/20                  12/17

      0  -        Today so far
      0  -        Yesterday
      0  -        Last 7 days
      0  -        Last 28 days
      0           All time

avg 0.0/day · peak 0 on 11/20
```

<details>
<summary>Heatmap · last 12 months (newest on the left)</summary>

```text
(no data)
```

</details>

<details>
<summary>Weekly loads (last 4 weeks)</summary>

```text
11/20-11/26 ░░░░░░░░░░     0  -
11/27-12/03 ░░░░░░░░░░     0  -
12/04-12/10 ░░░░░░░░░░     0  -
12/11-12/17 ░░░░░░░░░░     0  -
```

</details>

<details>
<summary>Daily loads (last 14 days)</summary>

```text
12/04 Fr ░░░░░░░░░░░░░░     0
12/05 Sa ░░░░░░░░░░░░░░     0
12/06 Su ░░░░░░░░░░░░░░     0
12/07 Mo ░░░░░░░░░░░░░░     0
12/08 Tu ░░░░░░░░░░░░░░     0
12/09 We ░░░░░░░░░░░░░░     0
12/10 Th ░░░░░░░░░░░░░░     0
12/11 Fr ░░░░░░░░░░░░░░     0
12/12 Sa ░░░░░░░░░░░░░░     0
12/13 Su ░░░░░░░░░░░░░░     0
12/14 Mo ░░░░░░░░░░░░░░     0
12/15 Tu ░░░░░░░░░░░░░░     0
12/16 We ░░░░░░░░░░░░░░     0
12/17 Th ░░░░░░░░░░░░░░     0
```

</details>

### Sections · today so far (12/17)

```text
(no section views)
```

<details>
<summary>Sections · last 7 days</summary>

```text
(no section views)
```

</details>

<details>
<summary>Sections · last 28 days</summary>

```text
(no section views)
```

</details>

<details>
<summary><b>How to read these numbers</b></summary>

- **Site loads**: how many times the page was loaded. Every load counts, including repeat visits. The current day is still in progress, so it has no comparison. *Today so far* counts from local midnight up to this update; *Yesterday* is the complete previous day.
- **Top articles**: how many times an article was opened. *Trending* lists articles that grew the most over the last 7 days (only those with at least 10 views in the previous 7 days).
- **Sections**: how many times a visitor went to a section of the page.
- **By country**: where visitors connect from. *Unknown* means it could not be determined.
- **Referrers**: the site a visitor came from. *Direct* means the address was typed, bookmarked, opened from an app, or the browser sent no referrer.
- **Devices**: a rough guess from the browser. Phones and tablets count as Mobile; some iPads and phones in "desktop site" mode appear as Desktop.
- **Changes** compare with the previous period of equal length: `▲`/`▼` is the percent change, `new` means there was nothing before, `-` means the earlier figure was below 10 (too small to compare), `=` means no change.
- Countries, referrers and sections with fewer than 1 visits are grouped as *Other*. The last-day lists show every one.
- Loads, countries, devices and article views are counted when the page requests its content. Referrers and sections rely on a small signal from the browser that some privacy tools block, so they are likely undercounted. No cookies are used and individual visitors are not tracked.
- All figures are estimates, for trend purposes only.

</details>
<!-- ANALYTICS:END -->
