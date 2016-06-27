This site uses [Jekyll](http://jekyllrb.com/docs/home/) with compiled Bourbon and Neat. 

Installation:
 - Clone the repo into a local dir: `mkdir ~/Sites/thinkshout`  
`git clone git@github.com:thinkshout/thinkshout.git ~/Sites/thinkshout`
 - cd into the dir and build the gemset: `cd ~/Sites/thinkshout/` 
 - `sudo gem install bundler`
 - `bundle install`

If you get Ruby version error messages, you can fix it by installing the version of ruby you need: 
`rbenv install 2.2.4`
`rbenv local 2.2.4`
...then add the path and `rbenv init` to your `.profile` or similar:
`export PATH="$HOME/.rbenv/bin:$PATH"`
`eval "$(rbenv init -)"` 

After that, you can start the watcher program with `cd ~/Sites/thinkshout;rake serve` and the guard program with `cd ~/Sites/thinkshout;guard`

Note: you will need to have [LiveReload](https://chrome.google.com/webstore/detail/livereload/jnihajbhpnppcggbcgedagnkighmdlei) installed to use guard.

When the site compiles, you can view it at [localhost:4000](http://localhost:4000)