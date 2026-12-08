# Product Listing Writer

An AI skill that turns messy notes about one product into ready-to-paste listings for **Etsy**, **Amazon KDP** and **Payhip**, with each listing following that store's rules.

Built for small business owners and creators who sell the same digital product, printable or workbook in more than one place and are tired of rewriting it three times.

## What it handles for you

- **Etsy:** a readable title (70–120 characters, 140 max) with the main search phrase up front, exactly 13 tags of 20 characters or fewer, and a clear "instant download, nothing ships" note
- **Amazon KDP:** title + subtitle under 200 characters, a description in KDP-safe HTML under 4,000 characters (tags included), 7 keyword boxes, and none of the wording KDP rejects (prices, "free", reviews, links)
- **Payhip:** a link-friendly description plus the SEO title and SEO description fields
- **No made-up facts:** anything missing from your notes is marked `[CHECK: ...]` and listed at the end, instead of guessed

## How to use it

1. Put the `product-listing-writer` folder where your AI tool keeps skills. You can also ask your AI to install it for you.
2. Call it by name (`/product-listing-writer` in Claude Code, `$` in Codex, `@` in ChatGPT) and paste your notes.
3. Say which stores you want. If you don't, it writes all three.

Works in any tool that reads the open SKILL.md format, including Claude, Claude Code, ChatGPT, Codex, Cursor and Copilot.

---

## Example: messy notes in, three listings out

### What I pasted in

> ok so new product. its a side hustle workbook for beginners, like women who want to start something but dont know where to begin. 48 pgs?? i think 48. sections - picking your idea, pricing (theres a worksheet), money goals, a 90 day plan w weekly check ins, customer tracker. selling pdf on etsy + payhip and paperback on amazon. title idea "side hustle starter workbook". vibe = encouraging not salesy. oh and its printable

### What came back (real output from test run 1, unedited)

> Here are the listings for all three stores. Every title, tag and keyword is under its store's limit. Your page count needs checking before you post, and so do the PDF paper size and the paperback trim size.

#### Etsy

**Title** (140/140)
Side Hustle Starter Workbook for Beginners, Printable Side Hustle Planner PDF, 90 Day Plan, Pricing Worksheet, Money Goals, Customer Tracker

**Tags** (13, all ≤ 20 characters)
side hustle planner · small business plan · business workbook · startup planner · start a business · new business planner · money goals planner · customer tracker · pricing planner · women in business · side income planner · weekly check in · beginner business

**Description**
Want to start a side hustle but don't know where to begin? This printable workbook walks you through it one simple page at a time, from choosing your idea to finding your first customers.

It's made for beginners: the woman with an idea (or three) who's ready to stop circling and start moving.

WHAT'S INCLUDED
• Picking your idea: choose the one you want to start with
• Pricing: a worksheet to help you work out your price
• Money goals: decide what you want your side hustle to bring in
• 90-day plan: break the work into steps, with weekly check-ins to keep you on track
• Customer tracker: keep your first customers organized in one place

[CHECK: 48] pages total.

HOW IT WORKS
• This is an INSTANT DIGITAL DOWNLOAD. Nothing physical will be shipped.
• You'll get a PDF file to download as soon as your payment goes through.
• Print it at home or at a print shop, as many times as you need for your own use.
• Paper size: [CHECK: letter / A4]

You don't need a business degree, a big budget or a perfect plan. You just need a place to start, and this is it.

#### Amazon KDP (paperback)

**Title** (28): Side Hustle Starter Workbook
**Subtitle** (101, so 129 combined): A Beginner's Workbook for Women to Choose an Idea, Price It, Set Money Goals and Follow a 90-Day Plan

**Description** (952/4,000 characters, HTML included; the skill estimated "about 980", see below)
```html
<p><b>You want to start something of your own. You just don't know where to begin.</b></p>
<p>This workbook is for the woman with an idea (or three) and no clear first step. It walks you through starting a side hustle one simple page at a time, so you can stop circling and start moving.</p>
<p>Inside, you'll work through five parts:</p>
<ul>
<li><b>Picking your idea:</b> choose the one you want to start with</li>
<li><b>Pricing:</b> a worksheet to help you work out your price</li>
<li><b>Money goals:</b> decide what you want your side hustle to bring in</li>
<li><b>A 90-day plan:</b> break the work into steps, with weekly check-ins to keep you on track</li>
<li><b>Customer tracker:</b> keep your first customers organized in one place</li>
</ul>
<p>You don't need a business degree, a big budget or a perfect plan. You need a place to start, and this is it.</p>
<p><i>A gentle, practical workbook for beginners who are ready to begin.</i></p>
```

**Keywords** (7 boxes, each ≤ 50 characters, no words from the title)
1. small business planner and journal (34)
2. start a business from home notebook (35)
3. entrepreneur log book for new business owners (45)
4. extra income organizer (22)
5. customer log book (17)
6. product pricing worksheet (25)
7. accountability tracker with weekly reviews (42)

Print details: Page count [CHECK: 48], trim size [CHECK]

#### Payhip

**Title:** Side Hustle Starter Workbook (Printable PDF)

**Description**
You've been thinking about starting something. Maybe you have an idea, maybe you have five, but you're not sure what the first step is. This workbook is that first step.

The Side Hustle Starter Workbook is for beginners, especially women who are ready to build something of their own but don't know where to begin. It gently walks you from "I want to" to "I'm doing it."

Inside you'll find:
• Picking your idea: choose the one you want to start with
• Pricing worksheet: work out what to charge
• Money goals: decide what you want your side hustle to bring in
• A 90-day plan with weekly check-ins, so you always know your next step
• A customer tracker for your first customers

[CHECK: 48] printable pages.

How it works: after checkout, you'll get a download link for the PDF right away. Print the pages at home or at a print shop and start working at your own pace. Nothing is shipped.

**SEO title** (57): Side Hustle Starter Workbook | Printable Beginner Planner
**SEO description** (145): A printable side hustle workbook for beginners. Pick your idea, price your offer, set money goals and follow a 90-day plan with weekly check-ins.

#### To check
- Page count: you said you think it's 48. Confirm it in the final PDF, and make sure the paperback page count is the same.
- PDF paper size (Etsy): letter, A4 or both?
- Paperback trim size (KDP): for example 8.5 x 11.
- Fillable: you said printable, so the listings say printable only. If the PDF can also be filled in on screen, tell me and I'll add that to the Etsy and Payhip listings.

---

## What I changed after testing

I tested the skill in a fresh chat using the messy notes above. It loaded on its own, kept every field under its store's limit and flagged the uncertain page count and the missing sizes instead of guessing them. I also checked every count by hand. Three things needed fixing:

- **The Etsy title filled every last character.** It hit exactly 140/140 by listing every section, so it read like a keyword list. I changed the rule to aim for 70–120 characters and to leave the sections to the tags and description.
- **A tag repeated the title.** "customer tracker" was already in the title, which wastes one of the 13 tag slots. I added a final check that swaps out any tag that repeats a title phrase.
- **The KDP description count was an estimate.** The skill said "about 980" when the real count was 952. It was safe, but the skill is supposed to count, not guess, so I now require exact counts for every field.

The example above is the output from before these fixes, so you can see what the test caught.

## Store rules this skill follows

Limits are current as of December 2026. Stores change their rules, so check the store's help pages if something gets rejected.
