
# Commerce Pulse – AI-Powered E-Commerce Analytics

An interactive business intelligence and data analytics
solution developed using Microsoft Excel, VBA, Pivot
Tables and Google Gemini API.

Commerce Pulse integrates traditional e-commerce
analytics with Generative AI, enabling users to explore
business performance through natural language questions
and AI-generated insights.

## Project Overview

E-commerce businesses generate large volumes of
transactional and customer data. Analysing this data
manually can be time-consuming.

This project combines an interactive Excel dashboard
with an AI-powered chatbot to simplify business analysis,
automate KPI calculations and support data-driven
decision-making.

## Project Objectives

- Analyse e-commerce sales and profitability.
- Explore customer and order performance.
- Develop an interactive Excel dashboard.
- Automate analytical calculations using VBA.
- Integrate Google Gemini API with Microsoft Excel.
- Enable natural language business queries.
- Generate AI-powered business insights.
- Maintain automated chat history.
- Optimise API requests through local data aggregation.

## Dataset Overview

| Attribute | Details |
|---|---|
| Order Records | 650 |
| Dataset Columns | 27 |
| Domain | E-Commerce |
| File Format | XLSM |
| Analysis Tool | Microsoft Excel |
| AI Model | Gemini 3.5 Flash |

The dataset includes:

- Order ID and Order Date
- Year, Month and Quarter
- Customer ID and Customer Name
- Customer Segment
- City and Region
- Product Category and Product
- Quantity and Unit Price
- Discount Percentage
- Gross Sales and Net Sales
- Cost and Profit
- Profit Margin
- Payment Method and Order Status
- Delivery Days and Delivery SLA
- Repeat Customer
- Customer Rating
- Sales Channel

## Tools and Technologies

| Technology | Purpose |
|---|---|
| Microsoft Excel | Data analysis and visualisation |
| Pivot Tables | Data aggregation and reporting |
| VBA | Automation and analytical calculations |
| Google Gemini API | Generative AI integration |
| REST API | Communication with the AI model |
| JSON | API request and response processing |
| VBA-JSON | JSON response parsing |
| Prompt Engineering | Context-aware analytical responses |
| GitHub | Project documentation and version control |

## Key Features

### Interactive Analytics Dashboard

- E-commerce KPI visualisation
- Sales and profitability analysis
- Interactive business reporting
- Pivot table-based analytical summaries

### AI-Powered Chatbot

- Natural language question input
- Suggested business questions
- Google Gemini API integration
- Automated analytical responses
- AI-generated business recommendations
- Interactive Ask Gemini and Clear buttons

### Hybrid Analytical Architecture

Instead of sending the entire dataset to the AI model,
the system calculates relevant business metrics locally
using VBA and sends compact analytical summaries to
Gemini.

This approach reduces unnecessary data transmission
and improves response efficiency.

### Product and Category Analysis

- Category-wise net sales
- Category-wise profitability
- Product performance comparison
- Quantity-based analysis
- Profit margin analysis
- Product ranking and business recommendations

### Automated Chat History

The chatbot records successful interactions in a
dedicated worksheet, including:

- Chat ID
- Date and time
- User question
- Gemini-generated answer
- AI model used

## System Architecture

```mermaid
flowchart TD
    A[Excel Order Dataset] --> B[VBA Analytical Engine]
    B --> C[Overall Business KPIs]
    B --> D[Category Analysis]
    B --> E[Product Analysis]
    F[User Question] --> G[Keyword-Based Data Selection]
    C --> G
    D --> G
    E --> G
    G --> H[Prompt Construction]
    H --> I[Google Gemini API]
    I --> J[JSON Response Parsing]
    J --> K[AI-Generated Business Insights]
    K --> L[Excel Chatbot Interface]
    K --> M[Automatic Chat History]
```

## Project Screenshots

### E-Commerce Analytics Dashboard

<img width="1366" height="768" alt="Dashboard" src="https://github.com/user-attachments/assets/f3b414e6-c5ac-413e-9414-6a1bb26a3c23" />


### Pivot Table Analysis

<img width="1366" height="768" alt="Pivot_Analysis" src="https://github.com/user-attachments/assets/9e63e5a7-bcfe-4d83-8119-13a61edc1951" />


### AI-Powered Chatbot

<img width="1366" height="768" alt="AI_Chatbot" src="https://github.com/user-attachments/assets/02ea23c4-e02b-4dec-a3c3-637336903840" />


### Automated Chat History

<img width="1366" height="768" alt="Chat_History" src="https://github.com/user-attachments/assets/c1017dc4-31f7-4448-8f62-501851e13b2e" />

## Sample Business Questions

- What is the total net sales revenue?
- What is the total profit?
- What is the overall profit margin?
- Which product category generates the highest profit?
- Which product category has the highest net sales?
- What are the top 5 products by net sales?
- Which product has the highest quantity sold?
- Which category has the highest profit margin?
- Summarise the overall business performance.

## Sample Analytical Results

During chatbot testing, the system reported:

| Business Metric | Reported Value |
|---|---:|
| Total Order Records | 650 |
| Total Gross Sales | 10,140,394.00 |
| Total Net Sales | 9,071,759.40 |
| Most Profitable Category | Fashion |
| Fashion Category Profit | 721,278.01 |
| Fashion Category Profit Margin | 43.47% |

These results represent all order records without
order-status filtering. AI-generated results should be
validated against Excel calculations and pivot tables.

## Performance Optimisation

The initial chatbot implementation transmitted the
complete extracted dataset to Gemini for each query.

This resulted in API timeout issues during testing.

To address this limitation, a hybrid architecture was
implemented:

1. Extract relevant business information using VBA.
2. Calculate numerical metrics locally in Excel.
3. Identify the analytical context of the user question.
4. Generate a compact business summary.
5. Send the summary to Gemini.
6. Parse the response and display business insights.

The initial extracted dataset contained 103,217
characters. Overall KPI queries were optimised to use
a compact summary instead of the complete dataset.

This approach resolved the timeout during subsequent
successful chatbot testing.

## Workbook Structure

| Worksheet | Purpose |
|---|---|
| Dashboard | Interactive business visualisation |
| Pivot Analysis | Analytical summaries and reports |
| Order Data | E-commerce dataset |
| AI_Chatbot | AI-powered analytical interface |
| Chat_Log | Automated conversation history |
| Suggested_Questions | Predefined analytical questions |

## Installation and Setup

### Prerequisites

- Microsoft Excel desktop application for Windows
- VBA macro support
- Internet connection
- Google Gemini API key

### Steps

1. Download the Commerce_Pulse_Analytics.xlsm file.
2. Open the workbook in Microsoft Excel.
3. Enable editing if prompted.
4. Review the VBA code and enable macros only if trusted.
5. Generate a Gemini API key from Google AI Studio:
   https://aistudio.google.com/apikey
6. Open the AI_Chatbot worksheet.
7. Enter your own API key in cell B4.
8. Enter a supported Gemini model identifier in B5.
9. Select or type a supported business question.
10. Click Ask Gemini.
11. View the generated response.
12. Open Chat_Log to review previous interactions.

## API Key Security

A personal API key is not required to view the dashboard.

To use the AI chatbot, users must configure their own
Gemini API key.

Never publish personal API keys in Excel workbooks,
VBA source code, screenshots or public repositories.

API usage may be subject to Google's quota and pricing.

## Current Limitations

- The chatbot currently supports overall business KPIs,
  product analysis and category analysis.
- Advanced monthly, regional, customer behaviour and
  delivery-specific queries require additional summaries.
- Current calculations include all order records without
  filtering cancelled or returned orders.
- Gemini-generated interpretations and rankings should
  be validated against local Excel calculations.
- The AI chatbot requires an active internet connection.
- VBA macros cannot be executed directly on GitHub.

## Future Enhancements

- Monthly and yearly sales trend analysis
- Regional performance analysis
- Customer segmentation
- Customer retention and repeat purchase analysis
- Delivery and payment method analysis
- Dynamic order-status filtering
- AI-generated forecasting
- Advanced natural language query routing
- Environment variable-based API key configuration

## Learning Outcomes

Through this project, I gained practical experience in:

- Exploratory Data Analysis
- Business Intelligence
- Excel Dashboard Development
- KPI Design and Analysis
- VBA Programming and Automation
- REST API Integration
- JSON Data Processing
- Generative AI Integration
- Prompt Engineering
- Performance Optimisation
- AI-Assisted Business Decision-Making

## Acknowledgements

- Google Gemini API
- Microsoft Excel
- VBA-JSON:
  https://github.com/VBA-tools/VBA-JSON

## Author

**Anuskha Maity**

M.Tech in Artificial Intelligence

Interested in Data Analytics, Data Science,
Business Intelligence and Artificial Intelligence.

GitHub: https://github.com/Anuskha-Maity

---

If you find this project useful, consider giving
the repository a star.
