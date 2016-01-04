Welcome to the thinkshout wiki!

# Redesign branch notes

## redesign_2015 
This is the first branch I created, and is based on a brand-new install of Jekyll + Bourbon + Neat with no content from the current site (except for a test blog post). I started with mostly static HTML so I could focus on styling and Sass. The blog, menu, email signup block, and footer are all styled, but are not connected to any data files. These were done before Jessica's most recent design changes, so those components may now be stylistically out of date. 

## 2015-redesign-refactor
I created this branch after the first demo with you & Sean after you expressed interest in keeping the same code base as the current site. This branch takes the current Thinkshout.com Jekyll site - including all content - and replaces Foundation as a front-end framework with Bourbon + Neat. After replacing the front end framework, I got as far as setting up some Sass color variables and fonts. 

How to use these: Whoever takes over the development of this project would probably want to start with 2015-redesign-refactor as a base. They could copy & paste styles from redesign_2015 to rebuild the nav, footer, email block and blog, if desired. 
