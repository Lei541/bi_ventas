# 🖥️ TechCore – Dashboard Analítico en Power BI  
**Autora:** Leila Abduca – Data Scientist  

## 📌 Descripción  
Proyecto integrador orientado al análisis de desempeño comercial de **TechCore**, cadena minorista de tecnología en Colombia.  
El trabajo abarca el proceso completo de datos: **ETL, modelado relacional en Python y construcción de un dashboard interactivo en Power BI**, con foco en indicadores clave de negocio.
Es el tercer proyecto integrador del bootcamp intensivo en Data Science en *Henry*. 

---

## 🚀 Objetivos  
- Limpiar, estandarizar y transformar el dataset de facturación.  
- Construir un modelo relacional robusto (snowflake) utilizando Python.  
- Desarrollar un dashboard analítico en Power BI con KPIs estratégicos: ventas, participación, ticket promedio y evolución temporal.

---

## 🧩 Etapas del Proyecto

### **1️⃣ Limpieza y Transformación (Power Query)**  
Tareas principales:  
- Conversión de tipos y normalización de textos.  
- Corrección de marcas y estandarización de nombres.  
- Imputación de ciudad, método de pago y valores faltantes.  
- Eliminación de duplicados y validación de calidad.

**Resultado:** `ventas_Transformed.csv`

---

### **2️⃣ Modelado Relacional y EDA (Python)**  
Tecnologías utilizadas: `pandas`, `numpy`, `matplotlib`, `seaborn`  

Incluye:  
- Validaciones de consistencia (subtotales, totales, descuentos).  
- Derivación de columnas temporales (año, mes, día semana).  
- Análisis exploratorio de ventas por ciudad, marca, cliente y periodo.  
- Construcción del modelo relacional (tablas Fact + Dimensiones).

**Resultado:** `modeloVentas.xlsx` + DER del proyecto.

---

### **3️⃣ Dashboard Analítico (Power BI)**  
Componentes incluidos:  
- Importación del modelo relacional desde Excel.  
- Tabla calendario con jerarquías (Año → Mes → Día).  
- Medidas DAX para KPIs como Ventas Totales, Ticket Promedio, % de Participación y evolución mensual.  
- Segmentadores dinámicos (ciudad, fecha, edad, método de pago y marca).  
- Visualizaciones: mapas, barras, líneas, KPIs, tooltips y navegación.  
- Implementación de **Row-Level Security (RLS)** con roles dinámicos por ciudad y sucursal.

**Resultado:** `Avance_3_Dashboard_Interactivo.pbix`

---

## 📘 Archivos incluidos  
| Archivo | Descripción |
|--------|-------------|
| Avance_1_Limpieza_Transformacion.pbix | Proceso de limpieza en Power Query |
| ventas_Transformed.csv | Dataset transformado |
| Avance_2_Modelo_Relacional.ipynb | Modelado relacional + EDA en Python |
| modeloVentas.xlsx | Modelo relacional final |
| Avance_3_Dashboard_PowerBi.pbix | Dashboard interactivo en Power BI |
| UsuarioRoles.xlsx | Tabla de roles para RLS |
| Modelo DER Power BI.png | Diagrama relacional |

---

## 📎 Tecnologías utilizadas  
- **Power BI / Power Query / DAX**  
- **Python (pandas, numpy, matplotlib, seaborn)**  
- **Modelado relacional y EDA**  
- **ETL y visualización de datos**

---

## 📊 Resultado  
Ecosistema analítico integral que combina **ETL + modelado + visualización**, permitiendo analizar el desempeño comercial por ciudad, sucursal, marca, cliente y período, apoyando la toma de decisiones basada en datos.
