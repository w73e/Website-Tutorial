---
layout: ../../layouts/MarkdownPostLayout.astro
title: 12 - Making a tag index page
description: "Learning how to create a new page to index all of my tags"
image:
    url: "https://database.w73e.com/2026.12.06/000061420023.jpg"
    alt: "A random photo I chose to use as the cover for this blogpost!"
pubDate: 2026-12-26
tags: ["Astro Project", "Astro", "Learning", "Fun", "Tax Indexing"]
---

Merry post christmas!

It is the day after christmas and I have a little bit of time to learn more about Astro and today I am going to try to make a tag index page so that anybody can quickly look through all the tags I've used and find posts that contain that tag.

The first thing I will do is make a new page for this index function.  I made a page under my src/tags folder called index.astro.  I gave the page my base page layout which will basically format the page to match the rest of the pages and have the same things(like the navigation menu).  

I took a break from working on this over the Christmas week(super busy week), and I am just now getting back to it, today is January 1st, 2027!

Now I have to add content to my tags page, I am going to try to add a function that automatically searches every blog post, pulls all the tags from each, and generates links for each tag that point to a new page generated automatically for that specific tag.

