# Customer Segmentation & Marketing Performance Analysis | Power BI

An interactive customer analytics project analysing **2,213 customer records** using Recency, Frequency, and Monetary (RFM) analysis to identify customer behavioural segments and examine marketing campaign acceptance patterns.

The project applies quantile-based RFM scoring to classify customers into six behavioural segments and explore how customer purchasing behaviour relates to campaign acceptance.

**Tools:** Power BI • DAX • RFM Analysis • Data Modelling • Data Visualization

---

## 📊 Dashboard Preview

![Customer Segmentation and Marketing Performance Dashboard](<Customer Segmentation Dashboard..jpg>)

The dashboard supports interactive exploration through customer-segment filtering and cross-filtering between visuals.

---

## 📌 Project Overview

Understanding customer value and purchasing behaviour helps businesses make informed decisions about customer engagement, retention, and marketing strategies.

This project applies **Recency, Frequency, and Monetary (RFM) analysis** to group customers according to their purchasing behaviour. It also examines campaign acceptance patterns across the resulting customer segments, using campaign response information available in the original dataset.

The analysis addresses the following questions:

- How are customers distributed across behavioural segments?
- Which segments demonstrate stronger or weaker RFM characteristics?
- How does campaign acceptance vary across customer segments?
- Which customer groups may require additional engagement or retention strategies?
- How can customer segmentation support more targeted marketing decisions?

## 📈 Analysis Scope

| Area | Description |
|---|---|
| Customer records | 2,213 |
| Dataset fields | 47 columns |
| Segmentation method | Quantile-based RFM analysis |
| Scoring dimensions | Recency, Frequency and Monetary |
| Scoring scale | 1–5 for each dimension |
| Customer groups | Six behavioural segments |
| Visualization | Interactive Power BI dashboard |

## 🔍 RFM Methodology

RFM analysis evaluates customers using three dimensions:

- **Recency:** How recently a customer made a purchase. More recent purchases receive higher scores.
- **Frequency:** How often a customer purchases. More frequent purchasing receives higher scores.
- **Monetary:** How much a customer spends. Higher spending receives higher scores.

Each dimension is assigned a score from **1 to 5**, producing an RFM profile for each customer.

### Quantile-Based Scoring

The project uses a quantile-based approach to score customers relative to the distribution of the dataset.

The process involves:

1. Ranking customers by Recency, Frequency, and Monetary values.
2. Dividing the ranked customer population into five relative groups for each dimension.
3. Assigning scores from 1 to 5 based on each customer's position.

The ranking directions reflect the meaning of each RFM dimension:

- **Recency:** Ranked in ascending order, so more recent purchases receive higher scores.
- **Frequency:** Ranked in descending order, so more frequent purchases receive higher scores.
- **Monetary:** Ranked in descending order, so higher spending receives higher scores.

The three individual scores are combined to generate an **RFM Code** and an **RFM Total Score**, which ranges from 3 to 15.

Because customers may have tied values, the resulting scoring groups may not contain exactly equal numbers of customers.

## 👥 Customer Segmentation

The quantile-based RFM scores are used to classify customers into six behavioural segments through conditional DAX logic.

| Segment | Interpretation |
|---|---|
| **Champions** | Recent customers with high purchase frequency and spending scores. |
| **Loyal Customers** | Customers with strong purchase frequency and reasonably recent activity. |
| **Potential Loyalists** | Recent customers with moderate purchase frequency who may develop into more loyal customers. |
| **At Risk** | Customers who have not purchased recently but have relatively strong purchase-frequency scores. |
| **Hibernating** | Customers with low Recency and Frequency scores, indicating limited recent engagement. |
| **Developing Customers** | Customers whose RFM profiles do not fall into the other defined groups. |

Segment assignment follows an ordered set of DAX conditions. The first matching condition determines the customer's segment, while Developing Customers serves as the fallback category.

## 📊 Dashboard Components

The Power BI report includes:

- Customer segment distribution.
- RFM segment share.
- Average Recency, Frequency, and Monetary scores by segment.
- Campaign acceptance rates across customer groups.
- An RFM segment slicer for focused analysis.

Selecting a customer segment allows the other visuals to respond, supporting comparison of customer characteristics and campaign performance.

## 🛠️ Analysis Process

### 1. Data Preparation

- Reviewed the customer marketing dataset.
- Identified relevant customer, purchasing, and campaign fields.
- Prepared the data model for RFM calculations and dashboard reporting.

### 2. RFM Analysis — DAX

- Developed ranking logic for Recency, Frequency, and Monetary values.
- Created quantile-based scoring columns for the three RFM dimensions.
- Generated RFM codes and combined RFM total scores.
- Used conditional DAX logic to assign customers to six behavioural segments.

### 3. Dashboard Development — Power BI

- Created measures and calculated columns using DAX.
- Built visuals to compare customer distribution, RFM characteristics, and campaign acceptance.
- Added interactive filtering and cross-filtering for segment-level exploration.

## 💡 Business Applications

The segmentation framework can support targeted customer engagement strategies:

- **Champions:** Focus on retention, loyalty benefits, and customer advocacy.
- **Loyal Customers:** Strengthen relationships through relevant offers and engagement.
- **Potential Loyalists:** Encourage repeat purchases through targeted promotions.
- **At Risk:** Use personalized re-engagement campaigns to encourage customers to return.
- **Hibernating:** Test carefully targeted win-back campaigns and monitor customer responses.
- **Developing Customers:** Improve engagement and encourage repeat purchasing.

Campaign decisions should be guided by observed response patterns, customer context, and campaign costs rather than segment labels alone.

## 📁 Project Files

| File | Description |
|---|---|
| [Customer Segmentation Analysis.pbix](<Customer Segmentation Analysis.pbix>) | Interactive Power BI report |
| [Customer Segmentation Dashboard..jpg](<Customer Segmentation Dashboard..jpg>) | Dashboard preview |

## ⚠️ Limitations

- RFM scores reflect the customer data available in this dataset and do not guarantee future purchasing behaviour.
- Quantile scores are relative to the dataset; segment boundaries may change when the customer population changes.
- Tied values can result in uneven group sizes when customers are ranked.
- The six customer segments are defined by the DAX conditions used in this project; different business objectives may require different segment definitions.
- Campaign acceptance patterns show associations in the available data and do not, by themselves, establish that a segment caused a campaign outcome.

---

**Project focus:** Applying customer behaviour analysis and quantile-based RFM segmentation to support more informed customer engagement and marketing decisions.
