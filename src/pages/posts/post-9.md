---
layout: ../../layouts/MarkdownPostLayout.astro
title: 9 - Calculating how many files got corrupted
description: "My massive photos upload into R2 storage messed up and some files got corrupted! today I am figuring out how many"
image:
    url: "https://images.w73e.com/August%2031%2C%202022/000004020001.jpg"
    alt: "A random photo I chose to use as the cover for this blogpost!"
pubDate: 2026-12-18
tags: ["Astro Project", "Cloudflare", "R2", "Photos", "Corrupted Files"]
---

Good evening friends,

It is currently about 10:30 pm on a friday night and I am a little restless, so I figured I would spend a little time figuring out how many of the photos I uploaded got corrupted.

When I ran the upload a few days ago, I knew that I was uploading about 1,350 photos.  Each photo was pretty much between 10-20 MB as far as I could tell.  Well, when the upload finished I checked the R2 bucket and found some weird and suspicious occurrences.  The first thing that I noticed was that there were these weird file types called "application/octet-stream."  I had never heard of this, and found it odd considering I was really only uploading jpeg files(with one caveat that I will bring up later in this post).  I looked up the file type and was told that this pretty much meant that it was just a random or unknown file type that couldn't be deciphered.  

Another thing I noticed was those files were listed as being 4.1 kb.  Every single application/octet-stream file was 4.1 kb with no exceptions.  There were also some jpeg files with the same size, and none of those files seemed to contain an actual photo.  It's as if only the metadata got uploaded but the really important stuff(the photo itself) didn't upload. I don't know that for sure, but that's kind of my theory.  

The third and final weird thing that I noticed actually gave me some hope, but it's still weird and will have to be fixed.  I mentioned before that I uploaded about 1,350 photos.  What's weird is that my bucket contains 3,210 different objects, over 2x the amount of files I uploaded!  My hope is that the "extra" items in the bucket are corrupted copies of their respective good files.  I want to find out that there are 1350 good files and everything else in the bucket is trash.  So that is tonight's goal.

The first thing I need to do is figure out how to filter my files that are in the bucket.  I will then need to figure out how to delete specific files that match certain characteristics(such as the 4.1 kb file size or the unknown file type).  After I perform those two actions, I will then check out how many items my bucket contains.

It may seem like a trivial task to filter and delete files in the way I hope to.  Every file manager I have ever dealt with makes these things very easy.  R2 storage is not the same.  At any moment I can only view 25 items per page, and I can sort those 25 items by different parameters such as size or file type, but only those 25 items and no more.  I could manually brute force this process and sort each page by size and delete the 4.1 kb items on every page, but that would take probably at least an hour, and I don't have that kind of patience or willpower.

Thankfully I found out the Rclone software is capable of performing some different actions on my R2 bucket and I want to see if I can use that to hack the process and make it way faster.

I can use Rclone to filter by size, file type, or both!  Here is the code I entered on my terminal to do filter by size:

```rclone ls r2:films --max-size 5k --min-size 4k```


I got back a long list of results, but it didn't tell me the total count.  I then ran this code:

```rclone ls r2:films --max-size 5k --min-size 4k | wc -l```


This code is really the same but instead of giving me the crazy long list it only counted each item and returned a total.  The total I got was 1,627.  So now I know that there are 1,627 files that have a size between 4 kb and 5 kb.  I am very confident that every file with that size is bad.  

If I subtract that number from my total object count in my bucket, I get __1,581__.  I found this to be an odd number.  I thought I had uploaded about 1,350 photos.  I did some digging and counted how many .jpg files were in my harddrive that I uploaded out of.  I got exactly 1,581!!  Apparently I had uploaded way more photos than I thought I did, and now I know that I can easily delete all the trash files in my R2 bucket and keep all 1,581 good files.

I ran this code to delete all files in my R2 bucket between 4 kb and 5 kb:

```rclone delete r2:films --min-size 4K --max-size 5K -v```


I checked my bucket on Cloudflare and it looks like everything worked! I am so excited that I was able to do this so much faster and more effectively than if I had brute forced the process.  My next steps will be to try to organize these files in an easier to understand format.  When I first downloaded all these photos from Icloud, it gave me the option to create subfolders that would group photos by their "moment names," or in other words by their date and location.  I thought this would be perfect, because when my film photos are developed, usually I do one roll at a time so each roll would have a different date associated with it, supposedly making it very easy to group each photo with other photos in the same roll.  Turns out, this didn't exactly work for some reason.  There are 46 different folders, and some of them have as little as one photo in them.  This indicates that that specific photo likely had a different moment name than its neighbors in the same roll.  Tomorrow, I hope to look deeper into this and sort them better.  But for tonight, I am done.  It is 11:19, and I am tired.

Goodnight.