Buyut Real Estate Sales Performance Dashboard

This project features a comprehensive Power BI dashboard designed to track and analyze multi-billion dollar real estate transactions in the Egyptian market. Using a clean, green-themed interface, the report provides stakeholders with high-level KPIs and granular insights into buyer behavior, payment trends, and regional performance.
📊 Business Overview

The dashboard monitors over 700bn EGP in total sales volume, providing a multi-dimensional view of the market.
Key Performance Indicators (KPIs)

    Total Sales: 700bn+ EGP.

    Cash Sales: 386bn EGP (54.44% of the market).

    Financed Sales: 323bn EGP (45.56% of the market).

    Off-Plan Sales: 68.15% of total transactions.

    Average Down Payment: 9.84%.

🛠️ Data Architecture

The report utilizes a Star Schema design to maximize query performance and simplify relationship paths between transactional data and analytical dimensions.
Data Model Components

    Bayout Data (Fact Table): Contains transactional data, including Area (SQ.M), Down Payment (EGP), and unit details (beds/baths).

    Location (Dimension): Handles geographical hierarchy from Governates (Cairo, Giza, etc.) down to specific locations.

    Plan (Dimension): Distinguishes between "Off-Plan" and "Ready to Move" properties.

    Unit Type (Dimension): Classifies real estate categories such as Villas, Apartments, and Twin Houses.

    Measures Table: A centralized table housing all analytical logic, including sums, counts, and dynamic labeling.

🚀 Key Features

    Interactive Tooltips: Hovering over regional charts displays a dynamic "Cash vs. Financed" breakdown, providing instant context on local buyer behavior.

    Drill-Through Functionality: Users can select a specific Governate to navigate to a detailed "Unit Sales Summary" page for targeted auditing.

    Granular Filtering: Slicers allow for deep-dive analysis by Governate, Location, Unit Type, and Plan Type.

    Dynamic Context: Features like "Dynamic Region Titles" update automatically based on user selections to enhance clarity.

📈 Market Insights & Opportunities

    Cairo Dominance: Cairo serves as the primary market driver with over 444bn EGP in sales, more than double that of Giza.

    Off-Plan Reliance: The heavy lean toward Off-Plan properties (68.15%) is driven by low entry barriers, such as the ~9.84% average down payment.

    Financing Opportunity: With nearly half of the market relying on financing, there is significant room for "Rent-to-Own" or deferred payment innovations.

    Regional Strategy: The data suggests offering "Bulk Cash Discounts" in high-liquidity regions and "Extended Installment Terms" in financing-heavy areas.

⚠️ Risks and Threats (2026 Outlook)

    Delivery Risk: High reliance on Off-Plan sales poses a threat if construction costs rise or developers face liquidity issues.

    Inflationary Pressure: Rising raw material costs in 2026 may outpace the purchasing power of average buyers.

    Speculation Bubble: High nominal price increases (up to 20% in late 2025/early 2026) may be driven by inflation hedging rather than real utility.
