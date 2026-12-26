# Singapore landmarks in 3D

An interactive map made for a summer camp orientation, where foreign students travel around Singapore virtually within a fixed time.

Students pick landmarks on the map, use the MRT and driving times and costs between them to plan their route, and explore each stop as a 3D model.

**Live site:** https://tobygu122.github.io/singapore-landmarks-3d/

## Places

Marina Bay, Gardens by the Bay, Chinatown, Kampong Glam, Botanic Gardens, Sentosa, Jewel Changi, Sports Hub, NTU, Singapore Zoo, Clarke Quay and Orchard Road.

## Using it

- Click a red marker, or a name in the list, to open its 3D model.
- Hover a name in the list to see the nearest MRT station, and the time and cost by MRT or car.
- Inside a model, drag to orbit, scroll or pinch to zoom, and switch between day, dusk and night. Some places have buttons for closer views.
- The map does not keep time or add up journeys, so the time limit is run separately.

## Running it locally

Everything is in `index.html`. Open it in a browser with an internet connection, since it loads Three.js 0.147.0 from a CDN and its font from Google Fonts.

## Notes

The models are stylised and their layouts approximate. Travel times and costs are estimates for the activity, not for planning real journeys. MRT costs follow the adult card fares published on 26 December 2026, plus the Mandai shuttle and Sentosa monorail. Car costs assume one off-peak metered taxi.

Built with [Claude Code](https://claude.com/claude-code).
