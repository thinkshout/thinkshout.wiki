##Topics
* culture (Culture, Community, and Business)
* process (Project Management and Process)
* strategy (Strategy and Design)
* technology (Technology and Innovation)

##Expertise Tags
* Content Strategy
* Design
* Development
* Engagement Tools
* Open Source

##Image Layout 
`section-image-full:`
* **inline** (default - width of blog text)

* **full** (full width of page)  
`{:.full}` on the line immediately following the image code.

* **left** (inline but floated left with text wrapping, manual width)  
`{:.left .thirty}` inline, and as the start of the paragraph. 

* **right** (same as above but right)  
See above.

* **center** (centered, no text wrapping, manual width)  
`{:.center .fifty}` on the line immediately following the image code.

* **widths** are for `left`, `right`, and `center`, and are from `ten` through `ninety` in tens. 


**Captions**

This is the basic caption text, place it immediately after the image (inline, no space):  
`<span class="caption"><i class="fa fa-caret-up"></i>This is a caption</span>`

If you are using it for a `left` or `right` image, place it after the right/left formatting code {:.} and duplicate the formatting code after it, so:  
`![logo_1.png]({{ site.baseurl }}/assets/images/blog/logo_1.png){:.right .fifty}<span class="caption"><i class="fa fa-caret-up"></i>This is a caption</span>{:.right .fifty}`


