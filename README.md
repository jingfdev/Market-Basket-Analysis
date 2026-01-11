# Market Basket Analysis with Apriori Algorithm

## Project Overview

This project implements **Market Basket Analysis** using the **Apriori Algorithm**, a data mining technique widely used in retail analytics and e-commerce. The analysis discovers hidden patterns in customer purchasing behavior by identifying which products are frequently bought together, enabling businesses to optimize product placement, cross-selling strategies, and promotional campaigns.

---

<<<<<<< HEAD
## Deep Understanding: Market Basket Analysis

### What is Market Basket Analysis?

Market Basket Analysis (also known as Association Rule Learning) is a data mining technique that reveals relationships between items purchased together in transactions. It answers crucial business questions such as:

- **"What products are frequently purchased together?"**
- **"If a customer buys product A, what is the probability they will buy product B?"**
- **"Which product combinations should we place next to each other?"**

### The Apriori Algorithm

The **Apriori Algorithm** is a foundational algorithm for mining frequent itemsets and generating association rules. It's based on the principle: *"If an itemset is frequent, then all of its subsets must also be frequent."*

#### Key Concepts:

**1. Transaction Database**
- Each transaction represents a customer's purchase at a specific time
- A transaction contains multiple items (products)
- In this project: 38,006 transactions grouped by Member ID and Date

**2. Itemset**
- A collection of one or more items
- **1-itemset**: Single product (e.g., "whole milk")
- **2-itemset**: Pair of products (e.g., "sausage" + "whole milk")
- **k-itemset**: k products together

**3. Support (Supp)**
- The frequency of an itemset in the entire transaction database
- Calculated as: `Support(A) = (Number of transactions containing A) / (Total transactions)`
- **Example**: If "whole milk" appears in 1,000 out of 10,000 transactions, Support = 0.10 or 10%
- **Minimum Support Threshold**: Only itemsets with support ≥ threshold are considered "frequent"
- In this project: `min_support = 0.001` (0.1%)

**4. Association Rule**
- A rule in the form: **If A then B** (written as A → B)
- "A" is the **antecedent** (condition/precursor)
- "B" is the **consequent** (result/conclusion)
- **Example**: {sausage} → {whole milk} means "if customer buys sausage, they likely buy whole milk"

**5. Confidence**
- The conditional probability of buying B given that A is already purchased
- Calculated as: `Confidence(A → B) = Support(A ∪ B) / Support(A)`
- **Example**: If {sausage, whole milk} support = 0.001 and {sausage} support = 0.06, then Confidence = 0.001/0.06 ≈ 1.67%
- Ranges from 0 to 1 (or 0% to 100%)
- **Interpretation**: 1.67% of customers who buy sausage also buy whole milk

**6. Lift**
- Measures how much more likely B is purchased when A is purchased compared to random chance
- Calculated as: `Lift(A → B) = Confidence(A → B) / Support(B)`
- Or: `Lift(A → B) = Support(A ∪ B) / (Support(A) × Support(B))`
- **Interpretation**:
  - **Lift > 1**: Positive correlation (A and B are purchased together more often than by chance)
  - **Lift = 1**: No correlation (A and B are independent)
  - **Lift < 1**: Negative correlation (A and B are purchased less often together)
- In this project: Rules with `lift > 1.0` indicate positive associations

### How Apriori Algorithm Works

**Step 1: Generate 1-itemsets**
- Identify all single items that meet the minimum support threshold
- Example: "whole milk", "yogurt", "sausage", etc.

**Step 2: Generate k-itemsets**
- Combine frequent (k-1)-itemsets to create k-itemsets
- Only keep itemsets where support ≥ minimum support threshold
- Continue until no more frequent itemsets can be generated

**Step 3: Generate Association Rules**
- From frequent itemsets, create rules A → B
- Calculate confidence, lift, and other metrics
- Filter rules based on minimum confidence and lift thresholds

**Step 4: Prune and Rank**
- Remove redundant or low-quality rules
- Sort rules by lift (strongest associations first)

### Why is Lift Important?

Lift is more informative than confidence because it accounts for the **baseline probability** of the consequent:

- **High Confidence, Low Lift**: The rule might only work because the consequent is very popular (e.g., "whole milk" is bought frequently anyway)
- **High Confidence, High Lift**: Strong genuine association between the products

---

## Project Structure and Step-by-Step Setup

### Prerequisites

Before starting, ensure you have:
- **Python 3.8+** installed
- **Conda** or **pip** package manager
- **Jupyter Notebook** or **VS Code with Jupyter extension**

=======
>>>>>>> 3aae5041a29e508f031fb77e6d693a8d25361816
### Step 1: Clone or Download the Project

```bash
# If using git
git clone https://github.com/jingfdev/Market-Basket-Analysis.git
<<<<<<< HEAD
cd "Market Basket Analysis with Apriori Algorithm"
=======
cd "Market Basket Analysis with Apriori Algorithm."
>>>>>>> 3aae5041a29e508f031fb77e6d693a8d25361816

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

<<<<<<< HEAD
**Package Descriptions:**
- **pandas**: For data loading, cleaning, and manipulation
- **mlxtend**: Provides `TransactionEncoder`, `apriori`, and `association_rules` functions
- **numpy**: Required for efficient numerical operations (version constraint ensures compatibility)

### Step 4: Prepare the Dataset

The project uses `Groceries_dataset.csv` which should be in the project directory.

**Dataset Structure:**
```
Member_number | Date       | itemDescription
1000          | 2014-06-24 | whole milk
1000          | 2014-06-24 | pastry
1000          | 2014-06-24 | salty snack
1000          | 2015-03-15 | sausage
...
```

- **38,006 total records**
- **3 columns**: Member ID, Transaction Date, Item Description
- One row per item per transaction

### Step 5: Open and Run the Notebook

```bash
# Using Jupyter Notebook
jupyter notebook MarketBasketAnalysis.ipynb

# Using Jupyter Lab
jupyter lab MarketBasketAnalysis.ipynb

# Or open in VS Code with Jupyter extension
code MarketBasketAnalysis.ipynb
```

### Step 6: Execute Cells in Order

Run each cell sequentially. Here's what each cell does:

#### **Cell 1: Install Dependencies**
```python
%pip install -q pandas mlxtend "numpy<2.0"
```
- Installs required packages quietly (`-q` flag)
- Ensures all dependencies are available in the notebook kernel

#### **Cell 2: Load and Explore Data**
```python
import pandas as pd

df = pd.read_csv('Groceries_dataset.csv')

print("First 5 rows of data:")
print(df.head())

print("\nData Info:")
print(df.info())
```
- Loads the CSV file into a pandas DataFrame
- Displays the first 5 rows
- Shows data structure (column names, data types, memory usage)

**Output:**
- Shows 38,006 entries with 3 columns
- Column types: int64 (Member_number) and object (Date, itemDescription)

#### **Cell 3-4: Install Additional Packages**
```python
!pip install mlxtend==0.22.0
!pip install "numpy<2.0"
```
- Ensures specific versions are installed
- Guarantees compatibility between packages

#### **Cell 5: Data Preprocessing and Market Basket Creation**
```python
# Step 1: Group transactions by customer and date
transactions_df = df.groupby(['Member_number', 'Date'])['itemDescription'].apply(list).reset_index()

# Step 2: Extract items list
dataset = transactions_df['itemDescription'].tolist()

# Step 3: Create binary matrix using TransactionEncoder
from mlxtend.preprocessing import TransactionEncoder

te = TransactionEncoder()
te_ary = te.fit(dataset).transform(dataset)

# Step 4: Convert to DataFrame
basket = pd.DataFrame(te_ary, columns=te.columns_)
```

**Explanation:**
1. **Grouping**: Groups purchases by the same customer on the same date (creates "baskets" of items bought together)
2. **TransactionEncoder**: Converts the list of items into a one-hot encoded matrix where:
   - Rows = transactions (unique customer + date combinations)
   - Columns = product names
   - Values = True (product bought) / False (product not bought)

**Example Output:**
```
   whole milk  pastry  salty snack  sausage  yogurt  ...
0      True    True      True        False     False  ...
1      False   False     False       True      True   ...
2      True    False     False       True      True   ...
...
```

#### **Cell 6: Apriori Algorithm & Association Rules**
```python
from mlxtend.frequent_patterns import apriori, association_rules

# Step 1: Apply Apriori algorithm
frequent_itemsets = apriori(basket, min_support=0.001, use_colnames=True)

# Step 2: Generate association rules
rules = association_rules(frequent_itemsets, metric="lift", min_threshold=1.0)

# Step 3: Sort by lift (strongest associations first)
rules_sorted = rules.sort_values('lift', ascending=False)

# Step 4: Display top 10 rules
print(rules_sorted[['antecedents', 'consequents', 'support', 'confidence', 'lift']].head(10))
```

**Explanation:**
1. **Apriori**: Finds all itemsets with support ≥ 0.1%
   - Result: 750 frequent itemsets found
2. **Association Rules**: Generates rules from frequent itemsets
   - Filters rules with lift > 1.0 (positive correlations only)
3. **Sorting**: Orders rules by lift (descending) to show strongest associations first

**Example Output:**
```
antecedents  consequents  support  confidence  lift
(sausage)    (yogurt, whole milk)  0.00147    0.0244    2.18
(yogurt, whole milk)  (sausage)    0.00147    0.1317    2.18
(sausage, whole milk)  (yogurt)    0.00147    0.1642    1.91
...
```

---

## Key Findings and Business Insights

### Top Association Rules (from the analysis):

**1. {sausage} → {yogurt, whole milk}** (Lift: 2.18)
- Customers who buy sausage are **2.18× more likely** to buy yogurt AND whole milk
- **Business Action**: Create bundles with sausage + yogurt + whole milk for promotional offers

**2. {yogurt, whole milk} → {sausage}** (Lift: 2.18)
- Customers who buy yogurt and whole milk are **2.18× more likely** to buy sausage
- **Business Action**: Place sausages near the yogurt/milk section

**3. {sausage, whole milk} → {yogurt}** (Lift: 1.91)
- Customers who buy sausage and whole milk are **1.91× more likely** to buy yogurt
- **Business Action**: Stock yogurt near the meat and dairy section

### Business Applications:

1. **Cross-Selling**: Recommend products based on current basket contents
2. **Store Layout**: Place highly associated items together to increase simultaneous purchases
3. **Marketing Campaigns**: Create targeted promotions bundling frequently bought items
4. **Inventory Management**: Stock related items together to improve shelf efficiency
5. **Customer Segmentation**: Identify customer purchase patterns and preferences

---

## Parameter Tuning

### Adjusting Minimum Support

```python
# Lower minimum support = more itemsets discovered (but slower)
frequent_itemsets = apriori(basket, min_support=0.0005, use_colnames=True)

# Higher minimum support = fewer itemsets (faster, but misses rare patterns)
frequent_itemsets = apriori(basket, min_support=0.01, use_colnames=True)
```

- **Lower values**: Capture more patterns, including rare combinations
- **Higher values**: Focus on popular items only

### Adjusting Lift Threshold

```python
# Only rules with lift > 1.5 (stronger associations)
rules = association_rules(frequent_itemsets, metric="lift", min_threshold=1.5)

# Include even weak positive associations
rules = association_rules(frequent_itemsets, metric="lift", min_threshold=1.0)
```

---

## Troubleshooting

### Issue: `ModuleNotFoundError: No module named 'pandas'`
**Solution:** Run the first cell to install dependencies, or manually install:
```bash
pip install pandas mlxtend numpy<2.0
```

### Issue: `ValueError: y_array is not 1D`
**Solution:** Ensure the basket matrix contains boolean/numeric values. The `TransactionEncoder` should produce this automatically.

### Issue: No rules generated
**Solution:** Lower the `min_support` threshold in the Apriori algorithm to find more itemsets.

---

## Further Enhancements

1. **Visualization**: Add matplotlib/seaborn to visualize association rules
2. **Different Metrics**: Try `confidence`, `leverage`, or `conviction` instead of `lift`
3. **Time-based Analysis**: Analyze how purchase patterns change seasonally
4. **Customer Segmentation**: Apply clustering to identify different customer types
5. **Product Categories**: Group items by category for higher-level analysis

---

## References

- **Agrawal, R., Imieliński, T., & Swami, A. (1993)**. Mining association rules between sets of items in large databases.
- **mlxtend Documentation**: http://rasbt.github.io/mlxtend/
- **Pandas Documentation**: https://pandas.pydata.org/docs/
- **Association Rule Learning**: https://en.wikipedia.org/wiki/Association_rule_learning

---

=======
>>>>>>> 3aae5041a29e508f031fb77e6d693a8d25361816
## License

This project is provided for educational purposes. Feel free to modify and extend it for your own analysis.

---

**Author**: ITE-G9 TAN JINGFONG  
**Date**: January 2026  
**Python Version**: 3.8+
<<<<<<< HEAD
=======
pip install numpy<2.0        # Numerical computing (compatible with mlxtend)
```
>>>>>>> 3aae5041a29e508f031fb77e6d693a8d25361816
