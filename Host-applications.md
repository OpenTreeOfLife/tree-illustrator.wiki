The Tree Illustrator provides a friendly, browser-based app for building and managing a single tree illustration. This is only part of the picture, since we also need to support
 - storage of illustration JSON, source data files (if unpublished), images and other ornaments
 - user authentication and permissions (important for private work and collaboration)
 - sharing and access control for collaborators

For example, our primary goal is to integrate the Tree Illustrator into the existing [Open Tree curation app](https://tree.opentreeoflife.org/curator), to encourage submission and cleanup of new phylogenetic trees. This means we would gather trees and store them in the existing [OpenTree `phylesystem-*` repos](https://github.com/OpenTreeOfLife/phylesystem-1); re-use GitHub's user accounts and authentication; store supporting data (and ornament) files using the existing (temporary, filesystem-based) storage; and possibly embed the Tree Illustrator UI in the curation app.

> **NOTE that this implies that we can store pre-published tree data**, since normally we only store and share published studies and their trees in **phylesystem**. This means we would probably create empty studies and isolate them on private shards that are not pushed to GitHub! 

Other "host applications" (typically these are web frameworks) will support users with different tools and workflows. Here are some of the apps on our current wish list: 
- [iPython/Jupyter notebooks](http://ipython.org/notebook.html) for interactive exploration and dynamic visualization
- [Arbor Workflows](https://github.com/arborworkflows) for analysis and exploration
- a "big tree" server (proposed) to explore trees too large for client-side memory

Tree Illustrator makes certain demands of any host application:
- **distinct users and authentication** (unless only for private/offline use, or anon-only sharing);
- **private, flexible storage** for large files, and some means of **"bundling" files together** for a single illustration;
- **support for modern markup** and browser features required for the Tree Illustrator GUI.

The sharing and storage aspects should be handled using **adaptors** in our Javascript code, so we can use common APIs and avoid messy conditional logic to handle the quirks of each host application. At the moment, this is a circular exploration, as the capabilities of our target hosts will influence the API and expected features.