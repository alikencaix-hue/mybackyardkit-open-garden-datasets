# Open Backyard & Agronomic Datasets (CSV & JSON)

Open agronomic reference datasets exported from [MyBackyardKit](https://mybackyardkit.com), covering compost Carbon-to-Nitrogen (C:N) ratios, North American turfgrass specifications, and Square Foot Gardening companion planting relationships.

- **Live Datasets Portal:** https://mybackyardkit.com/datasets/

## Included Datasets

| Dataset | CSV Download | Interactive Calculator | Description |
| :--- | :--- | :--- | :--- |
| **Compost C:N Ratios** | [`compost-cn-ratios.csv`](https://mybackyardkit.com/datasets/compost-cn-ratios.csv) | [`/compost/`](https://mybackyardkit.com/compost/) | Carbon-to-nitrogen ratios, moisture characteristics, and green/brown classifications for common composting materials. |
| **North American Turfgrass Specs** | [`lawn-grass-specs.csv`](https://mybackyardkit.com/datasets/lawn-grass-specs.csv) | [`/lawn/`](https://mybackyardkit.com/lawn/) | Agronomic specifications for cool-season and warm-season turfgrasses, including recommended mowing heights and climate suitability. |
| **Garden Companion Crops** | [`garden-companion-crops.csv`](https://mybackyardkit.com/datasets/garden-companion-crops.csv) | [`/planner/`](https://mybackyardkit.com/planner/) | Square Foot Gardening crop spacing, beneficial companion pairings, and antagonistic plant combinations. |

## Data Dictionary

### 1. Compost C:N Ratios (`compost-cn-ratios.csv`)
- **Material / Feedstock**: Common organic input name (e.g., coffee grounds, dry autumn leaves, kitchen scraps).
- **Category (Green / Brown)**: Nitrogen-rich ("Green") vs. carbon-rich ("Brown") classification for pile balancing.
- **C:N Ratio**: Typical carbon-to-nitrogen ratio (or range) used to target an optimal ~25:1–30:1 compost blend.
- **Moisture & Notes**: Typical moisture level and practical shredding/layering guidance.

### 2. North American Turfgrass Specs (`lawn-grass-specs.csv`)
- **Grass Species / Cultivar Group**: Cool-season or warm-season turfgrass name.
- **Climate / USDA Zone Suitability**: Adapted regions and temperature tolerance across North America.
- **Mowing Height & Growth Habit**: Recommended cut height range and spread type (bunch, rhizomatous, stoloniferous).
- **Sun, Drought & Traffic Tolerance**: Light requirements, water needs, and wear recovery ratings.

### 3. Garden Companion Crops (`garden-companion-crops.csv`)
- **Crop Name**: Vegetable, herb, or flower entry used in raised bed planning.
- **Square Foot Spacing**: Recommended plants per square foot (e.g., 1, 4, 9, or 16 per sq ft).
- **Beneficial Companions**: Neighboring crops that support growth, pollination, or pest deterrence.
- **Avoid / Antagonists**: Incompatible neighbors due to allelopathy, nutrient competition, or shared pests.

## Quick Start (Python / pandas)

Load any dataset directly from the portal using `pandas`:

```python
import pandas as pd

df = pd.read_csv("https://mybackyardkit.com/datasets/compost-cn-ratios.csv")
print(df.head())
```

JSON endpoints and additional exports are available on the [MyBackyardKit Datasets Portal](https://mybackyardkit.com/datasets/).

## License & Attribution

These datasets are published under the **CC BY 4.0** (Creative Commons Attribution 4.0 International) license.

- **Source:** MyBackyardKit (https://mybackyardkit.com)
