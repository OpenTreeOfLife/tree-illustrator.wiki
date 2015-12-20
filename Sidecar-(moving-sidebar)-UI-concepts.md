## UI designs for collapsible "sidecar" (compact, fast, discoverable)

Recent commits have streamlined the Tree Illustrator's UI to maximize the
SVG viewport, i.e. our illustration "canvas". Part of this redesign has
been to put the right-hand UI (general editing and inspecting tools) in a
collapsible sidebar. This can be easily brought back into view, either by
clicking its toggle or _(coming soon!)_ by selecting a tree or element in the
illustration.

[moving-sidecar.png]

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
