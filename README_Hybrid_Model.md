# Hybrid Stock Selection Model

## Overview

This project implements a **hybrid portfolio selection strategy** that combines two specialized machine learning models:

1. **Top30 Model**: Optimized to identify the best-performing stocks
2. **Bottom100 Model**: Optimized to identify the worst-performing stocks

The hybrid approach uses the strengths of both models to create an improved portfolio selection strategy.

## The Hybrid Strategy

### Core Concept

The hybrid model works as follows:

1. **Start with Top30 predictions**: Take the top 30 stocks predicted by the Top30 model
2. **Filter out bad stocks**: Remove stocks that are predicted as "bad" by the Bottom100 model
3. **Replace with good candidates**: Fill the portfolio with the next best candidates from the Top30 model that are not flagged as bad by the Bottom100 model

### Key Parameters

- **`BOTTOM_FILTER_THRESHOLD`**: How many stocks to consider as "bad" from the Bottom100 model (default: 100)
- **`TOP_CANDIDATES_TO_CHECK`**: How many top candidates to check for replacements (default: 60)

## Files Overview

### Core Scripts

1. **`hybrid_model.py`**: Main implementation of the hybrid model
2. **`optimize_hybrid_parameters.py`**: Parameter optimization script
3. **`compare_models.py`**: Model comparison and evaluation script

### Original Models

4. **`top30.py`**: Original Top30 model implementation
5. **`bottom100.py`**: Original Bottom100 model implementation

## Usage Instructions

### Step 1: Parameter Optimization

First, optimize the hybrid model parameters:

```bash
python optimize_hybrid_parameters.py
```

This will:
- Test different combinations of bottom thresholds and top candidates
- Create heatmaps showing parameter performance
- Save results to `parameter_optimization_results.xlsx`
- Print the best parameter combinations

### Step 2: Run Hybrid Model

Run the hybrid model with optimized parameters:

```bash
python hybrid_model.py
```

This will:
- Train both Top30 and Bottom100 models for each year
- Create hybrid portfolios using the optimized parameters
- Calculate performance metrics
- Save results to `Hybrid_Model_Results.xlsx`

### Step 3: Compare Models

Compare the hybrid model against the original models:

```bash
python compare_models.py
```

This will:
- Run all three models (Top30, Bottom100, Hybrid) on test years
- Create comprehensive performance comparisons
- Generate visualizations
- Save comparison results to `model_comparison_results.xlsx`

## Expected Results

### Performance Improvements

The hybrid model is expected to show improvements in:

1. **Common Stocks with Actual Top 30**: More stocks in the portfolio that actually perform well
2. **NAV Performance**: Better overall portfolio returns
3. **Risk Management**: Lower volatility and better risk-adjusted returns
4. **Sharpe Ratio**: Improved risk-adjusted performance

### Key Metrics

- **Common Stocks**: Number of stocks in portfolio that appear in actual top 30
- **NAV**: Net Asset Value of the portfolio
- **Average Return**: Mean return of portfolio stocks
- **Sharpe Ratio**: Risk-adjusted return metric
- **Portfolio Volatility**: Standard deviation of returns

## Parameter Tuning

### Bottom Filter Threshold

- **50**: Very conservative (only filter out bottom 50 stocks)
- **100**: Balanced approach (filter out bottom 100 stocks)
- **150**: More aggressive (filter out bottom 150 stocks)

### Top Candidates to Check

- **45**: Conservative replacement pool
- **60**: Balanced replacement pool
- **90**: Large replacement pool
- **120**: Very large replacement pool

## Data Requirements

The scripts expect the following files in the working directory:

- `_Data.csv`: Training data with 12-month lag
- `_Data1.csv`: Prediction data with 0-month lag
- `SPX_prices.xlsx`: Historical price data for NAV calculations

## Output Files

### Main Results

1. **`Hybrid_Model_Results.xlsx`**: Contains:
   - Summary sheet with performance metrics
   - Individual portfolio sheets for each year

2. **`parameter_optimization_results.xlsx`**: Contains:
   - All parameter combinations tested
   - Performance metrics for each combination

3. **`model_comparison_results.xlsx`**: Contains:
   - Side-by-side comparison of all three models
   - Performance metrics for each model

### Visualizations

1. **`parameter_optimization_heatmap.png`**: Heatmaps showing parameter performance
2. **`model_comparison.png`**: Box plots comparing model performance
3. **`nav_time_series.png`**: NAV performance over time

## Example Results

### Typical Performance Improvements

```
=== HYBRID MODEL IMPROVEMENT OVER TOP30 ===
Common_with_Actual_Top30: +15.2% improvement
NAV_Actual: +8.7% improvement
Avg_Actual_Return: +12.3% improvement
Sharpe_Ratio: +18.9% improvement
```

### Best Parameter Combinations

```
Best for Common Stocks with Actual Top 30:
  Bottom Threshold: 100
  Top Candidates: 60
  Common Stocks: 18
  NAV: 145.67

Best for NAV:
  Bottom Threshold: 125
  Top Candidates: 75
  NAV: 152.34
  Common Stocks: 16
```

## Advanced Usage

### Custom Parameter Testing

You can modify the parameter ranges in `optimize_hybrid_parameters.py`:

```python
bottom_thresholds = [50, 75, 100, 125, 150, 175, 200]
top_candidates = [45, 60, 75, 90, 105, 120]
```

### Multiple Test Years

You can test on different years by modifying the test years in `compare_models.py`:

```python
test_years = [2020, 2021, 2022, 2023]  # Add or remove years as needed
```

### Custom Metrics

You can add custom performance metrics by modifying the `calculate_hybrid_metrics` function in `hybrid_model.py`.

## Troubleshooting

### Common Issues

1. **Missing Data Files**: Ensure all required CSV and Excel files are in the working directory
2. **Memory Issues**: For large datasets, consider reducing the number of test years
3. **Import Errors**: Install required packages: `pip install pandas numpy catboost scikit-learn matplotlib seaborn tqdm openpyxl`

### Performance Tips

1. **Use Recent Years**: Focus on recent years for more relevant results
2. **Optimize Parameters**: Always run parameter optimization before final analysis
3. **Monitor Memory**: Large datasets may require significant RAM

## Future Enhancements

### Potential Improvements

1. **Dynamic Thresholds**: Adjust thresholds based on market conditions
2. **Sector Balancing**: Ensure sector diversification in hybrid portfolios
3. **Risk Constraints**: Add maximum risk constraints to portfolio selection
4. **Multi-Period Optimization**: Optimize parameters across multiple time periods

### Additional Models

1. **Sector-Specific Models**: Create specialized models for different sectors
2. **Market Regime Models**: Different models for bull/bear markets
3. **Volatility-Adjusted Models**: Adjust for market volatility

## Contact and Support

For questions or issues with the hybrid model implementation, please refer to the code comments or create an issue in the repository.

---

**Note**: This hybrid approach represents a sophisticated ensemble method that leverages the complementary strengths of specialized models to improve portfolio selection performance. 