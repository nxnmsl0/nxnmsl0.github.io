# nxnmsl0.github.io

This is my personal website built with GitHub Pages.

## About

Here I share my projects, blog posts, and notes.  
The site is powered by GitHub Pages and Jekyll.

## License

- Website **code** (HTML, CSS, JS, and templates) is licensed under the [MIT License](LICENSE).  
- Website **content** (posts, articles, and images) is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

_config.yml

theme: jekyll-theme-minimal
title: Focus's Homepage
description: Bookmark this to keep an eye on my project updates!

index.md
---
layout: default
title: Home
---
# Welcome to My Blog
Here you’ll find my latest posts.

<ul>
  {% for post in site.posts %}
    <li>
      <a href="{{ post.url }}">{{ post.title }}</a> - {{ post.date | date: "%B %d, %Y" }}
    </li>
  {% endfor %}
</ul>

_posts/2025-09-13-welcome-to-my-blog.md
---
layout: post
title: "Welcome to My Blog"
date: 2025-09-13
author: Focus
tags: [intro, jekyll, yaml]
---

This is my very first blog post using Jekyll and YAML front matter!

I’m learning how layouts and metadata connect to my site.

_layouts/default.html

<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>{{ page.title }} | {{ site.title }}</title>
</head>
<body>
  <header>
    <h1><a href="{{ '/' | relative_url }}">{{ site.title }}</a></h1>
    <p>{{ site.description }}</p>
    <hr>
  </header>

  <main>
    {{ content }}
  </main>

  <footer>
    <hr>
    <p>&copy; {{ site.time | date: "%Y" }} {{ site.title }}</p>
  </footer>
</body>
</html>

_layouts/post.html

---
layout: default
---

<article>
  <h2>{{ page.title }}</h2>
  <p><em>Published on {{ page.date | date: "%B %d, %Y" }} by {{ page.author }}</em></p>

  <div>
    {{ content }}
  </div>
</article>

.gitignore

# Jekyll & GitHub Pages
_site/
.sass-cache/
.jekyll-cache/
.jekyll-metadata

# Ruby / Bundler
vendor/
.bundle/
Gemfile.lock

# Node.js (if you add npm/yarn later)
node_modules/

# macOS / Linux / Windows system files
.DS_Store
Thumbs.db

