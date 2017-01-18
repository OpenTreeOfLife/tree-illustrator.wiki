While the core of an illustration is a single JSON file, a fully reproducible and standalone illustration will need to store its source data (for trees, annotations, style, etc) and perhaps binary assets as well. An illustration is therefore a "folderish" document type that contains nested files and subfolders (or equivalent containers). This notion is used in content management systems (CMS) like Plone and Nuxeo.

This folderish structure can manifest differently in storage (as a git subfolder, or by using path-like keys in a key/value store) or in transit (as an obscured ZIP archive or multi-part file). Anything goes, as long as the internal structure is preserved and each sub-resource (file) can be referenced using a "relative path".

The current (Jan 2017) proposed structure looks something like this:
```shell
my-illustration/
  README.md
  main.json
  main.svg  [latest rendered]
  main.pdf  [latest rendered]
  inputs/
    full-bird-tree.tre
    comparison-trees.nex
    bootstrap-vals-3.csv
    support.csv
  transformed/
    full-bird-tree.to_nexson.json
  images/
    inst-logo.png
  fonts/
    helvetica-bold.ttf
  style/
    main.css
    nature-style.css
```