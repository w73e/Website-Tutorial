---
layout: ../../layouts/MarkdownPostLayout.astro
title: 7 - Adding tags
description: "Learning how to add tags to my blog posts and have a tag search type function"
image:
    url: "https://images.w73e.com/August%2031%2C%202022/000004020017.jpg"
    alt: "The first photo of mine on my website!! This is me and some friends on top of half dome!"
pubDate: 2026-12-14
tags: ["Astro Project", "Astro Tags","Learning"]
---
Hey guys,

Today I am spending a little bit of time learning how to add a tag search function to my website.  Each of my posts has a short list of tags associated.  This post, for example, is tagged "Astro Project", "Astro Tags", and "Learning."  I am partially in the process of adding a tags page to my website, and so far it works, but you have to enter the specific tag you want in the url for it to work, so it's not exactly a friendly process yet.  It's also caps sensitive, which is less than ideal, but maybe I'll fix that in the future.

It works using this code in a brand new folder in my code:
```
---
import BaseLayout from '../../layouts/BaseLayout.astro';
import BlogPost from '../../components/BlogPost.astro';

export async function getStaticPaths() {
  const allPosts = Object.values(import.meta.glob('../posts/*.md', { eager: true }));

  return [
    { params: { tag: "Learning" }, props: { posts: allPosts } },
    { params: { tag: "Beginning" }, props: { posts: allPosts } },
    { params: { tag: "Setbacks" }, props: { posts: allPosts } },
    { params: { tag: "Getting Better" }, props: { posts: allPosts } },
    { params: { tag: "Successes" }, props: { posts: allPosts } },
    { params: { tag: "Struggles" }, props: { posts: allPosts } },
  ];
}

const { tag } = Astro.params;
const { posts } = Astro.props as { posts: any[] };
const filteredPosts = posts.filter((post: any) => post.frontmatter.tags?.includes(tag));


---
<BaseLayout pageTitle={tag}>
  <p>Posts tagged with {tag}</p>
   <ul>
        {filteredPosts.map((post: any) => <BlogPost url={post.url} title={post.frontmatter.title}/>)}

  </ul>
</BaseLayout>
```

The import base layout line brings in the base layout, which includes the styles, the navigation buttons, and fonts and good stuff like that.  It's literally just the base layout that all of my pages use.

The import blogpost line - I think - brings in the name and URL of each of my blogpost, and gets them ready to be links on the page if they are requested.

When something is imported, it doesn't mean that it will be used on the site, but it does mean it's ready to be called for on that page.  The page is otherwise blind to the rest of the code and cannot call for any information that has not been imported.

The next section is one of the primary things I am learning about today: The ```Export async function```.  As far as I understand, this function makes new pages for each different parameter entered inside the function(_e.g. "w73e.com/tags/learning", "w73e.com/tags/Beginning", "w73e.com/tags/Setbacks", etc._)

The ```const {tag}``` part brings in a constant, or variable, that will be different on each page.  on the page generated for the "Learning" tag, the constant will have a value of "Learning"

There are a few more things that I will explain on this post, but I am out of time for now.  Hopefully later today I can come back and finish this.

