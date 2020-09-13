This is the associated wiki space.  I'm not sure how to use this yet. It would make sense to have meta-info here rather than stuff that goes to the output KB web site. 

Remember that it's entirely possible to use github's markup editor to directly edit the site files so _that's not_ something we need to use the wiki for!

# Installing Jekyll locally on Ubuntu 20.04

    sudo apt install ruby      # jekyll is written in ruby
    sudo gem install bundler   # gem is ruby's "apt". bundler is for parsing "Gemfile"s belonging to projects (dependencies, versions, etc)
    cd clavister-docs/kb
    # You should already have a Gemfile from the repo but just in case ... it should contain the lines:
    #     source 'https://rubygems.org'
    #     gem 'github-pages', group: :jekyll_plugins"
    sudo apt install zlib1g-dev  # nokogiri (gem needed by github's standard jekyll package) still haven't fixed their dependencies sigh
    
    bundle install  # go get coffee

For what it's worth, I used the old https://docs.github.com/en/enterprise/2.14/user/articles/setting-up-your-github-pages-site-locally-with-jekyll - the instructions on what the Gemfile needs to contain got lost after that version.  // miol 


## Keeping Jekyll up to date

    cd clavister-docs/kb
    ./update-jekyll.sh    # basically just does "bundle update", which uses the Gemfile

## Building/viewing the site

    cd clavister-docs/kb
    # either:
    ./build.sh            # just builds the html (goes into the _site) folder
    # OR (cooler & better):
    ./serve.sh            # autobuilds when needed and serves it up
                          # REMEMBER: it won't catch changes to _config.yml, you have to ctrl+c and restart!

