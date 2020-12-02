Welcome to the github-pages-with-jekyll wiki!


# some notes for log aka journal - here: exploreNetlify


---
2 Dezember 2020 19:09
---
[netlify](https://app.netlify.com/start/repos/pflegende%2Fgithub-pages-with-jekyll-template)

_It looks like this is a Jekyll site, but **you don't have a Gemfile**. This will most likely lead to a broken build. Check out [migrating-your-jekyll-site-to-netlify](https://www.netlify.com/blog/2017/05/11/migrating-your-jekyll-site-to-netlify/) to fix this issue before deploying your site._

# some notes for log aka journal - here: imagesInJekyll 


---
00:40 19.05.2020
---
displaying images in jekyll on github page:

may be a issue for jekyll + github:
the preview is alternate = false:


if preview ok - web is false (image in web not displayed, only in preview)

if preview false - web is ok (image in web displayed, not in preview)

it seems the diff lays down in github.

Why?

The jekyll offerd syntax for image is: `"![](realtive path to root)"`

the github working syntax used the PATH-value taken from PATH-Button (right hand side on github repo)
