---
title: Github Hosted | Jekyll Site Generator |  Windows 7 Themed Website
date: 2026-12-28
tags:
    - Jekyll
    - Github Pages
    - CSS
    - HTML
    - javascript

thumbnail: "https://frutigeraeroarchive.org/images/wallpapers/windows_7/windows_7_2.jpg"
---
# Website link / Overview
***
The Windows 7 website is very basic in content and was my original attempt to make a portfolio, but when creating your own design/theme without implementing anything like Markdown to simplify the process it becomes a never-ending task as you think of new things to add. I stopped working on this project around half a year ago, but thought I would still post an article on what I learned since it helped in creating this website. If I continue this project it would be to remove some of the the filler text on the Posts section of the website, and to continue adding Javascript to help the website truly emulate Windows 7's taskbar and file system.

Here is the link to the Windows 7 Themed website: [Windows 7 Website](https://seventyz.github.io/)
{: style="text-align: center;"}
And here is the Github: [https://github.com/seventyz/seventyz.github.io](https://github.com/seventyz/seventyz.github.io)
{: style="text-align: center;"}

# Jekyll Static Site Generator
***
So the basis of this website and the Windows 7 website is **[Jekyll](https://jekyllrb.com/)**. **Jekyll** is a static site generator that uses markup language and layouts. Jekyll's community has created several templates and styles called **themes**. Unlike this website that uses a [theme](https://github.com/byanko55/jekyll-theme-satellite) by Yankos, I had the idea to attempt to make my own custom Windows 7 Theme for my first website.

I followed the [Step by Step Tutorial](https://jekyllrb.com/docs/step-by-step/01-setup/) to start out. It takes you through the basics of installing Ruby, which is an object-orientated programming language that Jekyll is written in, and building a very basic site. If you would like to create your own site I recommend you follow this tutorial.

Some important notes about this process:

- Don't miss the important tip to prefix all commands with `bundle exec`, which "bundles" together all the required dependencies for use when building the website.
- When running the command `jekyll build` it will create the static site at a directory called **_site**. This folder can cause issues when attempting use host your website with a provider. It is recommended to add the **_site** folder to the **.gitignore** file to avoid these issues.
- Again, when launching the website to view locally use the command `bundle exec jekyll serve`.
- **Do not add to the _site** folder as the contents of the folder are going to be cleaned whenever you build your site, which will destroy any files or folders you have created within the folder.

### Other Info
I did not use Liquid throughout this process, nor did I use Markdown due to needing to be more specific with the overall look and theme. I also did not use any plugins, however I might add some later if I return to this project!

# Github Hosting
***
There are several ways to host a website, and Jekyll has a whole [Deployment](https://jekyllrb.com/docs/deployment/) page with information on how to get started. At the time of beginning this project I had two friends who had hosted their websites previously with [Github Pages](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/creating-a-github-pages-site-with-jekyll), which is free and fairly integrated if you use Github for version control (and you should). Only drawback is that the domain name will begin as \<username\>github.io, but you can configure a [custom domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/about-custom-domains-and-github-pages).

# Creating the Theme
***
So my inspiration was evidently Windows 7, and a handy site I found for most of the assets was [Frutiger Aero Archive](https://frutigeraeroarchive.org/). I already had some experience in creating HTML and CSS from tinkering around prior, but I had never made anything quite like this site.

**What I learned**:
- Flexbox vs Grid: Two different layouts in CSS with different advantages and drawbacks. A video I found particularly helpful was [CSS Flexbox vs Grid](https://www.youtube.com/watch?v=aEj6k-gi9-s) by Coding2GO.
- Responsive Web Design: Although I didn't achieve this super well, it is difficult to create a CSS file that will dynamically change the layout of the content based on the device that is accessing the website. The navigation bar is difficult to translate to mobile, as is the taskbar and will require some rearranging if I decide to work on the project in the future.
- Javascript: Windows 7's start menu has a animation when the mouse hovers over, which I was able to recreate using Javascript. If you take a look at the Github you will see that I was rather frustrated and named some of the imgs' and divs' ids interesting things &#128517;. 
    <div style="width:360px;max-width:100%;"><div style="height:0;padding-bottom:56.11%;position:relative;"><iframe width="360" height="202" style="position:absolute;top:0;left:0;width:100%;height:100%;" frameBorder="0" src="https://imgflip.com/embed/b8zplt"></iframe></div></div>
- Indie Websites: There are a ton of people who want you to create your own independent website and you should! It is an incredibly rewarding experience and there are a ton of tutorials on Youtube. If you want a taste of what you can make in even just a month I recommend you check out some websites on [Neocities](https://neocities.org/browse).

- Blinkies: I found a great way to create some free blinkies that you can see on several other indie websites called [blinkes.cafe](https://blinkies.cafe/). I kept mine simple but there are a lot of fun options! 
    ![blinky](/assets/blinkies/blinkiesCafe-bk.gif "Example Blinky")

I think if I were to work on a project like this again I would use a software or online editor that would allow me to view the edits to CSS as I implement them, as constantly having to refresh a webpage and tab back to the code did take up a lot of time since I wasn't using anything to simplify the HTML like Markdown. Overall I think this was a good project to get back into coding in general.

**Thanks for reading!**
{: style="text-align: center;"}