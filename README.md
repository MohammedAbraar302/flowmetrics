# FlowMetrics
### Business Intelligence & Customer Analytics Platform

<p align="center">
  <strong>Turn business data into meaningful decisions.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-FastAPI-009688?logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite&logoColor=white" />
  <img src="https://img.shields.io/badge/Status-Functional%20Prototype-success" />
</p>

<p align="center">
  <a href="https://flowmetrics-phi-nine.vercel.app">Live Dashboard</a> •
  <a href="https://flowmetrics-api-18e5.onrender.com/docs">API Documentation</a>
</p>

---

## 01. Overview

**FlowMetrics** is a full-stack business intelligence and customer analytics platform designed to help businesses understand sales performance, evaluate product profitability, monitor key performance indicators (KPIs), and analyse customer purchasing behaviour.

It transforms structured transactional data into actionable analytical insights through an interactive dashboard.

The platform combines a React and TypeScript frontend with a Python FastAPI backend and SQLite database, providing a modular architecture for data storage, processing, API communication, and visualisation.

## 02. The Problem & Our Approach

Traditional business reporting often involves fragmented spreadsheets, repetitive calculations, and limited visibility into customer behaviour.

FlowMetrics addresses these challenges through a centralised analytics platform.

| Traditional approach | FlowMetrics |
|---|---|
| Manual KPI calculations | Automated KPI computation |
| Fragmented business records | Centralised relational database |
| Static reports | Interactive visualisations |
| Limited customer insights | RFM-based segmentation |
| Repetitive reporting | Reusable REST API endpoints |

## 03. Key Features

- **Business Overview:** Revenue, orders, customers, gross profit, profit margin, and average order value.
- **Sales Analytics:** Monthly revenue and sales performance.
- **Product Analytics:** Top-performing products based on revenue, profit, and units sold.
- **Category Analytics:** Product category performance.
- **RFM Segmentation:** Customer classification using Recency, Frequency, and Monetary values.
- **Retention Analytics:** Backend support for cohort and customer retention analysis.
- **REST API:** Modular analytical endpoints powered by FastAPI.

## 04. System Architecture

FlowMetrics follows a three-tier architecture, separating the presentation layer, application logic, and data storage.

```mermaid
flowchart TB
    U([User])
    subgraph Frontend["Presentation Layer"]
        A["React + TypeScript"]
        B["Interactive Dashboard"]
        C["Recharts Visualisations"]
    end

    subgraph Backend["Application Layer"]
        D["FastAPI REST API"]
        E["Analytics Processing"]
        F["SQLAlchemy ORM"]
    end

    subgraph Database["Data Layer"]
        G[("SQLite Database")]
        H["Customers"]
        I["Products"]
        J["Orders"]
        K["Order Items"]
    end

    U --> A
    A --> B
    B --> C
    A <-->|"HTTP / JSON"| D
    D --> E
    E --> F
    F <--> G
    G --- H
    G --- I
    G --- J
    G --- K
```

### End-to-End Data Pipeline

```mermaid
flowchart LR
    A["Synthetic Data<br/>Generation"] --> B["SQLite<br/>Storage"]
    B --> C["Data Retrieval"]
    C --> D["Analytics<br/>Processing"]
    D --> E["FastAPI<br/>JSON Response"]
    E --> F["React<br/>Frontend"]
    F --> G["Dashboard<br/>Visualisation"]
```

## 05. Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite |
| Visualisation | Recharts |
| UI Icons | Lucide React |
| Backend | Python, FastAPI |
| Data Processing | Pandas |
| ORM | SQLAlchemy |
| Database | SQLite |
| Data Generation | Faker |
| Code Quality | ESLint |
| Deployment | Vercel, Render |

## 06. Database Design

The database consists of four primary entities representing customers, products, orders, and individual order items.

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : places
    ORDERS ||--|{ ORDER_ITEMS : contains
    PRODUCTS ||--o{ ORDER_ITEMS : includes

    CUSTOMERS {
        int id PK
        string name
        string email
    }

    ORDERS {
        int id PK
        int customer_id FK
        date order_date
    }

    ORDER_ITEMS {
        int id PK
        int order_id FK
        int product_id FK
        int quantity
    }

    PRODUCTS {
        int id PK
        string name
        float selling_price
        float unit_cost
    }
```

This relational structure supports transactional queries and aggregation across customers, products, and orders.

## 07. Analytics Engine

FlowMetrics calculates essential business KPIs from the stored transactional records.

| Metric | Formula |
|---|---|
| Total Revenue | Σ (Quantity × Selling Price) |
| Total Cost | Σ (Quantity × Unit Cost) |
| Gross Profit | Revenue − Total Cost |
| Profit Margin | (Gross Profit / Revenue) × 100 |
| Average Order Value | Revenue / Total Orders |

### Customer Intelligence: RFM Analysis

The platform uses RFM analysis to understand customer purchasing behaviour.

```mermaid
flowchart TD
    A["Customer Transaction History"] --> B["Recency"]
    A --> C["Frequency"]
    A --> D["Monetary"]
    B --> E["RFM Evaluation"]
    C --> E
    D --> E
    E --> F["Rule-Based Segmentation"]
    F --> G["Customer Segments"]
```

- **Recency:** How recently a customer purchased.
- **Frequency:** How often a customer purchases.
- **Monetary:** How much a customer spends.

The current implementation uses rule-based segmentation, not a trained machine-learning model.

## 08. Dataset & Project Results

The current version uses a synthetic dataset generated with Faker.

| Dataset Entity | Current Records |
|---|---:|
| Customers | 50 |
| Orders | 300 |
| Products | Multiple |
| Order Items | Transaction-level records |

### Demonstration Results

<details>
<summary><strong>View current analytical results</strong></summary>

| KPI | Result |
|---|---:|
| Total Revenue | 15,436,600 |
| Total Orders | 300 |
| Total Customers | 50 |
| Gross Profit | 4,484,450 |
| Profit Margin | 29.05% |
| Average Order Value | 51,455.33 |

</details>

These values are generated from the demonstration dataset and do not represent actual business performance.

## 09. API Reference

| HTTP Method | Endpoint | Function |
|---|---|---|
| GET | `/health` | Backend health check |
| GET | `/database-status` | Database connectivity |
| GET | `/analytics/overview` | Business KPI overview |
| GET | `/analytics/monthly-sales` | Monthly sales |
| GET | `/analytics/top-products` | Product performance |
| GET | `/analytics/categories` | Category analytics |
| GET | `/analytics/rfm` | RFM analysis |
| GET | `/analytics/segments` | Customer segments |
| GET | `/analytics/retention/overview` | Retention metrics |
| GET | `/analytics/retention/cohorts` | Cohort analysis |
| GET | `/analytics/recommendations` | Analytical recommendations |

Explore the interactive API documentation at:

**https://flowmetrics-api-18e5.onrender.com/docs**

## 10. Getting Started

### Prerequisites

- Python 3.10+
- Node.js and npm
- Git

### Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd flowmetrics
```

### Backend Setup

```bash
cd backend

python -m venv venv
```

Activate the environment on Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install fastapi uvicorn sqlalchemy pandas faker
```

Start the backend:

```bash
uvicorn app.main:app --reload
```

Backend URL: `http://127.0.0.1:8000`

### Frontend Setup

Open a separate terminal:

```bash
cd frontend

npm install
npm run dev
```

Frontend URL: `http://localhost:5173`

**Note:** Run the database seed script if the database has not yet been populated. The frontend also requires the configured Vite API proxy to communicate with the local backend.

## 11. Deployment

| Component | Platform | URL |
|---|---|---|
| Frontend | Vercel | [FlowMetrics Dashboard](https://flowmetrics-phi-nine.vercel.app) |
| Backend | Render | [FlowMetrics API](https://flowmetrics-api-18e5.onrender.com) |

The frontend and backend are deployed independently and communicate through REST API requests.

*The backend may experience a cold start after inactivity, depending on the hosting plan.*

## 12. Current Limitations & Future Scope

**Current limitations**
- Uses synthetic rather than live business data.
- SQLite is intended for a lightweight demonstration environment.
- RFM segmentation uses predefined rules.
- Cohort analysis is implemented in the backend but not yet integrated into the frontend dashboard.
- No direct CSV ingestion or external business-system integration.

**Future enhancements**
- CSV and external dataset ingestion.
- Interactive cohort-retention heatmaps.
- PostgreSQL integration.
- Advanced customer segmentation.
- Sales forecasting and predictive analytics.
- Authentication and role-based access.
- Data validation, logging, and monitoring.

## 13. Project Status

<kbd>Functional Full-Stack Prototype</kbd>

FlowMetrics currently demonstrates a working full-stack analytics pipeline, including database-backed data retrieval, KPI calculations, customer segmentation, REST API development, and interactive dashboard visualisation.

It brings together practical concepts from software engineering, database management, data processing, and business intelligence in one integrated application.

---

<p align="center">
  <strong>FlowMetrics</strong><br/>
  From transactional data to business intelligence.
</p>
