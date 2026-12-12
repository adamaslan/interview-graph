# Interactive graph guide

## Where it lives

- Graph UI: `src/components/GraphView.jsx`
- Graph data: `src/data/graphData.js`
- Force layout: `src/graph/forces.js`
- Live site: https://adamaslan.github.io/interview-graph/

## Use it

- Start on the Estate layer, then narrow to Depth, Incidents, AWS map, GHA, Practice, or 66degrees.
- Click a node for its summary, talking points, evidence, and connection walk.
- Use Self-test to blur the talking points before speaking them out loud.
- Start 2h walk for a timed path; use Prev and Next to move through stops.
- Use List view for keyboard-first search.
- Drag nodes to pin them and adjust Spread when the graph gets dense.

## Live versus in review

This public repo deploys to GitHub Pages. Its estate examples are genericized study material. Keep private logistics, contacts, current production metrics, and unreleased interview details out of docs, screenshots, and node text.

## Verification after graph changes

Run `npm test`, `npm run lint`, and `npm run build`. Open the production build and check a layer switch, node selection, self-test, timed walk, list search, and phone-width layout.
