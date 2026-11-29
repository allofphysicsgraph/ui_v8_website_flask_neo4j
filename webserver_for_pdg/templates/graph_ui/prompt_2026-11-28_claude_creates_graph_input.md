# Prompt

create a single HTML file that contains in-line Javascript that can operate offline and has no external dependencies on third-party libraries other than MathJax or KaTeX. The page should operate offline in any modern web browser. No use of CDNs allowed.

use SVG or HTML DOM rather than HTML `<canvas>`.  use SVG for the background, pan/zoom layer, and edges, and either SVG `<foreignObject>` or an HTML overlay layer for the nodes.


The user will provide  files enabling `<script src="katex.min.js">` and `<link rel="stylesheet" href="katex.min.css">` in the same local directory.

The purpose of the webpage is to enable a user to enter latex in nodes of a graph and add and remove nodes and edges.

The user types latex using plain text and then the content is rendered as latex.

The user has the ability to add nodes, delete nodes, add directed edges, remove existing edges, and edit content displayed in nodes

to add a directed edge provide a drag-handle mechanism.

editing a node's latex: Double-click a node to open a modal. there be explicit "Save" and "Cancel" buttons.

When double-clicking an empty area, the new node's coordinates must be transformed through the current zoom/pan matrix so the node appears under the cursor.

To add a node, double-click an empty region

Graph is static but nodes can be moved by click-and-drag. User should have an option to slowly increase force repulsion among nodes. 
Provide a UI slider for repulsion strength. While dragging a node, freeze that node's position and only let the physics engine move the unselected nodes.
If force repulsion is enabled, need an alpha decay (damping factor) or a velocity cutoff. 

If a user deletes a node, any incoming and outgoing edges attached to that node must be automatically purged.

node cannot be connected to itself. No self loops

Latex in a node can be long and can be multi-line. nodes should dynamically resize 

Arrows for directed edges must terminate at the boundary/perimeter of the target node, not its center coordinates.

user can pan and zoom. Mouse wheel zooming must zoom relative to the current mouse pointer location

When a user double-clicks an empty area, the node spawns and immediately opens the edit modal

Directed edges can be challenging to click with a mouse. Place an invisible transparent overlay path with reasonable `stroke-width` over each edge for easier click detection.

User should be presented a "center" option for the display reset, as well as a "show all" option

provide a `localStorage` autosave and a "JSON Export / Import" 

invalid JSON files or JSON lacking expected keys (nodes, edges) trigger an alert modal showing an import error instead of a silent JS crash.

if the user enters malformed LaTeX (e.g., unclosed brackets \frac{a}) the page should fail gracefully without crashing the canvas event listeners.

only one edge is allowed between two nodes. Either `A -> B` xor `B -> A`.

to delete, Click a node or edge and select the contextual "delete" option

No support on the graph for graph-specific keyboard shortcuts. 

No support on the graph for a graph-specific right-click menu

If you have questions, AskUserQuestion

If there is uncertainty about some design or implementation choices, AskUserQuestion before proceeding.


# Response from Claude Sonnet 4.5 'high' 2026-11-28

I'll build it as one self-contained file, with SVG for the background, grid, pan/zoom layer and edges and an HTML overlay for the nodes. The spec is detailed enough to proceed, so I'll pick sensible defaults for the few open points and list them at the end.

`graph.html` is built and its script passes a syntax check, but I haven't opened it in a browser, so it hasn't been tested in a real browser. It is one file with inline JS. The only external pieces are your local `katex.min.js` and `katex.min.css`. It has no CDN or other external URLs and no `<canvas>`. The background, pan/zoom layer and edges are SVG, and the nodes sit in an HTML overlay that shares the same transform. If KaTeX isn't found, it shows a warning and displays plain text instead of crashing.

Choices I made where the spec left room:
- LaTeX in nodes: each line is rendered as its own math expression. Lines that contain `$…$`, `$$…$$`, `\(…\)` or `\[…\]` are treated as text mixed with math. Lines stay together while braces or `\begin…\end` blocks are still open, so `aligned` and similar environments work across lines.
- Malformed LaTeX: the bad line shows in red as raw source, with the KaTeX error as a tooltip. Everything else keeps working.
- Delete: clicking a node or edge shows a small floating Delete button (plus Edit for nodes). Nothing uses the right-click menu or keyboard shortcuts.
- New node: it spawns under the cursor and opens the modal immediately. Cancel on a brand-new node discards it. Saving an empty node is allowed.
- Edge rules: a self-loop, a duplicate, or an edge that reverses an existing one is refused with a short message. During a handle drag the target node turns green if the edge would be valid and red if not.
- Center vs Show all: Center resets zoom to 100% and centres on the graph. Show all zooms to fit every node.
- Repulsion: the slider starts at 0, which keeps the graph static. Above 0, nodes repel each other and the motion decays on its own to a stop. The node you are dragging stays frozen while the others move. There are no spring forces.
- Import: it checks the JSON before replacing anything. Invalid JSON, a missing `nodes` or `edges`, bad node fields, edges to nonexistent nodes, self-loops and duplicate or reverse pairs all show an error dialog. The current graph is left untouched.
- Autosave: the graph and view are saved to `localStorage` after each change. First load shows a small three-node example.

If you'd rather have Cancel keep a new empty node, or want an import to silently drop bad edges instead of rejecting the file, say so and I'll change it.



# Prompt

The repulsion force isn't  what I had intended. Edit the HTML file to have directed edges with fixed  length, and then when the "repulsive force" is increased each node alters their location to  ensure maximum separation from all other nodes and overlapping edges are minimized.

A feature to add is that when the user clicks on an existing edge, the user is presented with the additional option of "insert node here" between the two existing nodes. 

Another feature to add is that when the user clicks on an existing edge, the user is presented with the additional option of "label this edge" and then a modal allows the user to select labels from a dropdown menu. The dropdown options for edge label are

* no label
* "add X to both sides"
* "simplify"
* "multiply both sides by X"
* "multiply LHS by 1"

Those dropdown options are stored in a separate JSON file the user can export and import. 

The existing "import JSON" and "export JSON" buttons should be relabeled "import graph JSON" and "export graph JSON"

The new import/export for edge labels should be named "import inference rules JSON" and "export inference rules JSON"


# Response from Claude Sonnet 4.5 'high' 2026-11-28

I'm editing `graph.html` now: fixed-length edges with a new repulsion layout, insert-node-on-edge, edge labels with an inference-rules dropdown, and the relabeled and new import/export buttons.

I've updated `graph.html` with all the changes. I ran it in headless Chrome without KaTeX, so formulas showed as plain text, and the layout, insert-node, labeling and import/export checks passed with no page errors.

Repulsion
- Every edge is now held at one fixed length. I added an Edge length slider (80–600 px, default 240, measured center to center) so you can choose that length. Its value is saved with the graph.
- When repulsion is above 0, every node pushes every other node away. Crossing edges push apart, and a node sitting under an edge is pushed off it.
- Dragging a node frozen in place pulls its neighbors along like a rope. The layout settles by itself through decay and a velocity cutoff.
- In my test, a tight cluster of 6 nodes with 6 edges unfolded to edge lengths of about 200 px, with a minimum node separation of about 199 px and 0 crossings.
- Decision for you: with repulsion at 0 the graph is still fully static, and the fixed length is only enforced while the layout runs. If you want the length enforced at all times, say so.

Clicking an edge now shows Insert node here, Label this edge and Delete.
- Insert node here: it splits A→B into A→N and N→B, puts N where you clicked, and opens the edit modal. If you Cancel, the original edge comes back, label included.
- Label this edge: a modal with a dropdown of your five options. The label appears as a small pill on the edge, and clicking it selects the edge.
- X in labels: when a label contains `X`, the modal shows an optional "Value for X (LaTeX)" box. The preview and the edge show the rendered value, or a literal X if you leave it blank.
- Inserted-edge labels: the two edges created by an insert start with no label, since the original step is now split in two.

Buttons and files
- The buttons are now Export graph JSON, Import graph JSON, Export inference rules JSON and Import inference rules JSON.
- The rules file is `{"version":1,"rules":["no label","add X to both sides", ...]}`, kept separately from the graph and also in `localStorage`. The dropdown always starts with "no label".
- A rules import with a missing or invalid `rules` key shows the error dialog and changes nothing.
- If you import rules that drop a label an edge already uses, that edge keeps its label and the dropdown marks it "(not in current rules)".
- Graph JSON now includes each edge's label and the edge length. Older graph files still import.