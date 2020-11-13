## Blog Posts

### Topics
* culture (Culture, Community, and Business)
* process (Project Management and Process)
* strategy (Strategy and Design)
* technology (Technology and Innovation)
* spark (The Weekly Spark)

### Expertise Tags
* Content Strategy
* Design
* Development
* Engagement Tools
* Open Source
* many many more

### Author
If you want more than one author on a post, use the syntax:
~~~
author:
 - rebeccan
 - jules
~~~

**Type**

This changes the landing page hero post type from the default of 'Featured blog post' to whatever you want. 
Example: `type: "Equitable Digital Connections: Featured Post"`

**Image Layout**

`section-image-full:`
* **block** (default - width of blog text)

* **full** (full width of page)  
`{:.full}` on the line immediately following the image code.

* **left** (floated left with text wrapping, manual width)  
`{:.left}` inline (immediately after image tag, no spaces), and as the start of the paragraph:  
`![logo_1.png]({{ site.baseurl }}/assets/images/blog/logo_1.png){:.left .fifty}`This is the start of the next paragraph

* **right** (same as above but right)

* **center** (centered, no text wrapping, manual width)  
`{:.center}` on the line immediately following the image code.

* **widths** are for `left`, `right`, and `center`, and are from `ten` through `ninety` in tens. 
`{:.left .fifty}`

* **section-image1, 2, etc** Can be two or four section images. Otherwise the same as default.

**Captions**

This is the basic caption text, place it immediately after the image (inline, no space):  
`<span class="caption"><i class="fa fa-caret-up"></i>This is a caption</span>`

If you are using it for a `left` or `right` image, place it after the right/left formatting code {:.} and duplicate the formatting code after it, so:  
`![logo_1.png]({{ site.baseurl }}/assets/images/blog/logo_1.png){:.right .fifty}<span class="caption"><i class="fa fa-caret-up"></i>This is a caption</span>{:.right .fifty}`

**Header Images**

To add a header image that will be featured in the blog post, add `header-image:` to the meta data, followed by the path to the image.

This will overwrite the current featured blog post header on the blog landing page.

**Homepage Features**

Case Studies are pulled in based on `homepage: true` and `order:`. The homepage uses the `featured_impact_text` and `featured_client_name`. 

**HTML**

Html must be formatted:  `{% raw %} <your html> {% endraw %}`

## Case Studies

Start with `template.md`, save it using the desired permalink.md. Basic layout data is at the top, set `published: true` to enable access to the case study. 

`active: true` will add it to the Our Work index page  
`homepage: true` will add it to the homepage

* **title** is the title seen in the browser tab.

* **cs-class** is used for special-case web dev, you can leave it blank

* **cs-preview** contains the elements that will be displayed on the homepage and Our Work preview.

* **cs-header** contains the image and text at the top of the detail page

* **cs-intro** is special text and links to start the body content

* **cs-sections** are the blocks of body content and the corresponding images:  
**section-image** is optional, you can either make it full-width, or floated to the right using _either_ `section-image-right: true` or `section-image-full: true`  
**section-title** is optional  
**section-description** uses markdown  
**section-type quote** uses two special fields in place of the title and description - `section-quote` and `section-attribution`.  
**section-type result** uses a very large list of custom fields. See `template.md` or `splc.md` for an example.  

* **cs-cta-url** should be the site link. This will open a new tab by default

## Time Sensitive Content

### Blog Call to Action Blocks

* Content edited here: https://github.com/thinkshout/thinkshout/edit/master/_data/blog-cta.yml

The first CTA block in this file is added to every blog post by default UNLESS you add `cta-id=x` to a particular blog post. In that instance, it will only use the CTA that matches the ID. 


### Upcoming Events:

* Edits: https://github.com/thinkshout/thinkshout/edit/master/_data/events.yml

### Alerts
Edit alerts at https://github.com/thinkshout/thinkshout/blob/stage/_data/alerts.yml

* only have one alert active at a time
* Set `can_dismiss` to TRUE to enable a close button that sets a 30-day cookie.