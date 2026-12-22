---
layout: ../../layouts/MarkdownPostLayout.astro
title: 8 - Uploading Images To Cloud
description: "Learning how to upload film images to cloudflare R2 bucket!!"
image:
    url: "https://database.w73e.com/2026.12.13_2/000062060012.jpg"
    alt: "A random photo I chose to use as the cover for this blogpost!"
pubDate: 2026-12-15
tags: ["Astro Project", "Cloudflare", "R2", "Photos", "Online Storage"]
---
Hello everyone!!

Since my last post, I have gotten what feels like quite a bit done.  My last post was about Astro tags and followed me through a little bit of my journey building this website.  This post, however, is going off the script of the Astro tutorial a little bit.

You might have noticed that each of my blog posts has a little photo attached, and most of them are little Astro photos.  Well, today's goal was to figure out how to upload my own photos and use them on my website.  You might have noticed already, but I figured it out and am already implementing that change in my posts!  

I am not finished with this process of uploading photos - as I will explain in further detail later - but I am well on my way and am feeling very encouraged and excited about my progress so far!

__The Goal__

From the very beginning, my goal for this website was to use it as a sort of library that anyone can visit and see all(or most) of my film photos.  I figured that during the process it would be cool to learn how to build a website at the same time.  I started focusing on learning how to build the website and my plan was to later integrate my original idea of hosting my photos on my website.  

__The Problem__

I didn't think too hard about this at first, but I knew that I was going to have to figure out how to have my website access my photos without being constantly connected to my laptop or something to request them.  I knew that they had to be stored on the cloud someway and somehow.  

__The Research__

My first step of researching how I could do this was to figure out how much data and what kind of data I would be uploading.  My number came out to about 1300 photos at a total of roughly 18 GB.  I looked it up and conveniently, Cloudflare, the service I am using to host my domain, has another service called R2.  R2 simply acts as a storage bucket.  Kind of just like a harddrive that is always accessible to anyone who has the right key to open it.  

R2 fits within my budget for the use case I am going to be using it for, and will probably cost me less than $5/month.  So now my total costs are $2/month for my domain, and $5/month for my cloud image storage, not bad!

__The Second Problem__

As I was getting ready to go along with R2 for storage, I realized that my film photos were not downloaded to any of my devices, and were being held on the cloud already on my Icloud backup.  I at first thought this was a great thing, assuming that I could figure out a way to send my photos straight out of Icloud and into R2.  I really wanted this to work for two reasons.  _One:_ I didn't want to have to download any photos to my laptop or my phone, because I didn't really have the storage or will for that.  _Two:_ My wifi download and upload are relatively slow, and would absolutely bottleneck the process(Think about downloading 18GB and then immediately reuploading 18GB).

As it turns out, there was no easy and reliable way to send that many photos out of Icloud to R2 in a way that R2 could understand and receive.  So my only option was to download and reupload.  

__The Solution__

I connected a 64GB thumb drive to my Mac, formatted it, and set the Icloud photos to download straight to that drive, so I didn't bog down my Macbook's storage.  I could tell this was going to take a long time to download, so I let it go overnight.  I think it took about 6 hours.  I woke up this morning to find that the download finished successfully!!

I also knew that the upload process would be complicated, because in my research I found out that I was going to have to use some code and I was going to have to access my R2 "bucket" with an API through my computer.  I could upload individual files really easy without using the API route.  Knowing that I had 1300 files to upload, I chose not to hit that button 1300 times.  I wanted to automate this process so I could start it and forget it while I was at work.

I had to download this software called Rclone, and I tried to download it through terminal using Brew, but that didn't work because of some compatibility issue. So I downloaded Rclone off the internet.  

I used Rclone to make a new "remote." This remote is specific to my R2 bucket that I want to upload to.  So I configured the remote for my exact needs and got it started this morning.

After I got home from work, I checked it and found that it took about 5 hours to upload.  Not bad.  I checked my bucket and I found files in there! Success!

__The Third Problem__

I looked into some of the files and I found some of them had a file format named "application/octet-stream"
and a lot of files(including individual .jpg photos) had a size of 4.1kb.  I found the file size weird especially because the photos were all 10-20MB originally, and I found it weird that so many files all had the same size. 

Each file(including the application/octet-stream files and the .jpg files) has its own link that I can open to access the photo. I tried opening the URL for some of the 4.1kb files, and none of them worked!  I got a question mark emoji instead.  

Some files, however did work, and display an accurate file size and I can open the URL and it all works fine.  A couple of those photos are on this post and the previous post!  

I am not sure how many files are good and how many are bad,and that is something I will put on my to-do list.  There is no easy way to filter and sort my files in my R2 bucket, so that is something I will have to figure out also.  Regardless, I am out of time tonight and I will hopefully hop back on this track tomorrow!

See you later!


