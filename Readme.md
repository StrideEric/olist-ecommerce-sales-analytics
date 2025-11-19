# 📦 Olist E-Commerce Analytics (Brazil 2016–2018)

Análisis profesional del dataset público *Brazilian E-Commerce Public Dataset by Olist*, enfocado en la exploración, modelado y visualización de datos utilizando **Power BI Desktop**.  
Este proyecto forma parte de un laboratorio académico que requiere aplicar ETL, construir un modelo relacional (esquema estrella) y desarrollar un dashboard interactivo para la toma de decisiones.

---

## 🎯 Objetivo del Proyecto
El objetivo principal es analizar el comportamiento de ventas en el e-commerce brasileño entre 2016 y 2018, identificando patrones en órdenes, clientes, ubicación geográfica, categorías de productos y desempeño comercial.

El proyecto incluye:
- Limpieza y transformación de datos (ETL)
- Modelado relacional (Estrella)
- Medidas DAX
- Creación de un dashboard profesional en Power BI
- Publicación del repositorio con control de versiones en GitHub

---

## 🧩 Dataset Utilizado
Se utiliza el *Brazilian E-Commerce Public Dataset by Olist*, disponible en Kaggle.

Tablas principales utilizadas:

- **olist_orders_dataset**
- **olist_order_items_dataset**
- **olist_products_dataset**
- **olist_customers_dataset**
- **olist_geolocation_dataset**

Estas tablas permiten analizar ventas, clientes, productos, logística y distribución geográfica.

---

## 🔧 Herramientas Utilizadas
- **Power BI Desktop**
- **Power Query**
- **DAX**
- **Git / GitHub**
- **Excel / CSV**
- (Opcional) Python para análisis adicional

---

## 🏗️ Proceso ETL (Extract, Transform & Load)
El proceso ETL se realizó completamente en **Power Query**, incluyendo:

### ✔ Transformaciones aplicadas
- Renombrar columnas para mejorar la legibilidad  
- Cambiar tipos de datos (fechas, enteros, decimales)
- Eliminar filas con valores nulos en claves primarias
- Corrección de errores de tipo
- Merge entre:
  - Órdenes ↔ Items  
  - Items ↔ Productos  
  - Órdenes ↔ Clientes
  - Clientes ↔ Geolocalización
- Creación de columna de segmento de precio (Bajo / Medio / Alto)
- Filtrado de fechas fuera de rango

Estas transformaciones dejaron los datos listos para la etapa de modelado.

---

## 🧱 Modelo de Datos (Esquema Estrella)
El modelo final incluye:

### 🟦 **Tabla de Hechos**
`FactSales`  
Contiene información consolidada de:
- Order ID  
- Product ID  
- Seller ID  
- Customer ID  
- Price  
- Freight Value  
- Order Date  
- Geolocalización  
- Categoria del producto  

### 🟩 **Dimensiones**
- `DimProduct`  
- `DimCustomer`  
- `DimGeography`  
- `DimSeller` (opcional)  
- `DimDate` (Tabla calendario creada en DAX y marcada como Date Table)

### 🔗 Relaciones
- 1 → * desde cada dimensión hacia `FactSales`
- Dirección de filtro: *single*
- Integridad asegurada eliminando valores nulos en claves

---

## 📐 Medidas DAX
Medidas principales utilizadas en el análisis:

```DAX
Total Sales = SUM(FactSales[price])

Average Order Value = AVERAGE(FactSales[price])

Total Orders = DISTINCTCOUNT(FactSales[order_id])

Average Freight = AVERAGE(FactSales[freight_value])
