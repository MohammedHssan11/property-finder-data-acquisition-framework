# Property Finder Reverse Engineering

<div align="center">
  <img src="diagrams/03-reverse-engineering.png" alt="Reverse Engineering" width="100%">
</div>

## Next.js State Extraction
Property Finder utilizes Next.js for its frontend delivery. In Next.js SSR (Server-Side Rendered) applications, the server injects the complete application state required to hydrate the React components into a script tag:
`<script id="__NEXT_DATA__" type="application/json">`

## Bypassing the DOM
Instead of parsing complex, nested `<div>` and `<span>` classes that change frequently, this framework intercepts this JSON blob directly. This means the scraper has access to the exact data models the developers built, untouched by HTML formatting.

## Recursive DFS Traversal
The specific location of the property data within the Next.js payload varies by country, category, and A/B test routing. 
The system uses a custom `dfs` (Depth-First Search) Python function to recursively walk the JSON AST (Abstract Syntax Tree) until it identifies lists containing known property entity signatures.

## Extraction Domains
- **Property Extraction**: Price, square footage, bed/bath counts.
- **Geolocation Extraction**: Precise latitude and longitude coordinates.
- **Image Extraction**: High-resolution CDN URLs extracted via Regex matching.
- **Agent Extraction**: Brokerage details, agent names, and verification badges.
