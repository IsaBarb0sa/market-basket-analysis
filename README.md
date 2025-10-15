# Market Basket Analysis with Apriori Algorithm

## 1. Project Objective

This project simulates the task of a data analyst in a supermarket, aiming to identify associations between products based on customer purchase history. The analysis seeks to find "association rules" that reveal consumption patterns, such as "if a customer buys product A, what is the probability they will also buy product B?".

These insights are valuable for optimizing marketing strategies, cross-selling, store layout organization, and personalized promotions.

## 2. Dataset

The dataset used is `market.csv`, which contains purchase transactions in a binary format where:
* Each **row** represents a unique transaction (a shopping basket).
* Each **column** represents a product.
* The value **1** indicates that the product was purchased in that transaction, and **0** indicates it was not.

## 3. Methodology and Tools

The analysis was conducted using Python and the following libraries:
* **pandas:** For data loading and manipulation.
* **mlxtend:** For applying the Apriori algorithm and generating association rules.
* **matplotlib** & **seaborn:** For data and results visualization.
* **networkx:** For creating the association rules network graph.

The process followed these steps:
1.  **Rule Mining:** Application of the **Apriori** algorithm to find frequent itemsets.
2.  **Rule Filtering:** The generated rules were filtered to meet the following relevance criteria, ensuring the results are statistically significant and useful for the business:
    * **Minimum Support:** 10%
    * **Minimum Confidence:** 60%
3.  **Relevance Selection (Lift):** The rules were sorted by **Lift**, the metric that indicates the strength of the association between products, disregarding the individual popularity of the items. Rules with `Lift > 1` indicate a strong positive correlation.

## 4. Results and Insights

### Scatter Plot: Validating the Methodology

The plot below was crucial for the analysis, as it allows for the visualization of the relationship between Support, Confidence, and Lift. The lighter-colored points (yellow) represent the rules with the highest Lift, which are the most relevant for the business.

![Scatter Plot](graphics/support_confidence_lift_scatter.png)

### The 5 Most Relevant Rules

The following rules were selected for having the highest **Lift** values, indicating a strong, non-accidental probability of the products being purchased together.

| Antecedent(s) (If a customer buys...) | Consequent (...they also buy) | Support | Confidence | Lift |
| :------------------------------------ | :---------------------------- | :------ | :--------- | :--- |
| `Cheese`, `Bacon`                     | `Butter`                      | 13.8%   | 61.5%      | 1.64 |
| `Bacon`, `Sugar`                      | `Meat`                        | 11.9%   | 63.2%      | 1.63 |
| `Onion`, `Cheese`                     | `Butter`                      | 11.6%   | 60.7%      | 1.62 |
| `Toothpaste`, `Bacon`                 | `Butter`                      | 10.6%   | 60.5%      | 1.61 |
| `Shampoo`, `Hazelnut`                 | `Butter`                      | 10.6%   | 60.5%      | 1.61 |

## 5. Business Applications

Based on the identified rules, the supermarket can implement the following strategies:

1.  **Cross-selling and Store Layout:** The strong association between `Cheese`, `Bacon`, and `Butter` suggests these products should be placed near each other. It's possible to create "breakfast stations" or place butter at strategic points near the deli section to encourage joint purchases.

2.  **Bundle Promotions:** Creating offers like "buy Cheese and Bacon and get a 15% discount on Butter" can increase the average ticket size by leveraging an existing purchasing pattern.

3.  **Content Marketing and Recipes:** The rule `(Bacon, Sugar) -> (Meat)` suggests the preparation of sweet and savory dishes. The supermarket can provide recipes (e.g., "candied bacon meatloaf") on its website or in-store displays, indicating the products' locations to encourage the purchase of all ingredients.

4.  **Personalized Recommendations:** Rules like `(Toothpaste, Bacon) -> (Butter)` reveal routine purchasing patterns. The e-commerce system can use this information to make personalized recommendations in the online cart, such as "customers who bought these items also bought...".

## 6. How to Run the Project

1.  Clone this repository:
    ```bash
    git clone [https://github.com/IsaBarb0sa/market-basket-analysis.git](https://github.com/IsaBarb0sa/market-basket-analysis.git)
    ```
2.  Install the necessary dependencies. Using a virtual environment is recommended.
    ```bash
    pip install -r requirements.txt
    ```
3.  Open the notebook `notebooks/market_basket_analysis.ipynb` in an environment like Jupyter Notebook or VS Code.

4.  Run the cells in the notebook to reproduce the analysis. The notebook is configured to read the `market.csv` file from the `data/` folder.