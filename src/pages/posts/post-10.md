---
layout: ../../layouts/MarkdownPostLayout.astro
title: 10 - Organizing my photos in R2
description: "Organizing my photos in R2"
image:
    url: "https://database.w73e.com/2026.12.13_2/000062060017.jpg"
    alt: "A random photo I chose to use as the cover for this blogpost!"
pubDate: 2026-12-19
tags: ["Astro Project", "Cloudflare", "R2", "Photos", "Organizing"]
---

Hello again my wonderful audience,

Last night, I spent a little bit of time attempting to separate and delete the files in my R2 bucket that were corrupted.  I was successful in that goal and now I have 1,581 good files in my bucket, exactly the same amount as I intended to upload in the first place.  Today, I want to spend some time attempting to sort these files.  The way I want to sort the files is by the roll of film they were in.  I want there to be a separate folder for each roll of film, and within that folder the individual .jpg files that represent real photos in that roll.  This, like yesterday's task, is something I could try to brute force, but would take more time and patience than I am willing to expend.  

I think these are the necessary steps in accomplishing this goal reasonably quickly:
1. I want to get a full list of every photo, including the ones I was previously missing, and excluding any duplicates
2. Rename all files in R2 to remove their prefixes(prefixes in R2 act as folders)
2. Compare the list from step 1 against my R2 bucket and delete any files in R2 that don't exist in the harddrive, upload files that exist in the harddrive but not in R2
4. Rename all files in R2 again to add prefixes that I want, that helpfully organize the files by roll
5. Enjoy the fruit of my labor, hopefully seeing many folders in my R2 bucket that are easy to identify, and contain all of my photos

__Step 1__ 
I've been working at this for a good bit and while I haven't found out why the files got all mixed up in the first place, I have been running some commands to sort it and organize it nice.  I ran some code in Terminal to remove all photos from their folders and just put them all in the main folder named "uploads."  I then ran some code to group them all by their group identifier string(Each file is named by 12 numbers, the first ten is the group identifier string, and the last two are the position of the photo in the roll).  Each group got its own folder that is named after it's respective identifier string.  Now I have all the photos neatly organized and have by chance managed to find that there were 11 duplicate photos in the mix, so I separated those out and now I have __1,569__ unique photos organized correctly and neatly.  

I am already going to go a little off script and I hope you'll forgive me for that.  I think I stated previously in another blogpost that I knew that this list of 1,569 is missing photos.  I know that in reality I have about 1,665 film photos.  So now my goal is to figure out which ones are missing, and download them.  I made an album on Apple photos that contains the 1,665 photos.  Then I ran a script on Terminal that would get the file names of every photo in that album, and make a text file with all the names.  I had the terminal compare the list it just made with the actual files in my harddrive.  It found that there were 40 photos within the 1,665 that were duplicates, there were 53 photos that were contained in the 1,665 that my harddrive didn't contain, and there were 3 photos in the 1,665 that were renamed or edited for some reason.

I started going through the duplicates.  I wanted to make sure that they were all cleaned up before going through any other steps.  I was able to pretty quickly see that some of them were perfectly exact duplicates.  I will move all the good photos to a new album excluding any duplicates, and for those perfectly exact duplicates I will have Terminal arbitrarily pick one to add to the new album.  Any duplicate pairs that had different date and times, I would have the program pick the older one, and for the remainder of the duplicates, I had the program flag them and I went through them manually and picked one to keep and one to except from the album. 

 I then ran some code that would compare this new "All Film Photos" album on apple photos to the complete list of files on my harddrive.  The goal of this is to figure out what photos my harddrive is missing.  It came back with a list of missing photos, and I sent a command to make a new album on Apple photos that contains just those missing photos.  I sent another command to download those photos and insert them into the harddrive in the folders they belong in.  After that step completed, I had now officially gotten my harddrive up to date with all the right photos, no duplicates, and organized exactly how I wanted them and in a way that would make the rest of the website building process smooth.

__Step 2-5__
I decided that instead of trying to edit my R2 bucket to match my newly organized harddrive, I would delete the bucket and make a new one, uploading the contents of my harddrive again now that it was how I wanted it.  That was just an overnight process and was way easier.  

__Step 6__
With my new bucket, came new links to access the photos online, so I went through my previous posts and updated the photos with the new links.

This concludes my efforts in updating and organizing my photos in R2, but in the next post I will go into detail about a problem that exists within R2 storage and how I solved it!
