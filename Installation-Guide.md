This site uses [Jekyll](http://jekyllrb.com/docs/home/) with compiled Bourbon and Neat. 

## Installation
1. You need Ruby. It comes with OSX or install [rbenv](https://github.com/sstephenson/rbenv#homebrew-on-mac-os-x) via Homebrew.
2. Install Bundler if you don't have it, `gem install bundler`.
3. In the root of the project, run `bundle install`.

If you get Ruby version error messages, you can fix it by installing the version of ruby you need:  
`rbenv install 2.3.0`  
`rbenv local 2.3.0`  
...then add the path and rbenv init to your `.profile` or similar:  
`export PATH="$HOME/.rbenv/bin:$PATH"`  
`eval "$(rbenv init -)"`

After that run `gem install bundler` and `rbenv rehash` to pick up the new version.

## Building
1. To build the site, run `bundle exec rake build`.
2. To serve the site locally, `bundle exec rake serve`.

The site should auto-open a new tab using BrowserSync.  
If it does not, you may need to install it:  
`npm install -g browser-sync`

If you don't have NPM, install it with:  
`brew install npm;npm install -g npm@latest;`

When the site compiles, you can view it at [localhost:3000](http://localhost:3000)  
(This should auto-open - you may have to refresh the first time it opens)

If the site is reloading slowly, your can edit the following line in your rakefile:
`system 'bundle exec jekyll serve --watch --baseurl="" --drafts --incremental'`

Removing `'--incremental'` from this line will speed up the reload times. 