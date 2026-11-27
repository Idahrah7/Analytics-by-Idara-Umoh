# Customer Segmentation & Marketing Performance Analysis | Power BI

An interactive Power BI project analyzing **2,213 customer records** to understand customer behaviour, build RFM-based segments, and explore marketing campaign performance across customer groups.

**Tools:** Power BI • DAX • RFM Analysis • Data Modelling • Data Visualization

---

## 📊 Dashboard Preview

![Customer Segmentation and Marketing Performance Dashboard](<Customer Segmentation Dashboard..jpg>)

The dashboard supports interactive exploration through customer-segment filtering and cross-filtering between visuals.

---

## 📌 Project Overview

Understanding customer value and behaviour helps businesses make more informed decisions about customer engagement, retention, and marketing campaigns.

This project uses **Recency, Frequency, and Monetary (RFM) analysis** to group customers according to their purchasing behaviour. It also explores how campaign acceptance varies across the resulting customer segments.

The analysis addresses questions such as:

- How are customers distributed across behavioural segments?
- Which segments show stronger or weaker RFM characteristics?
- How does campaign acceptance vary across customer segments?
- Which customer groups may require retention or engagement strategies?
- How can customer segmentation support more targeted marketing decisions?

## 📈 Analysis Scope

| Area | Description |
|---|---|
| Customer records | 2,213 |
| Dataset fields | 47 columns |
| Segmentation method | Recency, Frequency and Monetary (RFM) analysis |
| Scoring approach | Fixed-threshold and quantile-based scoring |
| Customer groups | Six behavioural segments |
| Visualization | Interactive Power BI dashboard |

## 🔍 RFM Methodology

RFM analysis evaluates customers using three dimensions:

- **Recency:** How recently a customer made a purchase. More recent activity receives a higher score.
- **Frequency:** How often a customer purchases. More frequent purchasing receives a higher score.
- **Monetary:** How much a customer spends. Higher spending receives a higher score.

Each dimension is scored on a scale from **1 to 5**. The three scores are combined to create an RFM profile for each customer.

### Two Scoring Approaches

This project explores and compares two RFM scoring approaches:

**1. Fixed-Threshold Scoring**

Customers are scored using defined value thresholds. This provides a direct way to classify customer behaviour against selected business rules.

**2. Quantile-Based Scoring**

Customers are ranked and divided into five relative groups for each RFM dimension. Scores range from 1 to 5, allowing customer performance to be evaluated relative to the distribution in the dataset. Tied values can result in groups that are not exactly equal in size.

The quantile-based approach is used for the six-segment dashboard analysis.

## 👥 Customer Segments

The quantile-based RFM scores are used to classify customers into six groups:

| Segment | Interpretation |
|---|---|
| **Champions** | Recent customers with high purchase frequency and spending scores. |
| **Loyal Customers** | Customers with strong purchase frequency and reasonably recent activity. |
| **Potential Loyalists** | Recent customers with moderate purchase frequency who may develop into more loyal customers. |
| **At Risk** | Customers who have not purchased recently but have relatively strong purchase-frequency scores. |
| **Hibernating** | Customers with low recency and frequency scores, indicating limited recent engagement. |
| **Developing Customers** | Customers whose RFM profiles do not fall into the other defined groups. |

*Segment assignment follows an ordered set of DAX conditions. The first matching condition determines the customer's segment.*

## 📊 Dashboard Components

The Power BI report includes:

- Customer segment distribution
- RFM segment share
- Average Recency, Frequency, and Monetary scores by segment
- Campaign acceptance rates across customer groups
- An RFM segment slicer for focused analysis

Selecting a segment allows the other visuals to respond, supporting comparison of customer behaviour and campaign performance.

## 🛠️ Analysis Process

### 1. Data Preparation

- Reviewed the customer marketing dataset.
- Used the customer records and relevant purchasing and campaign fields for analysis.
- Prepared the data model for RFM calculations and dashboard reporting.

### 2. RFM Analysis — DAX

- Created Recency, Frequency, and Monetary scoring logic.
- Developed fixed-threshold and quantile-based scoring.
- Generated RFM codes and combined RFM scores.
- Used conditional DAX logic to assign customers to six behavioural segments.

### 3. Dashboard Development — Power BI

- Created measures and calculated columns using DAX.
- Built visuals to compare customer distribution, RFM characteristics, and campaign acceptance.
- Added interactive filtering and cross-filtering for segment-level exploration.

## 💡 Business Applications

The segmentation framework can support targeted customer strategies:

- **Champions:** Focus on retention, loyalty benefits, and advocacy.
- **Loyal Customers:** Strengthen relationships through relevant offers and engagement.
- **Potential Loyalists:** Encourage repeat purchases through targeted promotions.
- **At Risk:** Use personalized re-engagement campaigns to encourage customers to return.
- **Hibernating:** Test carefully targeted win-back campaigns and monitor response.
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
- Tied values can create uneven group sizes when customers are ranked.
- Segment definitions are based on the DAX rules implemented in this project and should be reviewed against business objectives before operational use.
- Campaign acceptance patterns show associations in the available data and do not, by themselves, establish that a segment caused a campaign outcome.

---

**Project focus:** Using customer behaviour and marketing data to develop actionable customer segments and support more informed marketing decisions.
