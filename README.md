# Adventure Works financial performance (SQL)

**EN:** Financial KPIs by country for Adventure Works, computed with SQL and summarized in an executive report.

**ES:** Proyecto del bootcamp Data Analyst de TripleTen. El informe completo, en español, está abajo.

---


Texto copiado de la hoja de entrega "Dashboard" (TripleTen). Tabla de KPIs en `datos/kpis_por_pais.csv` (valores en USD).

## Contexto
Analicé las ventas de AdventureWorks del año 2017 combinando datos de pedidos, productos, territorios y campañas de marketing. Para esto uní las tablas ventas_2017, productos, productos_categorias, territorios y campanas. Realicé el esquema de relacionamiento con sus PK y FK para calcular ingresos, costos, costo de campaña, beneficio bruto, margen de ganancia y ROI por medio de consultas SQL. Con estos datos se pueden tomar decisiones para las próximas campañas de marketing y los territorios a los que se destinen.

## Hallazgos
1. Ninguna campaña cubre su costo. El costo de la campaña de Estados Unidos es 1,920,000.00 y su beneficio bruto es 1,454,468.60.
2. El ROI varía mucho y el margen casi no: los ingresos y costos varían de forma muy similar, mientras que el costo de campaña se mantiene parecido (Estados Unidos 1,920,000.00 vs. Canadá 1,824,000.00).
3. Estados Unidos obtuvo los mayores ingresos, pero aun así no llega a pagar su propia campaña (beneficio bruto 1,454,468.60 vs. costo de campaña 1,920,000.00).

## Implicación
1. Hay que verificar cuánto de las ventas se debe realmente a las campañas, porque la tabla no lo muestra.
2. El margen no permite distinguir qué países aprovechan mejor su campaña. Los datos sugieren evaluar y comparar las campañas con el ROI, no con el margen, que solo mide la rentabilidad de las ventas.

## Preguntas de la entrega
- **¿Diferencia entre margen y ROI?** El margen mira qué tan buena es la venta; el ROI mira qué tan bien rindió el gasto en publicidad.
- **¿Por qué el ROI de Estados Unidos es tan alto frente a otros países?** Porque su beneficio bruto es mayor y el costo de campaña es parecido en todos los países.
- **Si el gasto de campañas subiera 50%, ¿qué pasaría con el ROI?** El ROI% bajaría, quedando más lejos del punto de pagar su propia campaña.

> Nota: las consultas SQL de las partes 1 a 4 están en las lecciones de práctica de la plataforma y no se incluyen en esta carpeta todavía.
