
### Installation

How to install and display locally the [NIEM.github.io](https://github.com/NIEM/NIEM.github.io/) repository.

- Install [Git](https://git-scm.com/download/win)
- Install [Jekyll](https://jekyllrb.com/docs/installation/windows/)
  - Note: If you have issues with the devkit installation following the installation of Ruby, remove the recent incomplete MSYS2 install using 'Add or remove programs' and follow the instructions [here](https://www.msys2.org/).
- Check out your fork of NIEM.github.io:

  Create a directory & cd to it. e.g., put repo in home directory under folder called "r" for repo; e.g., ~/r/niem/github.io/site

  Git clone out your fork of the NIEM.github.io, from the Windows command line:

  ```
  git clone https://github.com/cchipman6/NIEM.github.io.git site
  ```
- From the command line, 
  
  ```
  Dir> git submodule init
  Dir> git submodule update
  ```

- From the command line, install the right gems:

  ```
  Dir> gem install github-pages bundler
  ```
 
  (from <https://github.com/NIEM/NIEM.github.io/wiki/Installation:-Mac-OS-X>)

- From the command line,

  ```
  Dir> bundle install
  Dir> bundle exec jekyll serve
  ```

### Slow incremental builds?

When updating pages during an incremental build (`bundle exec jekyll serve --incremental`), if it takes a minute to regenerate a page rather than 10 seconds, check to see if you are getting the following warning:

```
Please add the following to your Gemfile to avoid polling for changes: gem 'wdm','>=0.1.0' if Gem.win_platform?
```

To fix this:

1. Add the following line to the end of the Gemfile in the root directory: `gem 'wdm','>=0.1.0' if Gem.win_platform?`
2. Re-run `bundle install`

### Problem with the eventmachine gem?

If you are using windows

- Go to `C:\Ruby##-x64\lib\ruby\gems\{version of ruby}\gems\eventmachine-xxx-x64-mingw32\lib`
- Open `eventmachine.rb`
- Add `require 'em/pure_ruby'` as the first line of code in the file

