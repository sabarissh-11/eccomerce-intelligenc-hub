# 🛒 E-Commerce Intelligence Hub

An end-to-end AI-powered data analytics platform built with **Streamlit**, **Plotly**, and **Claude (Anthropic)**. Upload any e-commerce dataset and instantly get a Power BI-style dashboard, full EDA, advanced analytics, and an AI analyst you can chat with.

---

## 🚀 Features

### 📊 Power BI-Style Dashboard
- **8 KPI Cards** — Revenue, Profit, Orders, AOV, Customers, Rating, Return Rate, Margin
- **Revenue Trend** — Monthly area chart with YoY comparison
- **Category & Region Performance** — Bar charts, donut charts
- **Channel Mix** — Sales channel breakdown
- **Customer Segments** — New / Returning / VIP / At-Risk
- **Payment Method Funnel**
- **Weekly Revenue Heatmap** — Day × Week grid
- **Top Products Table** — With progress bars for ratings

### 🔬 Full EDA (Exploratory Data Analysis)
- Dataset overview (shape, missing values, duplicates)
- Descriptive statistics table
- Data types & null analysis
- **Univariate**: Histograms with box plots, violin plots
- **Bivariate**: Scatter plots with OLS trendlines, box plots
- **Correlation Heatmap** — Feature correlation matrix
- **Outlier Detection** — IQR method with visualization
- **Time Series** — Weekly trend with 4-week moving average

### 📈 Advanced Analytics
- **Category × Region Heatmap** — Revenue matrix
- **RFM Customer Segmentation** — At Risk / Regular / Champions
- **Quarter-over-Quarter Growth** — Bar + line combo chart
- **Discount Impact Analysis** — Revenue & return rate vs discount %
- **Category Profitability Bubble Chart** — Revenue vs Profit vs Orders vs Margin

### 🤖 AI Analyst (Claude)
- Full conversation history
- Context-aware: Claude knows your dataset statistics
- Quick question buttons for instant insights
- Export chat to text file
- Powered by `claude-sonnet-4-20250514`

---

## 📁 Project Structure

```
ecommerce-intelligence-hub/
├── app.py                  # Main Streamlit application
├── generate_dataset.py     # Synthetic dataset generator
├── ecommerce_data.csv      # Pre-generated sample dataset (5,000 rows)
├── requirements.txt        # Python dependencies
├── .env                    # API keys (do not commit)
└── README.md
```

---

## ⚙️ Setup & Run

### 1. Clone & Install
```bash
git clone <your-repo-url>
cd ecommerce-intelligence-hub
pip install -r requirements.txt
```

### 2. Set API Key
Create a `.env` file:
```env
ANTHROPIC_API_KEY=sk-ant-your-key-here
```
Or enter it in the sidebar when the app launches.

### 3. Generate Dataset (optional)
```bash
python generate_dataset.py
```

### 4. Run the App
```bash
streamlit run app.py
```

---

## 📊 Dataset Schema

| Column | Type | Description |
|--------|------|-------------|
| order_id | str | Unique order identifier |
| order_date | datetime | Order placement date |
| customer_id | str | Customer identifier |
| customer_segment | str | New / Returning / VIP / At-Risk |
| category | str | Product category |
| product_name | str | Product name |
| region | str | Sales region |
| channel | str | Sales channel |
| payment_method | str | Payment type |
| unit_price | float | Price per unit (₹) |
| quantity | int | Units ordered |
| discount_pct | float | Discount percentage |
| revenue | float | Net revenue (₹) |
| profit | float | Estimated profit (₹) |
| shipping_status | str | Order status |
| rating | float | Customer rating (1–5) |
| return_flag | int | 1 = returned, 0 = not |
| month / quarter / year | int | Date parts |

---

## 🌐 Deployment

### Streamlit Community Cloud (Recommended)
1. Push to GitHub
2. Go to [share.streamlit.io](https://share.streamlit.io)
3. Connect repo → set `ANTHROPIC_API_KEY` as secret
4. Deploy!

### Local Docker
```bash
docker build -t ecom-hub .
docker run -p 8501:8501 -e ANTHROPIC_API_KEY=sk-ant-... ecom-hub
```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Streamlit | Web UI framework |
| Plotly | Interactive charts |
| Pandas | Data processing |
| NumPy | Numerical operations |
| Anthropic Claude | AI analyst (claude-sonnet-4) |
| DotEnv | Environment variable management |
