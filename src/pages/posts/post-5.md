---
layout: ../../layouts/MarkdownPostLayout.astro
title: 5 - Adding my Astro code to my actual website!
description: "Moving this website off Netlify, and onto my domain(W73E) with Cloudflare!"
image:
    url: "https://docs.astro.build/default-og-image.png"
    alt: "The word astro against an illustration of planets and stars."
pubDate: 2026-12-12
tags: ["Astro Project", "Netlify", "CLoudflare","Struggles"]
---

Hey there!

A couple days ago, I made some progress in the tutorial and made some updates to my site, I committed them to my Git repository and synced, expecting my Netlify site to update automatically.  Strangely enough, it didn't update for a while.

Yesterday, I got the idea(not necessarily thinking this would fix the issue), to finally switch over from Netlify and put it on my domain.  So I got started.  I deleted the worker that had been putting different HTML on my domain, and I cleared the DNS settings that were related to that old worker.  I then started a new worker and set it to post _this_ astro code onto my domain.  I ran into some weird problems, and it couldn't post.  

Cloudflare does this thing named "build" when you want to post a website.  As far as I understand, building a website is basically the process of taking the code that I have written, and then applying it to the computer that is publicly available, or something.  Anyways, I set out to build the code.  Building is made up of 5 steps:
<ol>
<li> Initializing
<li> Cloning
<li> Installing
<li> Building
<li> Deploying
</ol>

I actually don't really understand what each of these steps does yet, but all I know is that everything works up until the final step, "deploying."  In this post, I hope to properly understand what that step is, and why that step is failing.

Oh yeah, I forgot to mention that the Netlify site actually did end up updating and still works just fine(indicating that my code is fine, and the problem lies withing Cloudflare).

The first thing I am trying is updating VS Code(my code editor).  VS Code contains my Astro extension, and maybe it needed to update to send the correct code to Cloudflare.  I tried that, and that did noting, no surprise I guess.  

I don't really understand what the problem is yet.  What I do know is that the code in my other Git repo _does_ work with Cloudflare, and that this code does not.  So I do think it is actually a code problem, but more specifically a code problem that shouldn't really be too hard to fix, since worst case scenario I should be able to just compare the two and migrate over the important stuff.  

I don't have any more time right now, but I will work on this maybe tomorrow or later today and see if i can figure it out.

I also hope to figure out how to add custom photos to each blog post instead of the normal Astro photos soon, that would be cool.