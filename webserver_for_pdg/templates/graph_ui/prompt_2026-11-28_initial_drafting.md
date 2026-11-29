I need help brainstorming creation of a prompt for an LLM.
```
create a single HTML file that contains in-line Javascript that can operate offline and has no external dependencies on third-party libraries other than MathJax or KaTeX. The page should operate offline in any modern web browser. No use of CDNs allowed.

use SVG or HTML DOM rather than HTML `<canvas>`.  use SVG for the background, pan/zoom layer, and edges, and either SVG <foreignObject> or an HTML overlay layer for the nodes.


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
```
What's missing? What edge cases should be added? Where is there inconsistency or a gap?

Is "no external dependencies" too constraining? Would use of libraries other than katex or mathjax reduce the complexity?