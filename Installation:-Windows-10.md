How to install and display locally the [NIEM.github.io](https://github.com/NIEM/NIEM.github.io/) repository.

- Install [Git](https://git-scm.com/download/win)
- Install [Jekyll](https://jekyllrb.com/docs/installation/windows/)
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
  Dir> Bundle exec jekyll serve
  ```
