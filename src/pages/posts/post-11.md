---
layout: ../../layouts/MarkdownPostLayout.astro
title: 11 - Smoothing the photo selection process
description: "Fixing the sluggy processes in R2"
image:
    url: "https://database.w73e.com/2022.12.05/000034030006.jpg"
    alt: "A random photo I chose to use as the cover for this blogpost!"
pubDate: 2026-12-19
tags: ["Astro Project", "Cloudflare", "R2", "Photos", "Smoothing"]
---

Hello again my wonderful audience,

This is a continuation of post 10, and I go into detail about the problem with R2 storage and how I got around it.

__The Problem__
Now that I had my harddrive up to date, my R2 up to date, and my blog posts up to date, I could consider that slate clean.  I could now work on an upgrade that I have been really excited for.  First, let me explain what the problem is that this upgrade is solving;  by default, Cloudflare's R2 bucket storage doesn't really allow for an easy way to preview files to see what they consist of(or in my case, what the photos look like). I can preview by selecting one and waiting for it to load, but that takes a few seconds per photo, and I can only see one at a time.  Also you can't just scroll through photos, you have to exit back to the menu and then select a different file.  Needless to say, this process would make it very difficult to find the exact photo you want to post and get the link for it.  So I set out to make a program to create a metadata for the photos on my harddrive, so I can seamlessly scroll through the photos and then when I find the one I want to use, I can simply grab the URL in the metadata, copy it, and paste it where I want to.  

__The Solution - Step 1__
First, I had to make the URLs for each photo.  R2 automatically makes URLs for every file, so it can be accessed online, and when you select the photo in R2 it will open a page where you can copy the URL for that specific file.  This process would take way too long though.  Here is how I fixed that: I specifically structured my harddrive files in a way that would be optimal for this process.  I knew that my files were being uploaded within folders, but R2 doesn't really accept things in folders.  When R2 sees an upload that is a folder with a lot of files within, it takes out all the files and adds the name of the folder to the names of the files.  As an example, a file named "File" within a folder named "Folder" would be renamed to Folder/File and the folder would be eliminated leaving only the newly renamed file.  The rest of the URL stays the same for every photo, the only thing that changes is the file name.  So I had AI create a script that I could run on Terminal that would go through every file in my harddrive, get the folder and file name, make the URL for that photo, and add that URL as metadata just for that photo.  I let Terminal go through every file and do this and it took about an hour I think.

__The Solution - Step 2__
On my Mac, I can just select a file, press spacebar and it will open a preview for that photo.  If I press the up or down arrow it will move to the previous or next photo in the folder.  This way I could really quickly go through a lot of photos until I find the photo I want to get the URL for.  I then made a shortcut for when a photo is selected or the preview is opened, and I press a specific key combo, it will copy the photo's URL to my clipboard and I can CTRL-V the URL wherever I want!!

__Conclusion__
With all that said, I think I can finally shift my focus off of the photo organization and shift back into upgrading the website, adding features and changing the overall look.  It has been a while since I've worked on the actual code of the site, and I am very excited to get back into that!

Talk to you later!

