# Pages

Lay out each page as an index.md within its folder:

```
/niem-releases/index.md
```

If you don't do it this way, links to a page can work inconsistently. Otherwise, we've seen `.../niem-releases/` fail while `.../niem-releases` works. It has always worked as expected when arranged as an index in a folder.

# How to collaborate

The production website (http://niem.github.io/) is whatever is pushed to the [NIEM repo](https://github.com/NIEM/NIEM.github.io/)'s [master branch](https://github.com/NIEM/NIEM.github.io/tree/master). Only push content that is ready for distribution on the main website.

That means you need to do your work on your local machine, and share it with others on your own fork of the NIEM repo.

Pull requests are welcome. Please merge the latest master commit into your commit, so that it can be easily merged.

