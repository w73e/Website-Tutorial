---
layout: ../../layouts/MarkdownPostLayout.astro
title: 6 - How I am running my code through Cloudflare
description: "I successfully put this code on my domain through Cloudflare!"
image:
    url: "https://database.w73e.com/2026.12.13_2/000062060033.jpg"
    alt: "A random photo I chose to use as the cover for this blogpost!"
pubDate: 2026-12-13
tags: ["Astro Project", "Netlify", "CLoudflare","Struggles"]
---

Yoooooooooo

So it's the same day as when I made and published post 5, but I figured out how to post my code on my domain through cloudflare!! I am literally so happy and excited, now that I can keep updating the site but also through my "brand" domain.  

Apparently the problem I was having was that my code wasn't set up to work with Cloudflare's "worker" and the worker couldn't understand some of the commands my code was sending.  So I had to install some stuff to change my code to be understandable by the CF worker.  

Here's what it took: I had to run this code in my terminal

```
npm install --global cf
```

This didn't work, and this is where I got stuck a couple days ago as well as earlier today.  Turns out I was a simple google search away from finding out that it didn't work because it required permissions that I did not grant it.  So I ran the code using the ```sudo``` command.  The ```sudo``` command, as far as I understand, tells the terminal to run the code as an admin, which much greater permissions.  So here's the code that I ran that _did_ work:

```
sudo npm install --global cf
```

The terminal then gave a warning telling me that I hadn't allowed some of the scripts to install, which to be honest, I didn't know what that really meant or how to fix it. But thankfully, terminal also recommended me this code to fix that problem!

```
npm config set allow-scripts=workerd --location=user
```

I also ran the first code with the ```sudo``` again, just in case.  Then it finally gave me something other than errors and warnings!!  The terminal ran some code that asked me a ton of different questions, mostly about if I would allow it to make changes to my Astro projects, which _of course_ I obliged. 

The next thing I tried to do was start a dev server of my code, so I could see the output of my Astro code on a website, but only locally.  This was important because I was starting a CF dev server, not the dev server I used to run(npm run dev).  I knew that if this dev server would work, then it _might_ work on the real deal internet.  So I ran this command in my VS Code terminal:

```
npx cf dev
```

The terminal told me I couldn't do that because my Astro version was too old(I think I accidentally downgraded my Astro version when I was changing random settings and stuff trying to get this to work, oops).  So I ran a command to update Astro, and then tried starting the dev server again and it worked!!  I was feeling very hopeful at this point..

So I committed and synced my changes in VS Code(This saves the code and sends it to my Github repository), went to Cloudflare and created a worker, connected it to my Git repo, and fired it up.  To my pleasure and surprise, all the steps went through and worked!!  I connected my domain to this worker, and I opened up a new tab and typed in w73e.com, and lo and behold, my very own website came to life in front of my eyes.

I had finally done it, I have my own website, made from scratch, on my domain!  I bought this domain I think a little over a year ago and did nothing with it, other than tie some emails to it so I could have a cool custom email.  I am super happy to finally have my website running on my domain, and I really look forward to continuing through the Astro tutorial!

'Til next time!