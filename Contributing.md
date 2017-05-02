## Requirement

* Install the latest version of [Hugo](https://gohugo.io/).

## How to build

    hugo server -w

The above command will serve HTML on localhost and watch/rebuild.

## Contents

* Store contents in `/content/[section name]/`
* File name should be integers in order
* Simply run `hugo new [section name]/[number].md` and build hugo
* Populate `prev` and `next` on the frontmatter.
* For every `*.md`, create `*.txt` to hold the query snippet.
* Assign weight to each `.md` file. Pages with lower weights show up first in the table of contents.

**See `/content/sample`**

## Table of Contents

* Define the sections in [config.toml](https://github.com/dgraph-io/tutorial/blob/master/config.toml) as follows:

```toml
[[menu.main]]
  name = "Sample"
  url = "/sample/"
  identifier = "sample"
  weight = 1
[[menu.main]]
  name = "Intro"
  url = "/intro/"
  identifier = "intro"
  weight = 2

[[menu.main]]
  name = "Basic"
  url = "/basic/"
  identifier = "basic"
  weight = 3
```

  * A section is the topmost directories under `/content`.
  * This step is necessary to give weights to the sections, so that we can order them in table of contents.
  * Section with lower weight shows up first in the table of contents.
