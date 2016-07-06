This includes general inspiration, useful resources, and a list of other tree-illustration tools for comparison.

### General inspiration and background

Guidelines/challenges for **preparing figures for print**:
- http://www.sigmaplot.com/products/sigmaplot/productuses/prod-uses25.php
- http://cellbio.emory.edu/bnanes/figures/

**Rendering options** (from SVG to print, PNG, etc.) from StackOverflow:<br>
http://stackoverflow.com/questions/12719486/d3-js-graphs-output-into-high-resolution-print-quality-files

### More details on SVG metrics and reliable printing
How can we ensure that printed output **exactly** matches the desired dimensions, font sizes, etc.? It seems that SVG is well suited for this, but its units and dimensioning options are fairly complex.

- [SVG coordinate system and units](http://tutorials.jenkov.com/svg/svg-coordinate-system.html)

- [SVG and DPI, absolute units and user units](http://stackoverflow.com/questions/1346922/svg-and-dpi-absolute-units-and-user-units-inkscape-vs-firefox-vs-imagemagick)

- [Creating and scaling SVG for printer output](http://stackoverflow.com/questions/10599432/creating-and-scaling-svg-for-printer-output)

Example rulers for inches and mm:

- [Conversion between the two](http://commons.wikimedia.org/wiki/File:Mm_to_1_inch_fraction_ruler.svg)

- [Nice detailed rule for cm and mm](http://commons.wikimedia.org/wiki/File:Ruler_Lineal_25_cm_Zentimeter_and_Millimeters_on_DIN_A4.svg)

Handling external resources (images, fonts, etc)

- [W3C guidelines and suggested practices](https://www.w3.org/TR/SVGPrintPrimer12/#jobcontrol) for SVG print jobs. Includes some interesting uses of multipart and multiplex MIME for bundling multi-file illustrations.

- [Detailed discussion of Adobe Illustrator's export options](http://creativedroplets.com/export-svg-for-the-web-with-illustrator-cc/)

- [More discussion of Adobe's options re: fonts and images](http://creativedroplets.com/export-svg-for-the-web-with-illustrator-cc/)

- [Best practices for SVG's `g`, `use`, `defs`, and `symbol`](https://sarasoueidan.com/blog/structuring-grouping-referencing-in-svg/), including caveats for each. See also this [related post](https://css-tricks.com/svg-use-external-source/) regarding the lack of browser support in IE 9-11 for SVG's `use` element with an external file(!), and [this update](https://css-tricks.com/svg-use-with-external-reference-take-2/) that promises support in Microsoft's new Edge browser.

- [Adobe's free Edge Web Fonts might be useful](https://edgewebfonts.adobe.com/)

- [Typical optimization choices for SVG (for web)](https://sarasoueidan.com/blog/svg-tips-for-designers/)

How can we offer ZIP versions of multi-file illustrations?

- Notes on [zip-encoding SVGs for the web](http://calendar.perfplanet.com/2014/tips-for-optimising-svg-delivery-for-the-web/). N.B. this is apparently limited to single files, not folders/bundles. :cry:

- [Various options using `git-archive`, building ZIPs on commit, etc.](http://stackoverflow.com/questions/14293829/github-download-folder-as-zip) (none really satisfactory)

- We could adapt this [tiny JS tool](https://kinolien.github.io/gitzip/); here's the [source repo](https://kinolien.github.io/gitzip/)

- Actually, the **simplest way** looks like [Python's `shutil.make_archive` function](https://docs.python.org/2/library/shutil.html?highlight=shutil#shutil.make_archive). We should be able to archive any illustration (subdirectory) from the API server's local `illustrations-#` repo, storing the result in a lazy cache (or possibly streaming it directly to the web response?).

### Useful resources

See especially the [list of Arbor components](https://github.com/OpenTreeOfLife/tree-illustrator/wiki/Application-architecture#existing-arbor-components-for-possible-adaptionreuse) provided by Curt Lisle.

[jsPhyloSVG](http://www.jsphylosvg.com/)
- uses (depends on?) phyloXML for customized styling
- uses RaphaelJS for rendering

[Vega](http://vega.github.io/vega/) -- visualization grammar for D3
- helps to generalize and apply style/display settings?
  - [online editor](http://vega.github.io/vega-editor/) demonstrates some of this
- alternate rendering in Canvas (for older browsers)
- can store vega settings as JSON, replacing ‘data’ element
- N.B. the original Vega (v1) site is https://trifacta.github.io/vega/

[Vincent](https://github.com/wrobstory/vincent)
- build or manipulate models in Python, translate to Vega 
- probably overkill for working with existing trees

[d3po](http://d3po.org/) 
- another toolkit for building interactive, publication-quality viz in d3
- [d3po examples](https://authorea.com/users/3/articles/3904/_show_article) in an iPython notebook

[sigma.js](http://sigmajs.org/)
- javascript library for interactive graph display
- probably too specialized for our purposes

[react-cursor](https://github.com/dustingetz/react-cursor)
- easy binding of web UI to a JSON state object
- apparently a javascript implementation of [React/Om-style](http://www.lispcast.com/react-another-level-of-indirection) Cursor
- any compelling advantages versus KnockoutJS?


### Other tools for tree viz and illustration

http://tree.bio.ed.ac.uk/software/figtree/ - FigTree

http://mesquiteproject.org/mesquite/mesquite.html - Mesquite

http://ape-package.ird.fr/ - APE in R

http://blog.phytools.org/ - phyTools in R

http://www.geneious.com/ - Genious

http://www.evolgenius.info/evolview/ - EVOLVIEW

http://www.atgc-montpellier.fr/compphy/ - CompPhy

https://github.com/hshyk/PhyloTiler - Phylotiler

https://bitbucket.org/nsegata/graphlan/wiki/Home - GraPhlAn 

http://itol.embl.de/index.shtml - iTOL<br/>
Some good ideas (e.g., saved views). But uses Flash and appears to be proprietary.