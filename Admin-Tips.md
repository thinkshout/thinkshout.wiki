# Admin Tips for thinkshout.com
---

## Blog Posts
Directory Path: `thinkshout > blog > _posts`

New blog post properties, and their options:
* **Type** - Blog posts are filtered by type on the blog landing page, so it's important to categorize blog posts.
 * culture
 * process
 * strategy
 * technology

* **Expertise Tags** - These will appear on the following "What We Do" detail pages. Only the three most recent expertise-type tagged posts will appear at any given time. Here are the following expertise-type tags - to use them, simply add these tags to the "tags" property in the blog:
 * Content Strategy
 * Design
 * Engagement Tools
 * Development

## Team
Directory Path: `thinkshout > _team`

Team members have their own markdown files, i.e. `stephanie-gutowski.md`. Creating a new team file in the directory will automatically order the file appropriately. The order for which these files are listed in the directory indicates the order for which the team members will appear on the page. Small council members will need numbers in front of the file name so their profile pops up to the top of the list, i.e. `01.lev-tsypin.md`.

## Careers
Directory Path: `thinkshout > careers`

### Career Teasers
These appear on the career landing page, i.e. http://thinkshout.com/careers/. They consist of a title and a blurb. Mark "true" under the "active" option, if we are currently hiring that position, and "false" if not.

## Homepage Case Studies
Directory Path: `thinkshout > case_studies`
There is a limit of three.  
* Apply `homepage: true` to the case study, if you want it to be featured on the home page.
* Apply the order to the case studies. For example: 1. (Featured) go into splc.md and apply `order: 1`, 2. apply `order: 2` for hsus-changeforanimals.md, 3. apply `order: 3` for facing-history-redesign.md. 
* Check to make sure no two case studies have the same order.
* Apply "featured_text" to the top most case study file.

Here's a [screenshot](https://cloud.githubusercontent.com/assets/6893715/20571416/381ec494-b15c-11e6-8698-a7b9186b422e.png) of the home page case studies, to help clarify how this system works.