# Market Basket Analysis with Apriori Algorithm

## Project Overview

This project implements **Market Basket Analysis** using the **Apriori Algorithm**, a data mining technique widely used in retail analytics and e-commerce. The analysis discovers hidden patterns in customer purchasing behavior by identifying which products are frequently bought together, enabling businesses to optimize product placement, cross-selling strategies, and promotional campaigns.

---

### Step 1: Clone or Download the Project

```bash
# If using git
git clone https://github.com/jingfdev/Market-Basket-Analysis.git
cd "Market Basket Analysis with Apriori Algorithm"

# Or manually download and extract the project files
```

### Step 2: Create a Python Environment (Optional but Recommended)

```bash
# Create a new conda environment
conda create -n market-basket python=3.11

# Activate the environment
conda activate market-basket

# Alternative: Using venv
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### Step 3: Install Required Dependencies

The project requires the following Python packages:

```bash
# Install all required packages
pip install pandas mlxtend numpy<2.0

# Or install individually:
pip install pandas           # Data manipulation and analysis
pip install mlxtend==0.22.0  # Machine learning extensions (Apriori, association rules)
pip install numpy<2.0        # Numerical computing (compatible with mlxtend)
```

## References

- **Agrawal, R., Imieliński, T., & Swami, A. (1993)**. Mining association rules between sets of items in large databases.
- **mlxtend Documentation**: http://rasbt.github.io/mlxtend/
- **Pandas Documentation**: https://pandas.pydata.org/docs/
- **Association Rule Learning**: https://en.wikipedia.org/wiki/Association_rule_learning

---

## License

This project is provided for educational purposes. Feel free to modify and extend it for your own analysis.

---

**Author**: ITE-G9 TAN JINGFONG  
**Date**: January 2026  
**Python Version**: 3.8+
