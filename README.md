# Análisis de ventas inmobiliarias: CDMX y Bogotá (2023–2024)

Dashboard en Tableau sobre el desempeño comercial de 8,500 ventas de propiedades.

**[Ver dashboard en Tableau Public](https://public.tableau.com/views/ProyectoInmobiliario/OverviewEjecutivo?:language=es-ES&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)**

![Overview ejecutivo](Img/Overview.png)

## Preguntas de negocio
- ¿Cómo evolucionaron los ingresos entre 2023 y 2024?
- ¿Qué ciudades, tipos de propiedad, canales y segmentos generan los ingresos?
- ¿Cómo se comportan las compras de cada cohorte de clientes en el tiempo?

## Datos
Modelo de una tabla de hechos (ventas) y dos dimensiones (clientes y propiedades).

| Tabla | Registros |
|---|---|
| hecho_ventas_propiedades | 8,500 |
| dim_clientes | 3,500 |
| dim_propiedades | 8,000 |

## Indicadores principales
| Indicador | Valor |
|---|---|
| Ingresos totales | $6,013 M |
| Comisiones | $200.6 M |
| Ticket promedio | $707,353 |
| Clientes compradores | 3,139 |

## Hallazgos
- Los ingresos crecieron **11.1%** en 2024 ($3,165 M contra $2,848 M) y superaron a 2023 en 11 de 12 meses.
- Ciudad de México genera el **54%** de los ingresos con menos ventas que Bogotá, gracias a un ticket promedio mayor.
- El **73%** de los ingresos pasa por corredores, lo que indica dependencia de intermediarios.
- Los clientes del segmento "Primera vez" aportan el **63%** de los ingresos; "Alto patrimonio", el 13%.
- Casa, Comercial y Departamento aportan entre **31% y 37%** cada uno.
- Comercial vende una quinta parte de las unidades de Departamento, con un ticket **5 veces mayor**.
- En promedio, entre 8% y 10% de los clientes de las cohortes de 2023 vuelve a comprar en cada uno de los 12 meses siguientes, sin una caída marcada con el tiempo.

## Contenido del dashboard
1. **Overview ejecutivo:** indicadores, comparación mensual y ciudades.
2. **Análisis comercial:** tipo de propiedad, canal y segmento.
3. **Análisis de cohortes:** porcentaje de retención de clientes según el mes de primera compra.

![Análisis comercial](Img/Comercial.png)
![Análisis de cohortes](Img/Cohortes.png)

## Herramientas
Tableau: campos calculados, expresiones LOD, análisis de cohortes y dashboards.

## Nota
Proyecto realizado en el programa de Data Analyst de TripleTen.
