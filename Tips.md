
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

## Add a class to an item

Follow the item with `{:.classname}`.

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

## Add a button to copy text from an item

Assign the item a unique ID and include "copybutton.html", passing in the name of the ID.

```
> Quote text
{: #quote3 }

{% include copybutton.html id="quote3" %}
```

Typically used with code blocks.

## Add valid styling (green) to a blockquote

Add the "valid" class following the blockquote.

```
> Good text
{:.valid}
```

## Add invalid styling (red) to a blockquote

Add the "invalid" class following the blockquote.

```
> Bad text
{:.invalid}
```

## Add a next section link

This will create a button at the bottom of the page with a link to the index file in a sibling folder.

```
---
  title: Page name
  next: foldername
---
```

The foldername will be used as both the label on the button to the next section, and as the link itself.

Example:

Directory layout:

```
property/
  index.md
type/
  index.md
```

Front matter in property/index.md:

```
---
  title: Property
  next: type
---
```
This creates a "Next Section: Type" button at the bottom of the property index page, linking to the type index page.

Note - there does not seem to be a way to import a variable value into front matter so the value has to be copied each time rather than defined once and referenced.

## Add a next link

This will create a button at the bottom of the page linking to the given page.

Use when linking to something other than the index file in a sibling folder.

```
---
  title: Page name
  next: name
  nextlink: link
---
```

The next value will be used for the button label; the nextlink value will be used for the link.

Example:

Directory layout:

```
json/
  index.md
model/
  property/
    index.md
  type/
    index.md
```

Front matter in property/index.md:

```
---
  title: Property
  next: JSON
  nextlink: ../../json
---
```

This creates a "Next: JSON" button at the bottom of the property index page, linking to the JSON index page.

## Add training navigation buttons

Add overview, modeling, xml, and json buttons to the bottom of the page with the appropriate links.

Add `training: PAGETYPE` to the page's front matter.

Example:

```
---
  title: Property
  training: xml
  next: type
---
```

Valid page types are:

- overview
- modeling
- xml
- json

This requires that there be on overview.md, modeling.md, xml.md, and json.md files in the current directory for the links to work.

The button for corresponding to the current page will be disabled.

## Generate diagrams from DOT files

Requires Graphviz to be installed.

```bash
// Generate filename.dot.png
dot -O -Tpng filename.dot 

// Generate newfilename.png
dot -onewfilename.png -Tpng filename.dot
```
