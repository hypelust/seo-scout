# SEO Scout

A skill for Claude that helps a site get found on Google and in AI answers, without tricks and without a paid tool.

SEO Scout gives Claude 50 rules for choosing searches, reading competitors, writing pages and fixing traffic drops. Every rule says where it comes from, so you can tell an official rule from a habit.

## What makes it different

- **Every rule has a label.** (Google) or (OpenAI) means official documentation, (Study) means published data, and (Practice) means common sense that no search engine has confirmed.
- **It starts with your competitors.** It reads three sites that already win your search and shows what all of them do, what only one does, and what nobody does yet.
- **It gives you the exact change.** You get the page, what it says now, the new text, why, and how sure the advice is.
- **It stays honest.** No fake reviews, authors or dates, no bought links, and no promised positions.
- **It is up to date.** Facts were checked in December 2026, including what no longer works, such as FAQ results in Google.

## What's inside

| Part | Covers | Rules |
|---|---|---|
| 1. Can Google see it? | Indexing, duplicate addresses, sitemap, links, speed, languages | 8 |
| 2. Choose searches worth winning | Search Console, what Google shows, AI answers, business value | 5 |
| 3. Read three competitors | A 9 step check you can do with a browser | Steps |
| 4. Build the best page | Answer first, titles, headings, authors, dates, pictures, markup | 11 |
| 5. Be the source AI answers use | AI Overviews, AI Mode, ChatGPT search, and what to skip | 5 |
| 6. News sites, blogs and Discover | Lasting guides, honest dates, large images, favorites | 6 |
| 7. Shops, software and services | Product pages, comparisons, sold out pages, feeds | 5 |
| 8. Local businesses | Business Profile, reviews, pages for real places | 3 |
| 9. Earn links and a name | Things worth linking to, clean links | 3 |
| 10. Keep it alive | Refresh, merge, delete last, redirects | 4 |
| 11. When traffic drops | A calm order to find the cause | Steps |
| 12. Never do this | What gets a site demoted or removed | List |
| 13. Myths to drop | Word count, keywords tag, E-E-A-T score and more | List |

It also includes a quick checklist, a format for the final report, and links to every source.

## Install

### Claude app (claude.ai and desktop)

1. [Download seo-scout.zip](https://github.com/hypelust/seo-scout/releases/latest/download/seo-scout.zip). There is no need to unzip it.
2. Open **Plugins** (claude.ai/plugins), choose **Add**, then **Upload plugin** (some menus say **Upload skill**), and select the zip.
3. Make sure it's turned on. Claude then uses it on SEO tasks by itself, or you can type `/` in a chat and pick it.

Some accounts still show this under Customize instead of Plugins. On Team and Enterprise plans, an owner may need to allow skills first.

### Claude Code

Get the repo, then copy the inner `seo-scout` folder (the one with `SKILL.md` in it) into your personal skills folder:

```bash
git clone https://github.com/hypelust/seo-scout.git
mkdir -p ~/.claude/skills
cp -r seo-scout/seo-scout ~/.claude/skills/
```

### Other AI tools

`seo-scout/SKILL.md` is plain Markdown. You can paste it into any tool that takes custom instructions.

## How to use

- "Why is my page not on Google? https://example.com/page"
- "Compare my release calendar with the three sites that win this search."
- "My traffic dropped last week. Find out why."
- "What should I write next for my shop?"
- "Get us into ChatGPT and AI Overviews."

It works best with access to your Google Search Console data, which is free.

## Works well with

- [Smooth Operator](https://github.com/hypelust/smooth-operator), for websites that feel crafted, not generated.
- [Ads That Stick](https://github.com/hypelust/ads-that-stick), for social media ads people remember.
- [Boost Your Mac](https://github.com/hypelust/boostyourmac), for a clean and quick Mac without a paid cleaner app.

## Contributing

Suggestions are welcome through issues and pull requests. Keep the format: a rule name, one plain rule, its label, and a source when it comes from a search engine or a study.

## License

MIT. See [LICENSE](LICENSE).
