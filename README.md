readme_content = """
# 🍕 Pizza Sales Dashboard  

## 📌 Project Overview  
This project analyzes **pizza sales data** and presents insights through an interactive Excel dashboard.  
The goal is to identify sales trends, customer preferences, and revenue drivers to support data-driven decision-making.  

---

## 📑 Dataset  

The dataset used is **`Pizza Sales.xlsx`** with the following key sheet:  

### `pizza_sales`  
| Column | Description |
|--------|-------------|
| `pizza_id` | Unique identifier for each pizza sold |
| `order_id` | Unique identifier for each order |
| `total_orders` | Fraction of the order attributed to this pizza (useful for multi-pizza orders) |
| `pizza_name_id` | Pizza code (short form, e.g., `hawaiian_m`) |
| `quantity` | Number of pizzas ordered |
| `order_date` | Date of the order |
| `order_day` | Day of the week (e.g., Thursday) |
| `order_time` | Time of the order |
| `unit_price` | Price of one pizza (USD) |
| `total_price` | Total sales value for this line item |
| `pizza_Regularize` | Size of the pizza (Small, Medium, Large, etc.) |
| `pizza_category` | Pizza category (Classic, Supreme, Veggie, Chicken) |
| `pizza_ingredients` | List of ingredients used |
| `pizza_name` | Full descriptive pizza name |

---

## ⚙️ Tools Used  
- **Excel** → Data cleaning, pivot tables, charts, and dashboard design  
- **Slicers & Timelines** → For interactivity  
- *(Optional: Can be expanded with Power BI, SQL, or Python for automation)*  

---

## 📊 Dashboard Features  
✔️ Sales Trend Analysis (daily, monthly, yearly)  
✔️ Top 5 & Bottom 5 Best/Worst Selling Pizzas  
✔️ Category & Size Contribution to Revenue  
✔️ Peak Ordering Days & Hours  
✔️ Total KPIs (Revenue, Orders, Pizzas Sold)  

---

## 📈 Key Insights  

### 🔑 KPIs  
- **Total Revenue:** 💰 $817,860  
- **Total Orders:** 🧾 21,350  
- **Total Pizzas Sold:** 🍕 49,574  

### 🥇 Best-Selling Pizzas (by Revenue)  
1. The Thai Chicken Pizza — $43,434  
2. The Barbecue Chicken Pizza — $42,768  
3. The California Chicken Pizza — $41,409  
4. The Classic Deluxe Pizza — $38,181  
5. The Spicy Italian Pizza — $34,831  

### 🥀 Worst-Selling Pizzas (by Revenue)  
1. The Brie Carre Pizza — $11,588  
2. The Green Garden Pizza — $13,956  
3. The Spinach Supreme Pizza — $15,278  
4. The Mediterranean Pizza — $15,361  
5. The Spinach Pesto Pizza — $15,596  

### 🍕 Sales by Category  
- Classic: **$220,053**  
- Supreme: **$208,197**  
- Chicken: **$195,920**  
- Veggie: **$193,690**  

### 📏 Sales by Size  
- Large: **$375,319** (top size)  
- Medium: **$249,382**  
- Regular: **$178,076**  
- X-Large & XX-Large contribute very little  

### ⏰ Orders by Day  
- Highest: **Friday (3,538 orders)**  
- Lowest: **Sunday (2,624 orders)**  

### 📆 Monthly Trend (2015 - sample)  
- Peak: **May 2015 ($71,402)**  
- Lowest: **February 2015 ($65,160)**  

---

## 🖼️ Dashboard Preview  
*(Insert a screenshot here for GitHub viewers)*  
`![Dashboard Preview](images/dashboard.png)`  

---

## 🚀 How to Use  
1. Clone the repo:  
   ```bash
   git clone https://github.com/your-username/pizza-sales-dashboard.git
