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

**See `/content/sample`**