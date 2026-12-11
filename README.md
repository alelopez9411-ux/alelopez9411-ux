<p align="center">
  <img src="assets/header.svg" width="100%" alt="María Alejandra López: Data, BI, Machine Learning aplicado y automatización"/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/maria-alejandra-lopez-datos">LinkedIn</a> ·
  <a href="https://insight-atelier-gallery.lovable.app">Portafolio</a> ·
  <a href="https://proyecto-combustibles-brasil.streamlit.app">App en vivo</a> ·
  <a href="#proyectos-principales">Proyectos</a>
</p>

Analista de datos y Business Intelligence en Bogotá, Colombia. Tengo **5 años de trayectoria laboral**, unos **3 enfocados en datos, BI y automatización** (freelance desde 2023), y estoy creciendo hacia **Machine Learning aplicado**. Me interesa lo que se puede defender: asociaciones y no causas, modelos validados fuera de muestra, cifras que se pueden rastrear hasta el dato.

---

## Cómo trabajo

<p align="center">
  <img src="assets/pipeline.svg" width="100%" alt="Flujo: ingesta, modelado, automatización, decisión"/>
</p>

---

## Proyectos principales

### 1. Combustibles en Brasil: ¿por qué el mismo litro cuesta distinto según dónde estés?
**[Repositorio](https://github.com/alelopez9411-ux/proyecto-combustibles-brasil) · [App en vivo](https://proyecto-combustibles-brasil.streamlit.app)**

| | |
|---|---|
| **Problema** | Entender qué explica la diferencia de precio de gasolina y etanol entre estados, marcas y meses. |
| **Stack** | Python (pandas, Plotly, scikit-learn), SQL (SQLite) y Streamlit. Datos de la ANP, el Banco Central de Brasil y el IBGE. |
| **Hallazgos** | 340.473 precios reales (enero a julio de 2026). La gasolina varía R$ 1,13 por litro entre estados. Un modelo Ridge validado en junio y julio reduce el error un 19 % frente al promedio por estado, y el municipio pesa más que la bandera. La correlación dólar–gasolina de −0,79 resultó ser tendencia (−0,08 al comparar cambios mensuales). |
| **En curso** | Capítulo de diésel y logística, tablas en Excel y dashboard en Power BI. |

### 2. Torre de control logística: predicción de retrasos de entrega
**[Repositorio](https://github.com/alelopez9411-ux/torre-control-logistica)**

| | |
|---|---|
| **Problema** | Anticipar retrasos de entrega en e-commerce para reducir reseñas negativas. |
| **Stack** | SQL en BigQuery (CTE, 9 tablas, distancias geográficas), Python, regresión logística con controles. |
| **Hallazgos** | ~96.000 pedidos reales (Olist). Los retrasos de más de 3 días se asocian con una razón de odds de ~27 para reseñas de 1–2 estrellas. Validado en 11 ventanas mensuales: al revisar el 10 % de pedidos más riesgosos se detecta 1 de cada 4 retrasos (2,5 veces mejor que al azar). |

### 3. Marketing Analytics: embudo, RFM y reporte automatizado con IA
**[Repositorio](https://github.com/alelopez9411-ux/proyecto-marketing-analytics)**

| | |
|---|---|
| **Problema** | Diagnosticar conversión y retención, y automatizar la reportería de campañas. |
| **Stack** | GA4, BigQuery, SQL, Python, Tableau, n8n, JavaScript y Gemini. |
| **Hallazgos** | Embudo sobre 267.116 usuarios con 1,65 % de conversión a compra. RFM y cohortes sobre 5.878 clientes (Gini 0,74). Pruebas de campañas con chi-cuadrado y corrección de Holm. Flujo en n8n que redacta y envía un resumen semanal basado solo en cifras calculadas. |

---

## También en GitHub

- **[Riesgo de crédito y campaña bancaria](https://github.com/alelopez9411-ux/proyecto-finanzas-riesgo-credito):** scorecard con German Credit (AUC 0,77) y modelo de respuesta con Bank Marketing, separado por fecha (AUC 0,65).
- **[Pronóstico de demanda](https://github.com/alelopez9411-ux/proyecto-pronostico-demanda):** series de tiempo con validación en ventanas rodantes (datos sintéticos).
- **[Prueba A/B](https://github.com/alelopez9411-ux/proyecto-ab-testing):** tamaño de muestra, bootstrap y corrección por comparaciones múltiples (datos sintéticos).
- **[Análisis SQL de e-commerce](https://github.com/alelopez9411-ux/proyecto-sql-ecommerce)** y **[dashboards de operaciones en Tableau](https://github.com/alelopez9411-ux/proyecto-tableau-operaciones)** (datos sintéticos).

---

## Stack

| Área | Herramientas |
|---|---|
| **BI y visualización** | Power BI (DAX, Power Query), Tableau, Plotly, Streamlit |
| **Datos** | SQL (BigQuery, SQLite), Python (pandas, NumPy), Excel (fórmulas, tablas dinámicas, Power Query) |
| **ML y estadística** | scikit-learn, statsmodels, regresión logística y Ridge, Gradient Boosting, series de tiempo, pruebas A/B |
| **Automatización** | n8n, Power Automate, macros VBA, reportes asistidos por LLM |
| **Herramientas** | GA4, Google Cloud, Git y GitHub, DBeaver |

---

<p align="center">
  Si quieres revisar el código, los cuadernos o las apps, empieza por cualquiera de los proyectos de arriba.<br/>
  <a href="https://www.linkedin.com/in/maria-alejandra-lopez-datos">Escríbeme por LinkedIn</a>
</p>
