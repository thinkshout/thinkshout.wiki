This site uses [Jekyll](http://jekyllrb.com/docs/home/) with compiled Bourbon and Neat. 

Installation:
 - Clone the repo into a local dir: `mkdir ~/Sites/thinkshout`  
`git clone git@github.com:thinkshout/thinkshout.git ~/Sites/thinkshout`
 - cd into the dir and build the gemset: `cd ~/Sites/thinkshout/` 
 - `rvm gemset create tsdotcom --create`
 - `bundle install`
 - `rake develop`

After that, you can start the watcher program with `cd ~/Sites/thinkshout;rake serve` and the guard program with `cd ~/Sites/thinkshout;guard`

Note: you will need to have [LiveReload](https://chrome.google.com/webstore/detail/livereload/jnihajbhpnppcggbcgedagnkighmdlei) installer to use guard.