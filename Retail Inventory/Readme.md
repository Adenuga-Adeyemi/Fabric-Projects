# Retail Sales Analytics with Microsoft Fabric

An end-to-end retail analytics solution built in **Microsoft Fabric** using the **Medallion Architecture** (Bronze → Silver → Gold).

Processes order data to derive insights on sales trends, product performance, order value, customer behavior, and time-based analysis (year-month aggregation).

<img width="2109" height="1202" alt="image" src="https://github.com/user-attachments/assets/fca44e41-5873-4524-8af8-fef91d924e88" />
 

##  Business Goal

Enable a retail business to:
- Reduce inventory costs through better demand understanding
- Identify top-performing products and seasonal trends
- Build interactive Power BI dashboards for sales monitoring

##  Architecture – Medallion Pattern in Fabric

1. **Bronze Layer** (Raw Ingestion)  
   Raw `.parquet` files (`orders`, `products`, `users`) uploaded to Lakehouse file system.

   ![Bronze files in Lakehouse](docs/images/bronze-files-upload.png)

2. **Silver Layer** (Transformation & Cleansing)  
   **Dataflow Gen2** reads raw data, applies:
   - Data type corrections (`created_at` → Date)
   - Calculated columns:
     - `order_value = quantity * unit_price`
     - `yyyy-mm = YEAR(created_at) + "-" + MONTH(created_at) (padded)`

   Publishes cleaned/enriched data to **Warehouse** table `fact_orders`.

   ![Adding order_value column](docs/images/dataflow-custom-column-order-value.png)  
   ![Creating yyyy-mm column](docs/images/dataflow-yyyy-mm-column.png)  
   ![Final applied steps](docs/images/dataflow-applied-steps.png)

3. **Gold Layer** (Curated & Query-Ready)  
   Structured table in **RetailWarehouse** with business-ready schema.

   ![Gold table preview – fact_orders](docs/images/warehouse-fact_orders-preview.png)  
   ![Warehouse explorer view](docs/images/warehouse-explorer-schema.png)

4. **Consumption Layer**  
   - Semantic model built on Warehouse table(s)  
   - Power BI reports & dashboards connected live to the semantic model

   ![Creating semantic model](docs/images/semantic-model-creation.png)

## Orchestration

**Pipeline** (Data Factory style) used to copy/ingest and trigger transformations.

![Pipeline copy activity](docs/images/pipeline-copy-activity.png)  
![Successful pipeline run](docs/images/pipeline-run-success.png)

##  Getting Started

1. **Prerequisites**
   - Microsoft Fabric capacity (trial works)
   - Workspace with Lakehouse + Warehouse enabled

2. **Replicate the project**
   - Upload sample `.parquet` files to a Lakehouse Files folder
   - Create Dataflow Gen2 with the transformations shown
   - Set destination to Warehouse → table `fact_orders`
   - Create semantic model → connect Power BI

3. **Sample Data**
   - orders.parquet
   - products.parquet
   - users.parquet  
   (You can generate similar dummy data or use public retail datasets)

##  Key Visuals & Outputs

- Monthly sales trends (using `yyyy-mm`)
- Top products by `order_value`
- Customer order patterns

Connect Power BI live to the semantic model for interactive slicing & AI visuals.

## License

MIT License – feel free to fork, adapt, and use for learning or commercial projects.

## 👩‍💻 Author

**Adeyemi Esther**  
Lagos, Nigeria  
Fabric enthusiast | Data Analytics | Retail Insights

Built February 2026
