---
name: "seo-scout"
description: "Use for any SEO task: rank better on Google, audit a page or site, pick searches, study competitors, write titles and pages, fix a traffic drop, news and Discover, local, AI search."
---

# SEO Scout

Get a site found by the people who need it, using what search engines officially say, what winning competitors do in public, and the site's own data. No tricks that can get a site punished, and no paid tool needed to start.

Write everything without em dashes or double dashes.

## How sure is each rule?
Every rule carries a label, so nobody treats a habit as a fact:
- **(Google)**, **(Microsoft)**, **(OpenAI)**, **(Anthropic)** or **(Perplexity)**: from their official documentation.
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
- **"A Google update is coming."** Part 10, "Before an update".
- **"We are changing the design or moving the site."** Part 10, "A photo before the redesign".
- **"Get us into ChatGPT or AI Overviews."** Parts 1, 4 and 5.
- **"Why does ChatGPT name my competitor and not me?"** Part 5, starting with "Ask the AI tools yourself".

Short on time? Work in this order: the page can be opened and indexed, it is the right answer to the search, other pages link to it, the phone version is complete, then markup, then speed when it is poor. A sitemap and https are needed, but they do not lift a page by themselves. (Practice)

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
Google reads only the first 2 MB of a page's HTML. Most pages never come close, but pictures or long lists of data pasted into the code can push the text past that point. (Google)

**The phone version counts**
Rule: Google reads and ranks the phone version of a page. The text, headings, links, pictures and markup there are the same as on a computer, and the main text does not wait for a tap to load. (Google)

**Clean sitemap**
Rule: the sitemap lists only pages that should be found, with honest change dates. Google ignores the priority and changefreq fields, and stops trusting change dates that do not match real changes. (Google)
Watch out: bulk edits, such as changing the author on every post, can stamp the whole site with the same date.

**Reachable by links**
Rule: every important page has at least one normal link from another page, with words that say what it is about. A page that only the sitemap knows is easy to miss. (Google)
The pages that bring money are at most three clicks from the homepage. (Practice)

**Fast and steady**
Rule: main content visible within 2.5 seconds, reaction to a tap under 200 ms, layout shift under 0.1, for at least 75% of visits on phones. (Google)
Judge it by the numbers from real visitors in Search Console. A Lighthouse score is a test in a lab: good for finding the cause, not a goal. (Google)
Speed rarely beats a better answer. Fix it when it is poor, then go back to content. (Practice)

**Each language on its own address**
Rule: every language version has its own URL, links to the others with hreflang, and is never forced on people by their location. (Google)
Every version names itself and all the others, and the others name it back, or Google may ignore the whole set. Use the real codes: en-GB and not en-UK, ja and not jp. (Google)

**Tell Bing at once**
Rule: send new, changed and removed addresses to Bing with IndexNow. It is free, and many WordPress SEO plugins and Cloudflare can do it by themselves. (Microsoft)
Send only what changed today, not the whole old site. It is a notice and no promise: each search engine still decides what it keeps. (Microsoft)
Google does not take part, so for Google the sitemap does this job. Microsoft's Copilot works with Bing, so this also helps new pages to be found there.

## 2. Choose searches worth winning
**Start with what almost works**
Rule: in Search Console, find searches where the site sits around positions 8 to 20 with many impressions. Improving a page that is close is faster than starting a new one. (Practice)
Also list pages with many impressions and few clicks: the title may not match what people want.
Split branded from non-branded searches, or people who already know the name will hide the truth. (Google offers this filter on larger sites.)

**Find the long questions**
Rule: in the Search Console performance report add a filter on Queries, choose Custom (regex) and paste ^(\S+\s+){7,}\S+$ to see the searches of 8 words or more. They sound like what people ask an AI. (Practice)
Start with the ones where a page already sits around positions 8 to 15. Use the question as a subheading on that page and answer it in the first two sentences below it.
For shorter questions use ^(how|what|which|why|when|where|who|can|is|do|does)\b, or the question words of the site's own language.
Search Console leaves out very rare searches, so this is a sample and not the full list. (Google)

**Look at what Google shows**
Rule: search the phrase and look at the kind of page that wins: guide, list, product, category, tool, video, map. Make that kind of page or choose another phrase. (Practice)
Example: if "running shoes size 45" shows only shop categories, a blog post will not win it.

**One search, one page**
Rule: phrases with the same results belong on one page. Two pages of the same site that aim for one search compete with each other, so merge them. (Practice)
Different searches get different pages: "dog baths" and "nail trims" are two.

**One topic, one family**
Rule: one main page for the topic, one page for each real question around it, and links between them in both directions. Stop when the real questions run out. (Practice)
Example: a guide to sneaker sizes links to "Do Jordan 1s run small?" and "How to measure your feet", and both link back. Ten pages that ask the same thing in other words are not a family, they are copies.

**Count the clicks, not the volume**
Rule: if an AI answer already covers the question on the results page, expect far fewer visits. One large study found the top result's click rate about 58% lower when an AI Overview is present. (Study: Ahrefs, 300,000 keywords, December 2025 data)
Favor searches where people still need to click: prices, comparisons, tools, photos, live dates, first-hand tests, buying.

**Money first**
Rule: rank ideas by what a visitor is worth to the business, then by how hard they are, then by search volume. (Practice)
Example: "invoice app for photographers" with 90 searches a month can be worth more than "what is an invoice" with 40,000.
Build those pages first: what is sold, for whom, the price, the comparison. Twenty useful pages beat two hundred thin ones. (Practice)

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

**Ask the person who knows**
Rule: before writing, interview the owner or an expert for ten minutes and build the page on the answers. Ask what customers get wrong, what it really costs and why, what once went badly, and what they would never recommend. (Practice)
Example: a plumber who says "I replace this part in half of the houses built before 1990" gives the page something no other page has.
Use only what was really said, and let the person read it before it goes live.

**Check every number at its source**
Rule: before a page goes live, open the first source of every number, date and claim. Find the number there, and check its year, its country and what was counted. (Practice)
Ten sites that repeat the same number are one source, not ten. If the first source cannot be found, leave the number out.
Example: "60% of shoppers leave" turns out to be a survey of 200 people in one country, six years ago. Say exactly that, or drop it.

**The right shape**
Rule: the kind of search decides the order of the page. (Practice)
- "Best ..." names the real options one by one: what it is, who it is for, why it is here, and one honest weakness.
- "X or Y" compares both on the same points and ends with who should take which.
- "How to ..." gives numbered steps, each with what should be true when it is done.
- "What is ..." answers in two sentences, then explains.
Common mistake: a "best tools" page that explains why tools matter and names the first one a full screen later.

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
Google's handbook for the people who rate its results now names fake dates as a reason for the lowest ratings (December 2026). An old page that says clearly how old it is can still be a good page. (Google)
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

**Check that the door is open**
Rule: in Search Console, under Settings, then Search generative AI, the site is set to be included. That is the default. Excluding it removes the site from AI Overviews, AI Mode and the AI parts of Discover, and changes nothing in normal rankings. (Google)

**Let the AI search bots in**
Rule: allow these in robots.txt and in the firewall: OAI-SearchBot for ChatGPT, Claude-SearchBot and Claude-User for Claude, PerplexityBot for Perplexity. (OpenAI, Anthropic, Perplexity)
Training is a separate choice. Blocking GPTBot, ClaudeBot or Google-Extended keeps the content out of training and does not take the site out of these search results. (OpenAI, Anthropic, Google)
Watch out: hosting and security services sometimes block AI bots by themselves, so open /robots.txt on the live site and read what it really says. (Practice)

**Facts without scripts**
Rule: the price, the date and the main text are in the HTML before any script runs. Google runs scripts, but a large study found that the crawlers of OpenAI, Anthropic and Perplexity did not. (Study: Vercel and MERJ, December 2024)
Check: turn JavaScript off, reload the page, and look for those facts.

**Be worth quoting**
Rule: state facts clearly, with the number, the date and the source next to each other, and offer something first-hand. A sentence should still make sense when it stands alone. (Practice)

**Easy for AI helpers to use**
Rule: some people now let an AI assistant compare, fill in and order for them. It reads the page's code, takes screenshots, and uses the same hidden description of buttons and fields that screen readers use. (Google)
So use real buttons and links, a label on every field, names that say what happens, and a page that does not move while it loads. OpenAI gives the same advice for ChatGPT. (OpenAI)
Example: a picture that opens the cart when clicked is invisible to such a helper. A button called "Add to cart" is not.
This is about being usable, and not a way to rank higher. What helps a blind visitor helps the assistant too.

**Ask the AI tools yourself**
Rule: write 5 to 10 questions a real buyer would ask, most of them without the brand name. Ask each one several times in ChatGPT, Google's AI answers, Perplexity and Claude, every time in a new chat with memory off. (Practice)
For every answer write down: was the site named, was it linked, which pages were the sources, who else was named, and was anything wrong.
Count how often the name appears, not its place in the list. When the same 12 questions were asked almost 3,000 times, the chance of getting the same list of brands twice was under 1 in 100. (Study: SparkToro and Gumshoe, January 2026)
So one answer proves nothing, good or bad. Ten runs of a question show a direction. For a number to rely on, the author of that study suggests 60 to 100.
If the tools cannot be opened from here, give the user the questions and a table to fill in. Never guess what an AI tool would answer.

**Go where the answers come from**
Rule: the pages these tools use as sources are the list of places to be on: comparisons, directories, forums, videos, news. Offer the writer true facts, a test account or a correction, and say openly who is asking. (Practice)
Across 75,000 brands, being mentioned on YouTube and on other websites went together with being named by AI much more than having links did. It is a connection, not proof of a cause. (Study: Ahrefs)
So one honest video that shows the product can be worth more than another blog post.
Joining discussions about the product is fine. Paying people to praise it without saying so is not. (Google)

**Show it, do not only write it**
Rule: put your own photos and videos next to the text, showing the exact part, problem or result. Google says one in five AI Mode searches uses voice, pictures or files. (Google)
Example: a photo of the broken clip with its name beside it can answer someone who points a camera at that clip.

**The same facts everywhere**
Rule: the name, what is sold, the price, the address and the website link agree on the site, LinkedIn, YouTube, X, the Google Business Profile, directories and review pages. (Practice)
When an AI tool says something wrong, find the page it took it from and correct it there first.

**Skip these**
llms.txt, special AI markup, cutting pages into tiny chunks, rewriting for robots, a separate page for every way to ask one question, and buying fake mentions do not help in Google. (Google)
Never hide text or instructions for AI tools on a page. Hidden text is spam. (Google)

**Measure it**
Search Console has a report for AI features. Since December 2026 it shows clicks as well as impressions. The Insights report is also getting groups of questions, with the share of AI answers that link to the site (not on every site yet). (Google)
The brand's YouTube, Instagram, TikTok and X accounts can be added to Search Console too, to see how they do in Google and its AI answers. (Google)
Visits from ChatGPT carry utm_source=chatgpt.com. (OpenAI)
Google Analytics has its own channel for visits from assistants such as ChatGPT, Gemini and Claude, called AI Assistant, since May 2026. (Google)
Bing Webmaster Tools has an AI Performance report: how often pages were named as a source, which pages, and for which phrases. It covers Copilot, Bing's AI summaries and some partners it does not name, and it shows no clicks. (Microsoft)
Ask the same questions again about 30 days after the changes, the same number of times, and compare how often the site was named. (Practice)

## 6. News sites, blogs and Discover
**Two kinds of pages**
Rule: news brings short peaks, lasting guides bring steady visits. Keep both, and link every news post to the guide it belongs to. (Practice)

**One lasting address for things that repeat**
Rule: use one page that is updated, such as /release-dates/, instead of a new page every month or year. The page keeps its links and history. (Practice)

**Never promise what is not known**
Rule: do not present a rumor as a confirmed date or price. Pages that promise an answer that does not exist are on Google's list of warning signs. (Google)

**Tag pages on a diet**
Rule: a tag gets its own page in Google only when people search for it and enough posts stand behind it, about five or more. (Practice)
- Join doubles: "Jordan", "Jordans" and "Air Jordan" become one tag.
- A tag with one or two posts gets noindex, or goes away. Look at its visits and links first.
- A tag that people do search for becomes a real page: its own title, two lines of text and the best posts on top.
Example: a news site with 900 posts and 2,300 tags has more tag pages than articles, and most of them show the same post again.

**Ready for Discover**
Rule: a large image at least 1200 px wide in 16:9, the tag max-image-preview:large, no logo or text-heavy image, and a headline that tells the truth without teasing. (Google)
Discover visits come and go, so treat them as a bonus.

**Clear dates and author**
Rule: a visible date and author near the headline, and the same dates in the Article markup. (Google)

**Ask readers to favorite the site**
Rule: readers can choose favorite sources in Google, and those are more likely to appear for them in Top Stories. (Google)
Since December 2026 a favorite site is also more likely to show up for that reader inside AI Overviews and AI Mode, and any site can add a Favorite button. (Google)

## 7. Shops, software and services
**Pages for every buying step**
Rule: cover the category, the product, the comparison, the price and the "how do I" question. Most sites only have the product page. (Practice)

**Pages from a list**
Rule: pages made from a table, one for each city, model or size, are fine when each one has facts that no other page on the site has. Swapping only the name is spam. (Google)
Test: cover the name. Can you still tell which page it is?
Start with 20 to 50 pages. Wait until Google has indexed them and people visit them, then add more. (Practice)
Example: "Jordan 4 release date" has its own photo, price, shops and past prices. "Jordan 4 in Ohio" and "Jordan 4 in Texas" say the same thing twice.

**Own words on product pages**
Rule: write the description instead of copying the maker's text, and add photos, sizes, stock, delivery and real reviews. Pages with only copied merchant text count as thin. (Google)

**Fair comparisons**
Rule: an "X or Y" page says honestly who each one is for, with facts that were checked and a date. (Practice)
A page about "alternatives to" a competitor reaches people who are ready to change. Say where the competitor is better, who should stay with it and what changing costs, and check its prices on the day of writing. (Practice)
When a fact about one side cannot be found, write "not stated" in the table instead of guessing. (Practice)

**Sold out is not the end**
Rule: keep the page when the product comes back, and offer alternatives. If it is gone for good, redirect to the closest match, or let it return 404 or 410. (Practice)

**Product feeds**
Rule: shops send their products to Google Merchant Center and switch on free listings. They cost nothing and can show products in Search, Images, Lens, YouTube, Gemini and the Shopping tab. (Google)
The price and stock in the feed are the same as on the page. Delivery and return rules can also be entered in Search Console, without a Merchant Center account. (Google)

**Filters that do not flood**
Rule: filters for size, color or price can create thousands of addresses with almost the same list. Decide which few are worth a search, and keep Google away from the rest. (Google)
- Not worth a search: block them in robots.txt. A canonical or nofollow works less well over time. (Google)
- Worth a search, such as "black running shoes": make it a real page with its own title, a short text and links to it. (Practice)
- Use & between the filters in the address, and keep them in the same order. (Google)
- A combination with no products answers with 404, not with a jump to another page. (Google)
Example: 12 sizes, 10 colors and 6 prices make 720 addresses for one category, and only a handful of them are something people search for.

**Questions on the product page**
Rule: answer what buyers really ask, in plain words, on the product page itself. Take the questions from support messages, reviews and returns. (Practice)
Example: "Does it fit a 13 inch laptop? Yes, up to 32 cm wide." helps more than three lines about quality.

**What comes first in a shop**
Rule: when time is short, work in this order. (Practice)
1. Products in Merchant Center, and links from press and partners.
2. Links between categories and products, filters under control, and questions and real reviews on product pages.
3. Review markup. It can show stars, but it does not raise the position.
4. Picture descriptions and page descriptions. They help people who cannot see the picture, and the click, so start with the best sellers.
Example: a shop with 3,000 products and an empty feed fixes the feed before it writes 3,000 descriptions.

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
A page of figures on one topic works too, when every number has its year and a first source that was really opened. Leave out a number whose first source cannot be found. (Practice)

**Start with people who know you**
Rule: partners, suppliers, customers, events, and sites that mention the name without a link. (Practice)

**Who links to them and not to you**
Rule: look for sites that link to two or more competitors and not to you. They already write about the topic, so they are the best ones to contact. (Practice)
A free way: in Bing Webmaster Tools open Backlinks, then Similar Sites, and compare your site with any other one.
For each site write down why it links to them: a list, a test, an interview, a partner page. If the same reason fits you, write to it with "Help first" below. If not, leave it.
First check that links are the real problem. When the pages above you have about as many links as yours, improve the page instead.
Nobody can "steal" a link. The other site decides, and the competitor keeps its own.

**Help first**
Rule: write to a site with something that makes its page better, and ask for nothing in the first message. (Practice)
- A fact that is out of date: the old sentence, the right one and the official source.
- A product on its list that no longer exists: the proof, and the closest honest replacement, even when that is somebody else.
- A picture of a screen that has changed: a new one you took yourself.
Check every correction at the source first, because one wrong correction ends the conversation. Write to a few people by name, never the same text to a long list.

**Stay clean**
Rule: paid or sponsored links carry rel="sponsored". Buying links, mass link swaps and automatic links are spam. (Google)
Some SEO tools promise links "from other users". That is a link exchange run by a machine, and Google's spam policies name both large exchanges and links made by automated services. Use such a tool for research if it helps, and switch the links off. (Google)
The "authority" scores in SEO tools are made by those tools, not by Google.

## 10. Keep it alive
**Refresh before writing more**
Rule: update pages that lost visits or are almost winning, before adding new ones. (Practice)

**Watch the right numbers**
Rule: follow what brings money and leave the rest. (Practice)
- Watch: clicks to the pages that sell, searches for the brand name, visits from AI tools, and the sales, calls or leads that follow.
- Glance at: average position and impressions. They change with every new search the site appears for, so a falling average can be good news.
- Ignore: authority scores, the total number of keywords, and a perfect speed score.
Example: a shop goes from 4,000 to 2,500 visits and sells more, because the lost visits only wanted a picture.

**Ten minutes a week**
Rule: look at the same four things every week, so a problem is found in days and not in months. (Practice)
1. Clicks of the last 28 days next to the 28 days before.
2. Searches and pages that lost more than 20%. Skip the ones with only a few clicks, because they jump by themselves.
3. Main pages that are no longer indexed.
4. Manual actions and security messages.
Write one line for each finding: what happened, and what to do. Nothing found is a good week too.

**A photo before the redesign**
Rule: before a new theme, a redesign or a move, save how the main pages look to Google, and compare right after the launch. (Practice)
For each page save: the address and its answer (200), title, description, noindex, canonical, headings, markup, and the number of words and links.
Most losses after a redesign are small things nobody saw: a noindex left over from the test site, new addresses without redirects, titles replaced by the theme, text that now loads only with a script.
Example: 30 pages in one table, before and after, and every difference is either wanted or fixed the same day.

**Do not lose what worked**
Rule: before rewriting a page that already gets visits, list what it has: the questions it answers, its own photos and numbers, tables, and links in both directions. After the rewrite, everything on the list is still there or was dropped on purpose. (Practice)
Keep the address, and keep the part that answers the search people come from.

**Before an update**
Rule: Google sometimes announces a core update weeks ahead and says what it looks at. Read the note on the Google Search Status Dashboard, save the clicks and positions of the main pages while things are calm, and finish real improvements first. No panic changes. (Google)
Example: on 16 December 2026 Google announced a core update for January 2027 that looks at how fresh content is, above all for longer questions. So check pages with dates, prices and lists of the year, and correct what is really out of date.

**Keep, improve, merge or remove**
Rule: when a site has many weak or similar pages, put every page in one list before touching any of them, and give each one a single group. (Practice)
For each page write: clicks and impressions of the last 12 months, links from other sites, sales or sign-ups, the date of the last real change, and which other page aims for the same search.
- **Keep:** it does its job. Leave it alone.
- **Improve:** people want this answer, and the page gives it badly or with old facts.
- **Merge:** two or more pages answer the same thing. Move the best parts into the strongest one, then redirect the others to it.
- **Remove:** nobody needs it and it cannot be saved. This is the smallest group.
Example: 216 posts can become 144 to keep, 68 to merge and only 4 to remove.
Look twice before "remove": pages for a season, pages younger than about 3 months, and pages with links or sales are easy to judge wrongly. A page with no clicks can still help people who are already on the site.
Hand over a redirect list with two columns, old address and new address, one step each. A removed page with no real replacement returns 404 or 410 instead of going to the homepage. Keep redirects as long as possible, and at least a year. (Google)
Show the list to the user first, wait for a yes, save a copy of every page, and work in small groups, so a mistake can be seen and undone. Never delete many pages at once because of one bad month.

**Merge the weak**
Rule: join several thin pages about one thing into one strong page and redirect the old addresses to it. (Practice)

**Delete last**
Rule: deleting is a last resort for pages that cannot be saved. (Google)
If whole sections were made only for search engines, removing them can help the good pages. (Google)

**Keep old addresses working**
Rule: when an address changes, redirect it permanently to the new one, page by page, not all to the homepage. (Google)

## 11. When traffic drops
Work in this order and do not change pages in a panic:
1. **Is it real?** Check that tracking works, then compare with the same weeks last year for seasons and holidays.
2. **What dropped?** In Search Console, compare by page, search, country, device and search type. A drop in clicks with steady positions often means the results page changed, for example a new AI answer above the links.
3. **Is something broken?** Part 1, plus Manual actions and Security issues in Search Console.
4. **Was there a Google update?** Look at the Google Search Status Dashboard, and open the entry, because the list shows when it was first posted, not always when it began. Example: the December 2026 core update is listed from 24 November, but it began on 2 December and ended on 18 December, with a spam update inside it on 8 and 9 December. When two overlap, say that the cause is not known. Wait a full week after the update ends, then compare the week after it with the week before it started. (Google)
5. **After a spam update:** read Google's spam policies next to the site, honestly. Stop what may have caused it first, such as near copies or automatic articles, and only then clean up with "Keep, improve, merge or remove" in Part 10. It can take months until Google's systems trust the site again. What bought or fake links gave is gone for good, so do not try to win it back with new ones. (Google)
6. **Small or big?** From position 2 to 4: leave good pages alone. From 4 to 29: review the whole page, or the whole site, against Part 4. (Google)
7. **Be patient.** Some changes show in days. A full recovery can take months. (Google)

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
- "Put SEO on autopilot." Automatic articles with little value and automatic links are both on Google's spam list.
- "FAQ markup gives more space on Google." Not since May 2026.
- "There is an E-E-A-T score." It is a way to judge quality, not a single ranking factor.
- "AI search needs a different SEO." For Google, it is the same work.
- "This will make you number 1 in AI answers." Nobody can promise that. The list changes from one answer to the next.
- "SEO works in a completely new way next year." The basics stay: a page that can be read, a real answer, honest links. Google says its older advice still counts, also for AI answers.
- "This prompt brings your traffic back in a month." A tool can sort the pages. It cannot promise when, or if, Google changes its mind.
- "Position 1 means the most visits." Not when an AI answer sits above it.
- "Buy a domain with the keywords in it." Google says words in the name alone have hardly any effect. Choose the name that is best for the business.

## What to hand over
1. **The short verdict:** two lines on what holds the site back most.
2. **The comparison table** from Part 3, when competitors were checked.
3. **The top 5 fixes,** most useful first. For each one: the page, what it says now, the exact new text or change, why, how sure (the label), and the effort.
4. **Up to 3 new pages,** each with the search it targets, the kind of page that wins there, the questions to answer, and the one thing only this site can add.
5. **For AI search,** a table: the question, how many times it was asked in each tool, how often the site was named and linked, the pages used as sources, and anything wrong.
6. **For a clean-up,** the full page list with its groups, and the redirect list.
7. **What was not checked** and why.
8. **How to measure:** write down the date of each change, then compare clicks, impressions and position in Search Console about 4 weeks later. Google can take days or weeks to notice.

Rules for the work itself:
- Copy the idea, never the words or the photos.
- Never promise a position.
- Never change a live site without a yes. Fix one group of pages, then the next, so the effect can be seen.
- After a change, open the live page and check the title, the noindex tag, the canonical and the links again.

## Quick checklist
- Can Google open the page, and is it indexed?
- Is this the kind of page that wins this search?
- Does the first screen answer the search?
- Is every question answered within two sentences of its heading?
- Is there something here that no other result has?
- Is the title clear, unique and built on the words people use?
- Do other pages link to it with clear words?
- Are the AI search bots allowed, and are the facts there with JavaScript off?
- Is every date, author, number and review real?
- Is only one page aiming for this search?
- Before removing anything: is there a full list, a copy of the pages, a redirect list and a yes from the user?
- Is the image large enough for Discover, if this is news?
- Is everything on the phone version that is on the computer version?
- In a shop: is the product feed complete, and are the filters under control?
- Was every number opened at its first source?
- Before a redesign: is there a table of how the main pages were, and was it compared after the launch?
- Do tag pages and pages from a list each show something no other page shows?
- Is the date of the change written down, so it can be measured?
- Do the numbers in the report lead to sales, calls or leads?

## Sources (checked December 2026 and January 2027)
- Google spam policies: https://developers.google.com/search/docs/essentials/spam-policies
- Google SEO starter guide: https://developers.google.com/search/docs/fundamentals/seo-starter-guide
- Google, filters in Search Console: https://support.google.com/webmasters/answer/17011165
- Google, filters in shops: https://developers.google.com/crawling/docs/faceted-navigation
- Google, free product listings: https://support.google.com/merchants/answer/13889434
- Google Analytics, AI Assistant channel (May 2026): https://support.google.com/analytics/answer/9164320
- Google, lab tests and real visitors: https://web.dev/articles/lab-and-field-data-differences
- Microsoft, AI Performance in Bing Webmaster Tools: https://blogs.bing.com/webmaster/February-2026/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview
- Google helpful content: https://developers.google.com/search/docs/fundamentals/creating-helpful-content
- Google AI optimization guide: https://developers.google.com/search/docs/fundamentals/ai-optimization-guide
- Google core updates: https://developers.google.com/search/docs/ranking/core-updates
- Google spam updates: https://developers.google.com/search/docs/appearance/spam-updates
- Google redirects: https://developers.google.com/search/docs/crawling-indexing/301-redirects
- Google moving pages: https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes
- Google Search Status Dashboard: https://status.search.google.com/products/rGHU1u87FJnkP6W2GwMi/history
- Google phone version first: https://developers.google.com/search/docs/crawling-indexing/mobile/mobile-sites-mobile-first-indexing
- Google, being part of AI answers: https://developers.google.com/search/blog/2026/12/the-ai-search-conversation
- Google, AI reports in Search Console: https://developers.google.com/search/blog/2026/12/search-generative-ai-insights
- Google rater handbook, 10 December 2026, section 9.4: https://guidelines.raterhub.com/searchqualityevaluatorguidelines.pdf
- Google titles: https://developers.google.com/search/docs/appearance/title-link
- Google sitemaps: https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap
- Google Discover: https://developers.google.com/search/docs/appearance/google-discover
- Google favorites: https://developers.google.com/search/docs/appearance/favorites
- Google noindex: https://developers.google.com/search/docs/crawling-indexing/block-indexing
- Google duplicate addresses: https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls
- Google language versions: https://developers.google.com/search/docs/specialty/international/localized-versions
- Google links: https://developers.google.com/search/docs/crawling-indexing/links-crawlable
- Google page speed: https://developers.google.com/search/docs/appearance/core-web-vitals
- Google, how much of a page is read: https://developers.google.com/search/blog/2026/03/crawler-blog-post
- Google, websites that AI assistants can use: https://web.dev/articles/ai-agent-site-ux
- OpenAI, the same for ChatGPT: https://help.openai.com/en/articles/12627856-publishers-and-developers-faq
- IndexNow, who takes part and what to send: https://www.indexnow.org/faq
- Microsoft, when to use IndexNow: https://blogs.bing.com/webmaster/September-2024/IndexNow-When-and-How-Websites-Should-Notify-Search-Engines
- Google Business Profile: https://support.google.com/business/answer/2911778
- OpenAI crawlers: https://developers.openai.com/api/docs/bots
- Google, control for AI features in Search: https://support.google.com/webmasters/answer/16908024
- Anthropic crawlers: https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler
- Perplexity crawlers: https://docs.perplexity.ai/docs/resources/perplexity-crawlers
- SparkToro and Gumshoe, how much AI answers change: https://sparktoro.com/blog/new-research-ais-are-highly-inconsistent-when-recommending-brands-or-products-marketers-should-take-care-when-tracking-ai-visibility/
- Ahrefs, what goes together with being named by AI: https://ahrefs.com/blog/ai-brand-visibility-correlations
- Vercel and MERJ, AI crawlers and scripts: https://vercel.com/blog/the-rise-of-the-ai-crawler
- Ahrefs, AI Overviews and clicks: https://ahrefs.com/blog/ai-overviews-reduce-clicks-update/
- Cision, State of the Media 2026: https://www.cision.com/resources/articles/pr-lessons-state-of-the-media/

## Credits
Some rules are based on ideas from these skills, checked at the source and rewritten in our own words:
- Claude SEO and Claude Blog by AgriciDaniel, https://github.com/AgriciDaniel/claude-seo and https://github.com/AgriciDaniel/claude-blog, MIT License, Copyright (c) 2025-2026 AgriciDaniel
- Google Search Console MCP by Amin Foroutan (the weekly look), https://github.com/AminForou/mcp-gsc, MIT License, Copyright (c) 2025 Amin Foroutan
- AI Marketing Skills by Single Grain (keeping what worked), https://github.com/ericosiu/ai-marketing-skills, MIT License, Copyright (c) 2026 Single Grain