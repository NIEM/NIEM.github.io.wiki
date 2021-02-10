
## Helpful links

- [Jekyll](https://jekyllrb.com/docs/home/) - the site generator
- [Kramdown](https://kramdown.gettalong.org/syntax.html) - the Markdown parser Jekyll is using.  Enables some additional markdown syntax, like classes.
- [GH_Pages](https://pages.github.com/) - Hosting the rendered site on GitHUb
- [Available GH-Pages plugins](https://help.github.com/articles/configuring-jekyll-plugins/) - Information about the Jekyll plugins GitHub will run
- [Liquid](https://shopify.github.io/liquid/) - Template language used by Jekyll
- [Graphviz](http://www.graphviz.org/documentation/) - Used to generate dot diagrams

## Starting headers

Recommend beginning with H2 headers (`##`) on markdown pages with a front matter title variable because the title will be rendered as a H1 header.

## Generate a table of contents based on headers

```
- TOC
{:toc}
```

## Import the contents of a file

```
{% include_relative path %}
```

The path should probably be to a markdown file.

Jekyll does not support importing content from [parent directories](https://jekyllrb.com/docs/includes/).

## Include a file from the _includes directory

```
{% include filename %}
```

Pass in a parameter to a template:

```
{% include filename param1="val1" %}
```

## Import a CSV as a table

Use custom function "csv-table.html" to import a CSV file as a table.

- Assumes the first row is the header.
- The CSV file should be stored in the _data directory.
- The file extension does not need to be included with the filename.

```
{% include csv-table.html csv=site.data.filename %}
```

Example:

```
{% include csv-table.html csv=site.data.model.concepts.repTermsPhrases-simple %}
```

## Add a class to an item

Prepend or follow the item with `{:.classname}`.

For example, to add the "table-hover" class to a table:

```
| Col1 | Col2 |
| ---- | ---- |
| a    | b    |
{:.table-hover}
```

## Add an ID to an item 

Follow the item with `{: #id }`.

For example, to add an ID to a quote:

```
> Quote text
{: #quoteid }
```

## Auto-size tables

Add class "table-auto" to the table.

```
| Col1 | Col2 |
| ---- | ---- |
| a    | b    |
{:.table-auto}
```

## Open a link in a new tab

This is a feature provided by Kramdown:

```
[text](url){:target="_blank"}
```

## Copy button on code blocks

Automated - nothing extra required.

## Add valid styling (green) to a blockquote or unordered list

Add the "valid" class.

```
{:.valid}
> Good text

{:.valid}
- One
- Two
- Three
```

## Add invalid styling (red) to a blockquote

Add the "invalid" class.

```
{:.invalid}
> Bad text

{:.invalid}
- Wrong1
- Wrong2
- Wrong3
```

## Sidebar, navigation, and subsection links

Sidebar navigation and previous / next buttons work based off of links set in page front matter.

### Basic

This example is of a page that creates explicit links to four subsections:

```
---
  title: Concepts
  links: 
  - url: /model/concepts/namespace/
  - url: /model/concepts/property/
  - url: /model/concepts/type/
  - url: /model/concepts/facet/
---
```

If no links are provided in the page front matter, defaults to folder info.

### External links

In addition to the url, icon, description, and title can also be include.  Preferably, this information should be captured on the pages themselves, but lets info be assigned for external links:

```
---
  title: Concepts
  links: 
  - url: /model/concepts/namespace/
  - url: /model/concepts/property/
  - url: /model/concepts/type/
  - url: /model/concepts/facet/
  - url: http://www.example.com
    icon: fa-cog
    title: My Example
    description: This page demonstrates ...
---
```

### List of icon links

Using the front matter set up above, an icon list of subpages can be created by an include rather than recreating the necessary html.

```
{% include icon-list.html links=page.links %}
```

## Reference page info and front matter from another file

Example: 

- Reference the front matter from the subset-schema page in another file.  
- Link back to the subset-schema page using a relative link (so the link is valid in a fork).

```bash
# Load the subset page into a variable.  
# Match the URL and return the first item from the result array.
{% assign subsetPage = site.pages 
   | where: "url", "/reference/artifacts/iepd/subset-schema/" | first %}

# Use front matter from the page variable:
{{ subsetPage.description }}

# Link back to the page using a relative url:
[Subset schemas]( {{ subsetPage.url | relative_url }} )
```

## Generate diagrams from DOT files

Requires Graphviz to be installed.

```bash
// Generate filename.dot.png
dot -O -Tpng filename.dot 

// Generate newfilename.png
dot -onewfilename.png -Tpng filename.dot
```
