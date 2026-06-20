# Target Datasets

This extraction framework is the engine behind multiple massive, production-grade real estate datasets published on Kaggle.

## Egypt Property Finder Dataset
- **Volume**: 64K+ Properties
- **Link**: [Kaggle Dataset: Egypt Property Finder](https://www.kaggle.com/datasets/mohammedhassan1112/egypt-property-finder)
- **Coverage**: Cairo, Giza, Alexandria, North Coast, Red Sea.

## UAE Property Finder Dataset
- **Volume**: 20K+ Properties
- **Link**: [Kaggle Dataset: UAE Property Finder](https://www.kaggle.com/datasets/mohammedhassan1112/uae-property-finder)
- **Coverage**: Dubai, Abu Dhabi, Sharjah, Ajman.

## Dataset Structure (JSONL / CSV)
| Column | Type | Description |
|--------|------|-------------|
| `id` | Integer | Unique Property Finder ID |
| `price` | Float | Listed price in local currency |
| `location` | String | Hierarchical location string |
| `bedrooms` | Integer | Number of bedrooms |
| `size_sqm` | Float | Total area in square meters |
| `agent_name` | String | Assigned broker or developer |
| `suspicious_price` | Boolean | True if flagged by internal logic |
| `lat`, `lon` | Float | Map coordinates |

## Machine Learning Applications
These datasets are engineered specifically for:
- **Price Prediction Models (XGBoost / LightGBM)**
- **Geospatial Clustering (DBSCAN / K-Means on lat/lon)**
- **Market Trend Forecasting**
- **Computer Vision (via embedded image URLs)**
