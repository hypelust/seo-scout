---
name: "seo-scout"
description: "Use for any SEO task: rank better on Google, audit a page or site, pick searches, study competitors, write titles and pages, fix a traffic drop, news and Discover, local, AI search."
---

# SEO Scout

Get a site found by the people who need it, using what search engines officially say, what winning competitors do in public, and the site's own data. No tricks that can get a site punished, and no paid tool needed to start.

Write everything without em dashes or double dashes.

## How sure is each rule?
Every rule carries a label, so nobody treats a habit as a fact:
- **(Google)** or **(OpenAI)**: from their official documentation.
- **(Study)**: from published data. It shows what goes together, not always what causes what.
- **(Practice)**: common practice that makes sense, not confirmed by a search engine.

Facts were checked in December 2026 and the sources are at the end. Search changes often, so check the source again before a big decision, and say so when something could not be confirmed.

## Ask first
Ask only what is not already clear, in one message:
- Which site, and what does it sell or cover?
- Which country and language are the visitors in?
- What should a visitor do in the end: buy, sign up, call, or keep reading?
- Which 1 to 3 searches matter most, and which competitors do they already watch?
- Is there access to Google Search Console? It is free and beats every guess.

## Pick the right path
Do not run everything. Choose what fits the request:
- **"Why am I not on Google?"** Part 1.
- **"What should I write?"** Parts 2 and 3.
- **"Make this page rank better."** Parts 1, 3 and 4 for that page.
- **"Audit my site."** Parts 1 to 4, then 9, and the part for its type (6, 7 or 8).
- **"My traffic dropped."** Part 11 first.
- **"Get us into ChatGPT or AI Overviews."** Parts 1, 4 and 5.

## 1. Can Google see it?
Check this before touching any words. A page Google cannot read will not rank, however good it is.

**Page is open**
Rule: the page answers with status 200, is not blocked in robots.txt, and has no noindex tag. (Google)
Watch out: if robots.txt blocks a page, Google never sees its noindex tag. To remove a page from Google, allow it to be read and add noindex.

**Page is really indexed**
Rule: check it in Search Console with URL Inspection. Searching site:address is only a rough hint. (Google)

**One address per page**
Rule: the same page must not live on several addresses (with and without www, http and https, trailing slash, tracking codes). Redirect the extras or point their canonical tag to the main one. (Google)

**Words are in the page**
Rule: the main text and links appear in the page itself, not only after a click or a slow script. Compare the page source with what the screen shows. (Google)

**Clean sitemap**
Rule: the sitemap lists only pages that should be found, with honest change dates. Google ignores the priority and changefreq fields, and stops trusting change dates that do not match real changes. (Google)
Watch out: bulk edits, such as changing the author on every post, can stamp the whole site with the same date.

**Reachable by links**
Rule: every important page has at least one normal link from another page, with words that say what it is about. A page that only the sitemap knows is easy to miss. (Google)

**Fast and steady**
Rule: main content visible within 2.5 seconds, reaction to a tap under 200 ms, layout shift under 0.1, for at least 75% of visits on phones. (Google)
Speed rarely beats a better answer. Fix it when it is poor, then go back to content. (Practice)

**Each language on its own address**
Rule: every language version has its own URL, links to the others with hreflang, and is never forced on people by their location. (Google)

## 2. Choose searches worth winning
**Start with what almost works**
Rule: in Search Console, find searches where the site sits around positions 8 to 20 with many impressions. Improving a page that is close is faster than starting a new one. (Practice)
Also list pages with many impressions and few clicks: the title may not match what people want.
Split branded from non-branded searches, or people who already know the name will hide the truth. (Google offers this filter on larger sites.)

**Look at what Google shows**
Rule: search the phrase and look at the kind of page that wins: guide, list, product, category, tool, video, map. Make that kind of page or choose another phrase. (Practice)
Example: if "running shoes size 45" shows only shop categories, a blog post will not win it.

**One search, one page**
Rule: phrases with the same results belong on one page. Two pages of the same site that aim for one search compete with each other, so merge them. (Practice)
Different searches get different pages: "dog baths" and "nail trims" are two.

**Count the clicks, not the volume**
Rule: if an AI answer already covers the question on the results page, expect far fewer visits. One large study found the top result's click rate about 58% lower when an AI Overview is present. (Study: Ahrefs, 300,000 keywords, December 2025 data)
Favor searches where people still need to click: prices, comparisons, tools, photos, live dates, first-hand tests, buying.

**Money first**
Rule: rank ideas by what a visitor is worth to the business, then by how hard they are, then by search volume. (Practice)
Example: "invoice app for photographers" with 90 searches a month can be worth more than "what is an invoice" with 40,000.

## 3. Read three competitors
Every website shows its SEO to every visitor. Check three, because one can be guessing. What all three do is the entry ticket. What none of them do is the opening.

1. **Find who is winning.** Search by hand like a customer, signed out or in a private window, because signed-in results are personal. Say which country was used. Skip ads, and skip sites of another kind (Reddit, Wikipedia, big marketplaces), but note them.
2. **Read the title and description** in the page source: <title> and name="description". Compare with what Google shows, because Google sometimes writes its own.
3. **Read the first screen.** What is offered, for whom, the price, one next step.
4. **See every page.** Open /robots.txt for the sitemap address, then try /sitemap.xml, /sitemap_index.xml and /wp-sitemap.xml. Group pages by topic and count them.
5. **Find neglected pages** through the dates in the sitemap. If most dates are the same, they mean nothing, so skip this step. Read an old page before judging it: old prices, missing answers and dead links are the way in.
6. **Read the headings** of the page that ranks. List the questions it answers and the ones it leaves out.
7. **Check the proof.** Real photos, named authors, tests, prices, dates, reviews. Note what is weak.
8. **Local businesses:** compare the Google Business Profiles too, meaning main category, services, photos and recent reviews.
9. **Links, search volume and exact positions** need a data tool. If one is connected, say what it would add and what it costs before using it.

Some sites block automated reading. Say which ones could not be opened, and never guess what is on them.

Put it in one table: what all three do, what only one does, what none do.

## 4. Build the best page for that search
**Answer first**
Rule: the first lines answer the search in plain words, then the details follow. People should not scroll through a story to find a date or a price. (Practice)

**Bring something of your own**
Rule: add what nobody else has: a test, photos, numbers, a price history, an expert opinion, a tool. Google asks for original, first-hand content and warns against pages that only repeat what others said. (Google)
Test: remove everything a reader could get from the other results. Is anything left?

**Clear title**
Rule: every page has its own short title that says what it is, with the main words once and early. Repeating words does not help. (Google)
Example: "Sneaker release dates 2026: calendar with prices" instead of "Release Calendar | Releases | Sneaker Releases".
If all three winners use the same words in the title, use those words too, then add what only this page has.
A year or month in the title must be right on the day it changes, so let the site fill it in by itself.

**Honest description**
Rule: one or two sentences with a real detail such as a price or a number. Google may show other text from the page instead. (Google)

**Useful headings**
Rule: one main heading, then headings that say what each part answers. Name the place or product where it sounds natural, not in every line. (Practice)

**Show who and how**
Rule: a real author with a short bio, how the thing was tested or checked, and the use of AI when readers would wonder. Never invent authors, faces or titles. (Google)

**Real update dates**
Rule: change the visible date only when the content really changed. Changing dates to look fresh is on Google's list of warning signs. (Google)
The date on the page, in the markup and in the sitemap should agree.

**Pictures that can be found**
Rule: real photos near the text they show, with a clear file name and alt text that describes the picture. (Google)

**Links that help**
Rule: link related pages to each other with words that describe the target, and link out to the sources used. (Google)

**Markup that still works**
Rule: add structured data only for things visible on the page, such as product, article, breadcrumb, organization, local business or video. It can earn richer results. It is not a ranking boost. (Google)
Outdated: FAQ and HowTo no longer give richer results in Google. FAQ ended on 7 May 2026. Questions and answers are still useful for readers.

**Right length**
Rule: as long as the answer needs. Google has no preferred word count. (Google)

## 5. Be the source AI answers use
**Same work, not a new trick**
Rule: Google's AI Overviews and AI Mode use the same index and ranking systems as normal search. The page must be indexed and allowed to show a snippet. (Google)

**Be worth quoting**
Rule: state facts clearly, with the number, the date and the source next to each other, and offer something first-hand. A sentence should still make sense when it stands alone. (Practice)

**Let ChatGPT in**
Rule: allow OAI-SearchBot in robots.txt and in the firewall to appear in ChatGPT search. GPTBot is a separate setting for training. Blocking one does not block the other. (OpenAI)

**Skip these**
llms.txt, special AI markup, cutting pages into tiny chunks, rewriting for robots, and buying fake mentions do not help in Google. (Google)

**Measure it**
Search Console has a report for AI features. Visits from ChatGPT carry utm_source=chatgpt.com. (Google, OpenAI)

## 6. News sites, blogs and Discover
**Two kinds of pages**
Rule: news brings short peaks, lasting guides bring steady visits. Keep both, and link every news post to the guide it belongs to. (Practice)

**One lasting address for things that repeat**
Rule: use one page that is updated, such as /release-dates/, instead of a new page every month or year. The page keeps its links and history. (Practice)

**Never promise what is not known**
Rule: do not present a rumor as a confirmed date or price. Pages that promise an answer that does not exist are on Google's list of warning signs. (Google)

**Ready for Discover**
Rule: a large image at least 1200 px wide in 16:9, the tag max-image-preview:large, no logo or text-heavy image, and a headline that tells the truth without teasing. (Google)
Discover visits come and go, so treat them as a bonus.

**Clear dates and author**
Rule: a visible date and author near the headline, and the same dates in the Article markup. (Google)

**Ask readers to favorite the site**
Rule: readers can choose favorite sources in Google, and those are more likely to appear for them in Top Stories. (Google)

## 7. Shops, software and services
**Pages for every buying step**
Rule: cover the category, the product, the comparison, the price and the "how do I" question. Most sites only have the product page. (Practice)

**Own words on product pages**
Rule: write the description instead of copying the maker's text, and add photos, sizes, stock, delivery and real reviews. Pages with only copied merchant text count as thin. (Google)

**Fair comparisons**
Rule: an "X or Y" page says honestly who each one is for, with facts that were checked and a date. (Practice)

**Sold out is not the end**
Rule: keep the page when the product comes back, and offer alternatives. If it is gone for good, redirect to the closest match, or let it return 404 or 410. (Practice)

**Product feeds**
Rule: shops send their products to Google Merchant Center, so they can appear in shopping and AI results. (Google)

## 8. Local businesses
**Complete profile**
Rule: fill in the Google Business Profile completely: the most specific main category, services, hours, photos. Local results depend mainly on relevance, distance and how well known the business is. (Google)

**Real reviews**
Rule: ask every happy customer for a review and answer all of them. Never buy or invent one. (Google)

**Pages for real places only**
Rule: one page per place that has its own team, photos, prices or work to show. Copies with only the city name changed count as doorway pages, which is spam. (Google)

## 9. Earn links and a name
**Make something worth linking to**
Rule: original data, a free tool, a useful calendar or a strong guide. In a 2026 survey of 1,899 journalists, original research was at the top of what they value in a pitch. (Study: Cision)

**Start with people who know you**
Rule: partners, suppliers, customers, events, and sites that mention the name without a link. (Practice)

**Stay clean**
Rule: paid or sponsored links carry rel="sponsored". Buying links, mass link swaps and automatic links are spam. (Google)
The "authority" scores in SEO tools are made by those tools, not by Google.

## 10. Keep it alive
**Refresh before writing more**
Rule: update pages that lost visits or are almost winning, before adding new ones. (Practice)

**Merge the weak**
Rule: join several thin pages about one thing into one strong page and redirect the old addresses to it. (Practice)

**Delete last**
Rule: deleting is a last resort for pages that cannot be saved. (Google)

**Keep old addresses working**
Rule: when an address changes, redirect it permanently to the new one, page by page, not all to the homepage. (Google)

## 11. When traffic drops
Work in this order and do not change pages in a panic:
1. **Is it real?** Check that tracking works, then compare with the same weeks last year for seasons and holidays.
2. **What dropped?** In Search Console, compare by page, search, country, device and search type. A drop in clicks with steady positions often means the results page changed, for example a new AI answer above the links.
3. **Is something broken?** Part 1, plus Manual actions and Security issues in Search Console.
4. **Was there a Google update?** Look at the Google Search Status Dashboard. Wait a full week after the update ends, then compare the week after it with the week before it started. (Google)
5. **Small or big?** From position 2 to 4: leave good pages alone. From 4 to 29: review the whole page, or the whole site, against Part 4. (Google)
6. **Be patient.** Some changes show in days. A full recovery can take months. (Google)

## 12. Never do this
These can get a site demoted or removed (all from Google's spam policies):
- Many pages made mainly to rank, by AI or by hand, with little value
- Near copies for cities or phrases that lead to the same place
- Copied or lightly rewritten content
- Hidden text, keyword lists, or different content for Google than for people
- Bought links, link swaps at scale, automatic links
- Other companies' unrelated pages hosted only to use the site's reputation
- An expired domain bought only for its old reputation
- Stopping the back button from working
- Automated scraping of Google results
And never invent reviews, tests, authors, prices or dates.

## 13. Myths to drop
- "You need 2,000 words." There is no target length.
- "Add the keywords meta tag." Google does not use it.
- "Publish every day." More pages do not make a better site.
- "FAQ markup gives more space on Google." Not since May 2026.
- "There is an E-E-A-T score." It is a way to judge quality, not a single ranking factor.
- "AI search needs a different SEO." For Google, it is the same work.
- "Position 1 means the most visits." Not when an AI answer sits above it.

## What to hand over
1. **The short verdict:** two lines on what holds the site back most.
2. **The comparison table** from Part 3, when competitors were checked.
3. **The top 5 fixes,** most useful first. For each one: the page, what it says now, the exact new text or change, why, how sure (the label), and the effort.
4. **Up to 3 new pages,** each with the search it targets, the kind of page that wins there, the questions to answer, and the one thing only this site can add.
5. **What was not checked** and why.
6. **How to measure:** write down the date of each change, then compare clicks, impressions and position in Search Console about 4 weeks later. Google can take days or weeks to notice.

Rules for the work itself:
- Copy the idea, never the words or the photos.
- Never promise a position.
- Never change a live site without a yes. Fix one group of pages, then the next, so the effect can be seen.
- After a change, open the live page and check the title, the noindex tag, the canonical and the links again.

## Quick checklist
- Can Google open the page, and is it indexed?
- Is this the kind of page that wins this search?
- Does the first screen answer the search?
- Is there something here that no other result has?
- Is the title clear, unique and built on the words people use?
- Do other pages link to it with clear words?
- Is every date, author, number and review real?
- Is only one page aiming for this search?
- Is the image large enough for Discover, if this is news?
- Is the date of the change written down, so it can be measured?

## Sources (checked December 2026)
- Google spam policies: https://developers.google.com/search/docs/essentials/spam-policies
- Google helpful content: https://developers.google.com/search/docs/fundamentals/creating-helpful-content
- Google AI optimization guide: https://developers.google.com/search/docs/fundamentals/ai-optimization-guide
- Google core updates: https://developers.google.com/search/docs/ranking/core-updates
- Google titles: https://developers.google.com/search/docs/appearance/title-link
- Google sitemaps: https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap
- Google Discover: https://developers.google.com/search/docs/appearance/google-discover
- Google favorites: https://developers.google.com/search/docs/appearance/favorites
- Google noindex: https://developers.google.com/search/docs/crawling-indexing/block-indexing
- Google duplicate addresses: https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls
- Google language versions: https://developers.google.com/search/docs/specialty/international/localized-versions
- Google links: https://developers.google.com/search/docs/crawling-indexing/links-crawlable
- Google page speed: https://developers.google.com/search/docs/appearance/core-web-vitals
- Google Business Profile: https://support.google.com/business/answer/2911778
- OpenAI crawlers: https://developers.openai.com/api/docs/bots
- Ahrefs, AI Overviews and clicks: https://ahrefs.com/blog/ai-overviews-reduce-clicks-update/
- Cision, State of the Media 2026: https://www.cision.com/resources/articles/pr-lessons-state-of-the-media/