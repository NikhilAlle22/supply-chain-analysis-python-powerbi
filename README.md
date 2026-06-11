# Supply Chain Analysis Project

A comprehensive data analysis project examining supply chain operations, delivery performance, and shipment patterns using the DataCo Supply Chain dataset.

## Project Overview

This project performs in-depth analysis of supply chain data to uncover insights about:
- **Shipping Performance**: Analysis of delivery times and shipping delays
- **Order Patterns**: Trends in order processing and fulfillment
- **Delivery Status**: Distribution and patterns across different delivery statuses
- **Temporal Trends**: Monthly and yearly shipping patterns
- **Geographic & Categorical Analysis**: Performance metrics across different dimensions

## Dataset

The project uses the **DataCo Supply Chain Dataset**, a comprehensive dataset for smart supply chain management and big data analysis. This dataset contains real-world supply chain operations data including orders, shipments, products, and customer information.

### Source
- **Kaggle Dataset**: [DataCo Smart Supply Chain for Big Data Analysis](https://www.kaggle.com/datasets/alinoranianesfahani/dataco-smart-supply-chain-for-big-data-analysis?utm_source=chatgpt.com)

### Data Files
- `DataCoSupplyChainDataset.csv` - Main supply chain dataset with complete records
- `DescriptionDataCoSupplyChain.csv` - Dataset description and metadata documentation
- `supply_chain_cleaned.csv` - Cleaned and preprocessed version of the dataset

### Dataset Characteristics
- Contains order, shipping, product, and customer information
- Includes delivery tracking and performance metrics
- Features temporal data, geographic information, and categorical variables
- Used for analyzing shipping efficiency and supply chain operations

## Project Structure

```
Supplychain/
├── supplychain_analysis.ipynb      # Main analysis notebook
├── supply_chain_dashboard.pbix      # Dashboard 
├── README.md                         # This file
├── Data/
│   ├── DataCoSupplyChainDataset.csv
│   ├── DescriptionDataCoSupplyChain.csv
│   └── supply_chain_cleaned.csv
└── Screenshots/                      # Analysis visualizations
```

## Notebook Contents

The analysis notebook (`supplychain_analysis.ipynb`) includes:

### 1. Data Loading & Exploration
- Import required libraries (pandas, numpy, matplotlib, seaborn)
- Load the supply chain dataset
- Initial data inspection and column review

### 2. Data Quality Assessment
- Missing value analysis
- Duplicate detection
- Data type inspection
- Summary statistics

### 3. Data Cleaning & Preprocessing
- Remove irrelevant columns (PII, redundant IDs, empty fields)
- Filter out canceled orders
- Standardize date columns
- Handle missing values

### 4. Feature Engineering
- **Shipping_Days**: Calculate order processing time
- **Delay**: Days shipped beyond schedule
- **Is_delayed**: Binary flag for delayed orders
- **Order_Year, Order_Month, Order_Day**: Temporal features

### 5. Exploratory Data Analysis (EDA)
- Distribution analysis of key metrics
- Categorical value counts for low-cardinality columns
- Correlation and relationship analysis
- Statistical summaries

### 6. Visualizations & Insights
- Shipping delay patterns and trends
- Delivery status distributions
- Temporal analysis (monthly/yearly trends)
- Geographic and categorical performance metrics
- Multiple visualization types (histograms, bar plots, heatmaps, etc.)

### 7. Advanced Analysis
- Performance metrics across different dimensions
- Predictive modeling or statistical testing
- Business insights and recommendations

## Key Metrics

- **Shipping Days**: Time between order and shipping dates
- **Delay**: Deviation from scheduled delivery time
- **Delivery Status**: Shipped, Delivered, Cancelled, etc.
- **On-Time Delivery Rate**: Percentage of orders meeting delivery commitments

## Requirements

### Libraries
- `pandas` - Data manipulation and analysis
- `numpy` - Numerical computing
- `matplotlib` - Data visualization
- `seaborn` - Statistical data visualization

### Environment
- Python 3.7+
- Jupyter Notebook or JupyterLab

## Installation & Setup

1. Clone or download the project:
```bash
cd Supplychain
```

2. Install required libraries:
```bash
pip install pandas numpy matplotlib seaborn
```

3. Open the notebook:
```bash
jupyter notebook supplychain_analysis.ipynb
```

## Usage

1. Open `supplychain_analysis.ipynb` in Jupyter
2. Run cells sequentially from top to bottom
3. The notebook will:
   - Load and clean the data
   - Generate analysis outputs
   - Display visualizations
   - Generate insights and conclusions

## Key Findings

The analysis reveals insights about:
- Shipping performance patterns and bottlenecks
- Order fulfillment timelines
- Delivery reliability metrics
- Impact of various factors on delivery performance

## Outputs

The analysis generates:
- Cleaned dataset with engineered features
- Statistical summaries and descriptive statistics
- Visualizations showing trends and patterns
- Insights for supply chain optimization

## Visualizations & Screenshots

The following visualizations showcase key findings from the analysis:

### Analysis Results

![Screenshot 1](Screenshots/Screenshot%202026-06-09%20230423.png)
*Shipping and delivery performance analysis*

![Screenshot 2](Screenshots/Screenshot%202026-06-09%20230544.png)
*Order patterns and temporal trends*

![Screenshot 3](Screenshots/Screenshot%202026-06-09%20230616.png)
*Delay distribution and performance metrics*

![Screenshot 4](Screenshots/Screenshot%202026-06-09%20230630.png)
*Categorical and geographic analysis*

## Future Enhancements

Potential areas for extension:
- Predictive modeling for delivery delays
- Root cause analysis for late deliveries
- Supply chain optimization recommendations
- Cost-benefit analysis of shipping methods
- Customer satisfaction correlation analysis

## Author

Supply Chain Analysis Project

## License

This project uses publicly available dataset for analytical purposes.

## Notes

- The dataset has been cleaned to remove PII and redundant information
- Canceled orders are excluded from delay analysis
- All date fields are standardized to datetime format
- Missing values are handled appropriately for each column
