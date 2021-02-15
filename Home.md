
## Some Basics


**NIEM GitHub repos**

- These sites are mostly for developers.
- They contain code, release packages, a place to submit issues, etc.
  - One of the sites (repos) here has all of the raw code for the niem.github.io site.
  - One of the repos here has all of the NIEM release packages
  - There are repos here for each of the specifications
- Most general users aren't going to know where to find the information they need here.

**niem.github.io website**

- These should be user-friendly web pages.
- We want to start directing users here as much as possible.  We can still link to the github.com/niem urls as needed, but the links should have clear descriptions of what they are for (e.g., "Submit a new issue" or "Download the 5.0 release package") and be in a place where users should be able to easily find them.

**GitHub Pages background info**

- The niem.github.io website is hosted for free by GitHub (this hosting feature is called "GitHub Pages").
  - GitHub will let you host a static website for each of your GitHub repos if you want.  It's an easy option to set up in the repo settings.
  - Our niem.github.io site is all front-end (HTML, client-side JavaScript, etc.), so we can host it on GitHub.
  - Tools like the SSGT with a back-end (e.g., database, Java code, etc.) cannot be hosted by GitHub.
- Our niem.github.io website is what GitHub hosts for us directly from this repo, which has all of the raw code for the website.
- Once we commit changes to the master branch of this repo, our niem.github.io website automatically starts to update (it takes 5 - 10 minutes to finish).
- You can temporarily stage website changes before deploying them by using a fork (a copy of this NIEM GitHub repo under your own account).  Set up GitHub Pages, commit and push changes, and see what the changes look like on your own version of the site (e.g., https://USER_ACCOUNT.github.io/NIEM.github.io).  
- You can also test website changes quickly and locally on your own machine by following the installation and build instructions for Jekyll.
  
*We are also leveraging GitHub Pages more now to host the pretty versions of the specification HTML files.  You would normally just see the raw HTML on GitHub (lots of tags, no formatting) if you didn't use GitHub Pages to render the HTML.*

## Pages

Lay out each page as an index.md within its folder:

```
/niem-releases/index.md
```

If you don't do it this way, links to a page can work inconsistently. Otherwise, we've seen `.../niem-releases/` fail while `.../niem-releases` works. It has always worked as expected when arranged as an index in a folder.

## How to collaborate

The production website (http://niem.github.io/) is whatever is pushed to the [NIEM repo](https://github.com/NIEM/NIEM.github.io/)'s [master branch](https://github.com/NIEM/NIEM.github.io/tree/master). Only push content that is ready for distribution on the main website.

That means you need to do your work on your local machine, and share it with others on your own fork of the NIEM repo.

Pull requests are welcome. Please merge the latest master commit into your commit, so that it can be easily merged.

## How to publish a local fork

In your forked repo, go to settings and enable GitHub Pages and select the `gh-pages` branch as the source.

To push your local changes in one branch directly to the gh-pages branch of your forked GitHub repo:

```
git push -f upstream branch:gh-pages
```

Where `upstream` is the name locally assigned to your GitHub repo and `branch` is the name of the branch you wish to publish.  (Use `git remote -v` to see remote repo names.)

The `-f` flag forces the commit without doing a merge.  This lets you publish alternate branches as needed (e.g., dev-json, dev-training, dev-newfeature) without having to merge them before they are ready.

Go to https://USERNAME.github.io/NIEM.github.io/ to see your site.

## Merge before you push

When collaborating with others on a branch, please merge other people's commits into your branch before pushing your commits to your fork. This will ensure that others can integrate your changes into their own work without excessive work.