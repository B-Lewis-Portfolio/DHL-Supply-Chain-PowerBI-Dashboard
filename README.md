# Hi
This project is made to be presented due to the amount of detail, but can also tell the story by itself. *Fortunately*, I'm a better narrator - feel free to contact me via LinkedIn so I can showcase it over Zoom. https://www.linkedin.com/in/brandonlewis21/

# DHL Global Supply Chain: SLA Performance & Delivery Delay Analysis (2015–2017)
<img width="1092" height="613" alt="Executive Summary Page 1" src="https://github.com/user-attachments/assets/0a3752b1-00e9-4d6e-b461-8f71d7f561f4" />
<img width="1099" height="614" alt="Root Cause Analysis Operational Deep Dive Page 2" src="https://github.com/user-attachments/assets/e9931fc7-7fbb-445c-9617-27f36094cd31" />

## Why I Built This
As a business and claims analyst - I spend a lot of time digging into details, finding where processes break down, and figuring out what actually causes these issues. In this project I'm tasked with that same goal, but from the shoes of a DHL Global Logistics Manager. My question starts with this: *Why are deliveries arriving late, and where should the team focus first?*

## Executive Summary
At a glance, the numbers tell a clear story about risk versus revenue:
- **Overall SLA Health:** On-Time Delivery (excluding canceled orders) sits at **42.73%**, with an average shipping delay of **0.57 days** across **$3.93M** in total profit.
- **Biggest Red Flag:** **First Class** shipping is **0.00% on time (100% late)** in every single market—even though it brings in the highest profit per order (**$23.22**).
- **Where Delays Pile Up:** An 80/20 Pareto breakdown shows that just **4 product categories** (*Cleats, Men's Footwear, Women's Apparel, and Indoor/Outdoor Games*) drive roughly **70%** of all late order lines.

---

## How I Put It Together
- **Data Cleaning (Power Query):** Loaded and cleaned the raw DataCo Supply Chain dataset, checked date boundaries (2015–2017), and filtered out canceled orders so SLA metrics only measure actual shipping performance.
- **DAX & Metrics:** Built dynamic measures that respond cleanly to slicers:
  - *OTD Rate % (Excl. Canceled)* and *Avg Shipping Delay (Days)*
  - *Late Order Lines* and *Late Delivery %*
  - *Cumulative Late %* to map out the 80/20 Pareto curve
- **Dashboard Design (Power BI Desktop):** Designed a two-page, DHL-branded report with synced slicers (`Year`, `Market`, `Shipping Mode`) for page navigation.

---

## Key Takeaways & What I'd Recommend
- **Fix Premium Shipping Tiers First:** *First Class* is late 100% of the time globally (**1.00 day** avg delay), and *Second Class* has the longest average delay (**1.99 days**).
  - *Next step:* Audit carrier performance on those two tiers and reset promised delivery windows so customers aren't paying extra for missed deadlines.
- **Focus on the Top 4 Categories:** *Cleats* alone drives nearly **14K** late lines, and the top four categories account for the bulk of late volume.
  - *Next step:* Tighten inventory staging, safety stock, and fulfillment workflows for those four categories first instead of trying to fix every SKU at once.
- **Look Closer at High-Risk Lanes & Ongoing Trends:** Monthly late volume stayed remarkably steady at **~2.8K to 3.0K lines** for nearly three years, with specific countries (like *Luxemburgo* at **2.70 days** avg delay) taking the hardest hit.
  - *Next step:* Run targeted carrier and customer reviews on the worst-performing lanes in the Top 10 Countries table. 

---

## Tools & Skills Used
- **Tools:** Power BI Desktop, Power Query, GitHub
- **Skills:** DAX (`CALCULATE`, `DIVIDE`, `ALLSELECTED`, `TOPN`, `CONCATENATEX`), Data Modeling, 80/20 Pareto Analysis, Conditional Formatting, Executive UI/UX Design
- **Data Source:**  *DataCo Smart Supply Chain for Big Data Analysis* (2015–2017)
