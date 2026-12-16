# Credit Card Fraud Detection & Risk Analytics

An interactive Power BI dashboard built in an executive dark-mode theme to analyze credit card transaction patterns, fraud incidence, financial loss, state-level geographic risk, high-risk merchant categories, and monthly fraud trends.

![Dashboard Preview](Screenshot%202026-12-17%20004027.png)

## Key Metrics (KPIs)
- **Total Transactions:** `1M`
- **Fraud Rate:** `0.58%`
- **Fraud Cases:** `7,506`
- **Total Fraud Loss:** `$3.99M`

## Dashboard Breakdown
- **Executive Dark Theme:** Styled on a `1280x720` layout with dark navy and slate cards, subtle borders, rounded corners, coral red fraud indicators, and cyan trend lines.
- **Geographic Fraud Risk by State:** US map highlighting state-wise fraud loss concentration.
- **Top 8 Categories by Fraud Cases:** Horizontal bar chart ranking high-risk categories (`grocery_pos`, `shopping_net`, `misc_net`, `shopping_pos`, `gas_transport`, `misc_pos`, `kids_pets`, `entertainment`).
- **Fraud Spikes Over Time:** Monthly line chart tracking fraud fluctuations across the year.
- **Transaction Volume Breakdown:** Donut chart showing transaction distribution by gender (`F` / `M`) and column chart showing transaction volume by state.
- **Interactive Slicers:** Searchable **Filter by Category** and **Filter by State** slicers for dynamic cross-filtering.

## Dataset & Tool
- **Tool:** Microsoft Power BI Desktop
- **Dataset:** Credit Card Transactions Dataset (`fraudTrain.csv`)
