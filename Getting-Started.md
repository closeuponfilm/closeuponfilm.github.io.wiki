Close-Up On Film uses the following technologies:

* [Git](//git-scm.com), distributed version control
* [Github.com](//github.com), git repository hosting service
* [Jekyll](//jekyllrb.com), blog-aware static site generator
  * [Ruby](//www.ruby-lang.org), the programming language behind Jekyll
  * [Markdown](//daringfireball.net/projects/markdown), lightweight markup language behind Jekyll

## Setting up GitHub

Whether you're contributing content or part of the development team, the first thing you'll need to do is to set up Git on your local machine. The simplest way to get Git working is to use the [GitHub Desktop app](//help.github.com/desktop/guides/getting-started/setting-up-github-desktop/). Once you've followed the steps to setup the GitHub desktop app, you'll have a GitHub account, which will need to be added to the [closeuponfilm](//github.com/closeuponfilm) organization by an administrator.

Once you've been approved, you can clone the Close-Up On Film repository by using the clone links on the [closeuponfilm.github.io project page](//github.com/closeuponfilm/closeuponfilm.github.io). You'll then use your local repository to make changes, whether that be creating or editing posts, or editing the design of the site. You'll be able to version control your changes using Git before pushing them to the central repository. Once pushed to the central repository, they can be vetted by other team members before being merged into the `master` branch, which is the live version of the site.

## Setting up Jekyll

To preview the website locally, you'll need the Jekyll engine.
To install Jekyll, you will need to first install Ruby.
You can follow the instructions on the [ruby-lang installation guide](//www.ruby-lang.org/en/documentation/installation).
The simplest solution for Windows is to use installer at [rubyinstaller.org](/rubyinstaller.org);
for OS X, run `brew install ruby` in a Terminal if you have [Homebrew](//brew.sh) installed, else you can use one of the methods on the aforementioned [ruby-lang installation guide](//www.ruby-lang.org/en/documentation/installation).

With Ruby installed, check you have the Ruby package manager in a Terminal or Command Prompt with the command `gem --version`. If this fails, you'll need to get RubyGems, either by using the guide on [the RubyGems site](//rubygems.org/pages/download) or, if you're on Windows, by installing the [RubyInstaller devkit](//rubyinstaller.org/add-ons/devkit).

For a more complete guide to Jekyll installation, check out the [Windows installation guide](//jekyllrb.com/docs/windows/#installation) or [Unix-based (Mac OS X, Linux, etc) installation guide](//jekyllrb.com/docs/installation/).