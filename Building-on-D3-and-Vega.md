Our initial [proof-of-concept app](https://github.com/OpenTreeOfLife/tree-illustrator/tree/master/stylist) is a user-friendly editor based on [Vega](https://github.com/trifacta/vega/wiki), a **declarative grammar** for driving D3 visualizations. This gives us a readily editable format for describing an illustration's data, visual style, and a wide variety of editorial decisions and ornamental effects. The result of these edits can be saved as JSON and shared easily with a CMS or even a simple key/value store.

### Data importers

Vega works by gathering all these choices into a _spec_ or specification, which then drives D3 to create a layout and render it to SVG (or Canvas). Naturally, this includes the dataset(s) to be illustrated. The first data source we want to support is NEXson from the Open Tree docstore, but we should anticipate wanting to use NEXML and other common formats. We'll need a way to translate each of these formats into a uniform data model, a JS object (perhaps called `phylotree`?) with the basic structure required by D3's [hierarchial layouts](https://github.com/mbostock/d3/wiki/Hierarchy-Layout):

 - The main JS object represents the **root node**, whose `children` element contains its child nodes (recursive).

 - Each node (object in this parent/child hierarchy) contains the following properties:
    - a `parent` property pointing back to the parent node;
    - a `children` array for its own child nodes (or this can be empty); and
    - a `depth` property, reflecting its distance from the root (0-based, root node = 0).

- This JS "tree" can contain any number of additional properties on its nodes, which will become available to the user as inputs to style or layout. General properties or metadata should be added to the root node.

To take maximum advantage of Vega's dynamic loading and other features, these importers will ideally be implemented as transforms in the `vg.data` namespace, [for example `vg.data.nexson`](https://github.com/OpenTreeOfLife/tree-illustrator/blob/47d268e29fcc7714179c52e5f0e6752ed7a78835/stylist/nexson.js#L8). The importer will use (or emulate) [D3's **tree** layout](https://github.com/mbostock/d3/wiki/Tree-Layout) to generate thes basic properties.

This also lets us chain additional data transforms after the initial import, to incorporate supporting data from other files, groom the data for more complex layouts, etc.