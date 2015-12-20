## UI designs for "sidecar" (moving sidebar)

Recent commits (mid-December 2015) have streamlined the Tree Illustrator's UI to maximize the
SVG viewport, i.e. our illustration "canvas". Part of this redesign has
been to put the right-hand UI (general editing and inspecting tools) in a
collapsible sidebar. This can be easily brought back into view, either by
clicking its toggle or _(coming soon!)_ by selecting a tree or element in the
illustration.

![basic sidecar layout](https://cloud.githubusercontent.com/assets/446375/11920773/a9069cf8-a745-11e5-943e-ab90e0a64b0c.png)

Still, the navigation *within* the sidebar has caused some user confusion.
It features a dense "stack" of collapsing blocks (also known as an
accordion UI), each with lots of additional widgets inside. Perhaps we can
come up with an arrangement that makes it easier for a casual or first-time
user to get around and discover what's possible.

In fact, any solution should strike a balance between several competing objectives:

- **Discoverable** for new and occasional users.
- **Fast and nimble** for experienced users with more complex needs.
- **Space efficient** to maximize the illustration canvas area.
- **Compatible** with a variety of host applications.

Here are a few mockups that try to satisfy all of the above.

#### Verbose "quick tabs"

Here we replace the single toggle widget (right- or left-facing chevron) with a series of tabs, each of which describes an aspect of the illustration. Clicking on any of these will show the sidebar with related UI, or (if it's already open) hide the sidebar entirely.
 
![quick tabs](https://cloud.githubusercontent.com/assets/446375/11920779/a9298286-a745-11e5-8c96-fcb7c4a7a84b.png)

The biggest problem with this design is that it crowds the canvas (esp. the right-hand scrollbar) for a small gain in efficiency. It's also poorly suited to taking us directly to a tree or other major element, since these may have long names.

#### Slimmer tabs

This is the same basic concept with a few refinements:
- Tabs are slimmer in their default (minimized) state, with a defined left edge.
- Tabs can reveal more information on rollover, then toggle the sidebar on click.
- Distinctive icons and colors should become familiar over time.

<img width="663" alt="slim tabs (expanded)" src="https://cloud.githubusercontent.com/assets/446375/11920776/a9198778-a745-11e5-9b4f-61e7c91b253c.png">

<img width="404" alt="slim tabs (collapsed)" src="https://cloud.githubusercontent.com/assets/446375/11920775/a914c760-a745-11e5-9124-585f059e3cd9.png">

<img width="523" alt="slim tabs (rollover)" src="https://cloud.githubusercontent.com/assets/446375/11920774/a911d7f8-a745-11e5-8716-41789365b2cd.png">

#### Quick "jump menu" in a simple sidebar

This design is functional and handles variable text length well, but it's not the most "discoverable" option. It dispenses with multiple tabs and uses a single, simple toggle to show the sidebar. Navigation within the sidebar is done with a combination heading/menu, as shown below. 

<img width="609" alt="jump-menu" src="https://cloud.githubusercontent.com/assets/446375/11920777/a91cc0c8-a745-11e5-824d-dd4d3d0d9aca.png">

<img width="609" alt="jump-menu-open" src="https://cloud.githubusercontent.com/assets/446375/11920778/a9246094-a745-11e5-9651-e73dc00bba65.png">

Thoughts and suggestions are welcome! Note the overlap between some of these designs; hybrid solutions (e.g. verbose tabs with color) are of course possible. 