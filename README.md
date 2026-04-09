# 📦 Inventory & Purchase Order Management System

![.NET](https://img.shields.io/badge/.NET-7.0-512BD4?style=flat&logo=dotnet)
![Angular](https://img.shields.io/badge/Angular-16-DD0031?style=flat&logo=angular)
![Cosmos DB](https://img.shields.io/badge/Azure-Cosmos_DB-0078D4?style=flat&logo=microsoftazure)
![Azure Functions](https://img.shields.io/badge/Azure-Functions-0078D4?style=flat&logo=microsoftazure)
![License](https://img.shields.io/badge/License-MIT-green)

> Cloud-native inventory & procurement platform — multi-warehouse, real-time, Azure Cosmos DB.  
> Built by **[VFL Technologies](https://www.upwork.com/agencies/1610599658065547264/)** | Indore, India

---

## 📌 Overview

A cloud-native inventory and procurement platform using Azure Cosmos DB for high-scale, multi-warehouse support. Features real-time stock tracking, automated reorder alerts, full PO approval workflows, a supplier portal, and REST API integration for ERP systems.

**Outcome delivered:**
- ✅ 45% reduction in stockout incidents
- ✅ 30% faster purchase order cycle
- ✅ 3 warehouses unified in one real-time view
- ✅ 100% digitised procurement audit trail

---

## ✨ Features

| Module | Description |
|--------|-------------|
| 🏭 Stock Tracking | Multi-warehouse real-time inventory levels |
| 🔔 Reorder Alerts | Azure Functions trigger auto-alerts on low stock |
| 📋 Purchase Orders | Draft → Approved → Sent to Supplier → GRN workflow |
| 🤝 Supplier Portal | Suppliers submit quotes and invoices via web portal |
| 📦 GRN Module | Goods Receipt Note on delivery confirmation |
| 📱 Barcode / QR | Scan-based stock movement at warehouse |
| ↩ Returns | Damaged goods and return-to-supplier management |
| 💹 Valuation | FIFO / LIFO inventory cost calculation |
| 📊 KPI Dashboard | Stock turnover, PO cycle time, supplier performance |
| 🔗 REST API | ERP / accounting software integration endpoint |

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | ASP.NET Core 7, C#, Web API, Entity Framework Core |
| **Database** | Azure Cosmos DB (primary), SQL Server (reporting) |
| **Cloud** | Azure App Service, Azure Functions (alerts), Azure DevOps |
| **Frontend** | Angular 16, TypeScript, Bootstrap 5, ngx-charts |
| **Auth** | JWT Bearer Token, Role-based (Admin / Manager / Supplier) |
| **CI/CD** | Azure DevOps pipeline — build → test → deploy |
| **Reports** | iTextSharp (PDF), EPPlus (Excel) |
| **Barcode** | ZXing.Net barcode / QR scanner integration |

---

## 🏗 Project Structure

```
inventory-po-system/
├── Inventory.API/                 # ASP.NET Core Web API
│   ├── Controllers/
│   │   ├── StockController.cs
│   │   ├── PurchaseOrderController.cs
│   │   ├── SupplierController.cs
│   │   ├── GRNController.cs
│   │   └── ReportsController.cs
│   ├── Models/
│   │   ├── StockItem.cs
│   │   ├── Warehouse.cs
│   │   ├── PurchaseOrder.cs
│   │   ├── Supplier.cs
│   │   └── GoodsReceipt.cs
│   ├── Functions/
│   │   └── LowStockAlertFunction.cs   # Azure Function trigger
│   └── Data/
│       └── InventoryDbContext.cs
├── Inventory.Angular/             # Angular 16 Frontend
│   └── src/app/
│       ├── stock-dashboard/
│       ├── purchase-orders/
│       ├── supplier-portal/
│       ├── grn-management/
│       └── kpi-reports/
├── azure-pipelines.yml            # Azure DevOps CI/CD
├── screenshots/
└── README.md
```

---

## 📸 Screenshots

| Stock Dashboard | Purchase Order Workflow |
|----------------|------------------------|
| ![Stock](screenshots/stock-dashboard.png) | ![PO](screenshots/purchase-order.png) |

| Supplier Portal | KPI Analytics |
|-----------------|---------------|
| ![Supplier](screenshots/supplier-portal.png) | ![KPI](screenshots/kpi-dashboard.png) |

---

## 🚀 Getting Started

```bash
git clone https://github.com/VFLTechnologies/inventory-po-system.git
cd Inventory.API
# Update appsettings.json with your Azure Cosmos DB connection
dotnet restore
dotnet run
```

```bash
cd Inventory.Angular
npm install
ng serve
```

---

## ☁️ Azure Deployment

```yaml
# azure-pipelines.yml included
# Deploys automatically to Azure App Service on push to main
trigger:
  - main
pool:
  vmImage: 'ubuntu-latest'
steps:
  - task: DotNetCoreCLI@2
  - task: AzureWebApp@1
```

---

## 📧 Contact

**VFL Technologies** — Full Stack .NET Core & Azure Agency  
📍 Indore, Madhya Pradesh, India  
🔗 [Upwork Profile](https://www.upwork.com/agencies/1610599658065547264/)
