# Data

This project uses **no external dataset**. Every model input is an assumed, illustrative value defined in the notebook:

| Input | Values | Rationale |
|---|---|---|
| Arrival rate λ | 10, 24, 29.5 veh/h (sweep 26–32) | Light, busier and near-capacity peak demand for one station. Not measured. |
| Mean pump occupancy s | 4 min (baseline), 3 min (hypothetical QR scenario, including the check); sweep 3.0–4.0 | Scenario values only. They make no claim about the historical effect of the National Fuel Pass. |
| Pumps c | 1–4 | Typical small-station range. |
| Balking threshold K | 5 waiting vehicles | Assumed for the extension. |
| Master seed | 4042 | Reproducibility. |

Policy background comes from public sources (ICTA National Fuel Pass page; Central Bank of Sri Lanka Annual Report 2022), which are cited in REFERENCES.md. No personal data is used.

## Third-party assets

| Asset | Source | Licence |
|---|---|---|
| Six vehicle models (sedan, taxi, SUV, hatchback, van, delivery) in `docs/models.js` | [Kenney Car Kit 3.1](https://kenney.nl/assets/car-kit), via [OpenGameArt](https://opengameart.org/content/car-kit) | CC0 1.0 (public domain) |
| CEYPETCO sign image in `docs/models.js` | Photo supplied by the author, cropped | Trademark of Ceylon Petroleum Corporation, shown for illustrative context only; no affiliation or endorsement |
| three.js r160 (loaded at runtime) | [jsDelivr](https://cdn.jsdelivr.net/npm/three@0.160.0/) | MIT |
