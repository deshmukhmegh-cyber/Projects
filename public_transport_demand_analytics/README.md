# Public Transport Demand Analytics (Clustering + Stop Insights)

This project helps transport authorities identify **high-density stop clusters** and support **resource allocation** decisions (service frequency, infrastructure spend, accessibility upgrades) using geospatial + administrative bus stop data.

## What it does
- **Preprocesses NaPTAN-style bus stop data** (lat/long + admin attributes)
- Encodes categorical fields and creates a prepared dataset: `Group24_prepared_bus_stops.csv`
- Runs **K-Means** and **Hierarchical (Agglomerative) Clustering** on standardized coordinates
- Evaluates clustering quality using **Silhouette Score**
- Trains **Random Forest** and **SVM** models to predict cluster labels (can be adapted to predict demand tiers)
- Generates visual outputs: scatter plots, distributions, **dendrogram**, confusion matrix, classification report

## Dataset
Input file: `naptan_data.csv`  
Key fields used: `atco_code, common_name, latitude, longitude, stop_type, bus_stop_type, status, admin_area_ref`  
Note: `usage_category` in the notebook is **heuristic/synthetic** (replace with real usage data for production).

### What I learned
- How to turn raw public transport stop data into a clean, model-ready dataset using structured preprocessing.
- How **hierarchical clustering** reveals density patterns and stop groupings that support real-world resource allocation decisions.
- How to validate clustering quality using **Silhouette Score** and compare algorithms (K-Means vs Agglomerative).
- How to frame stop analytics as a **classification problem** and evaluate models with confusion matrices and classification reports.
- How to communicate insights clearly using visual storytelling (scatter maps, dendrograms, distributions).

### Skills & tools used
- **Python:** pandas, numpy
- **Data preprocessing:** missing-value handling, feature selection, categorical encoding, scaling/standardization
- **Unsupervised ML:** K-Means, Agglomerative Clustering, dendrogram interpretation
- **Model evaluation:** Silhouette Score
- **Supervised ML:** Random Forest, SVM
- **Classification evaluation:** accuracy, precision/recall/F1, confusion matrix
- **Visualization:** matplotlib, seaborn (and optional plotly/folium for geo visualizations)
- **Workflow:** Jupyter Notebook, Git/GitHub version control

## How to run
```bash
pip install pandas numpy scikit-learn scipy matplotlib seaborn plotly folium
jupyter notebook
