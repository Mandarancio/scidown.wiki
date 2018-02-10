# External Files

*SciDown* give you the possibility to split your document in multiple files and import them when needed, you can import your files wherever you want (e.g. you can import inside a floating element), however (logically) only the root YAML header will be parsed as header.

There are **two commands** to include external files: `@include(path)` and `@bib(path)`.

The first include the whole file in the document at the chosen position, the second instead load only the foot references of the external file (and ignore all the rest).

The references in *MarkDown* are defined as:

```markdown
This[^id] will refer to the reference below.

[^id]: foot note
```