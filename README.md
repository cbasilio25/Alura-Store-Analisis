# Alura-Store-Analisis

# AluraStore Latam Análisis

Este proyecto analiza datos de ventas, clientes y logística para cuatro tiendas en Latinoamérica. Incluye los archivos de cada tienda (`tienda_1.csv`, `tienda_2.csv`, `tienda_3.csv`, `tienda_4.csv`) y el cuaderno principal de análisis (`AluraStoreLatamAnalisis.ipynb`). El análisis se desarrolla en Jupyter Notebook para facilitar la visualización y manipulación de datos con Python y pandas.

## Archivos incluidos

| Archivo                       | Descripción                                            |
| ----------------------------- | -----------------------------------------------------  |
| tienda_1.csv                  | Datos detallados de ventas y logística de Tienda 1     |
| tienda_2.csv                  | Datos detallados de ventas y logística de Tienda 2     |
| tienda_3.csv                  | Datos detallados de ventas y logística de Tienda 3     |
| tienda_4.csv                  | Datos detallados de ventas y logística de Tienda 4     |
| AluraStoreLatamAnalisis.ipynb | Notebook de análisis y visualización principal         |

## Estructura de los datos

Cada archivo `.csv` contiene, por fila, la información de una transacción:
- Producto
- Categoría del Producto
- Precio
- Costo de envío
- Fecha de Compra
- Vendedor
- Lugar de Compra
- Calificación del cliente
- Método de pago
- Cantidad de cuotas
- lat (latitud)
- lon (longitud)

El notebook concatena estos datos y agrega una columna para identificar la tienda de origen.

## Principales análisis realizados

- **Facturación total por tienda**: Compara los ingresos generados en cada ubicación.
- **Ventas por categoría de producto**: Analiza la distribución de ventas según las diferentes categorías.
- **Productos más y menos vendidos**: Identifica los cinco productos más y menos populares por tienda.
- **Calificación promedio por tienda**: Calcula la satisfacción media de los clientes en cada local.
- **Costo promedio de envío por tienda**: Visualiza el impacto logístico en cada operación.
- **Recomendaciones estratégicas**: Basándose en la combinación de ingresos, calificaciones y costos de envío, se determina que la tienda **menos eficiente y recomendada para cerrar es la Tienda 3**, sugiriendo redirigir recursos y esfuerzos hacia las otras tiendas para optimizar el rendimiento general.

## Requisitos

- Python 3.x
- Jupyter Notebook o Google Colab
- pandas, matplotlib (instalación recomendada vía pip)

## Uso

1. Abre el archivo `AluraStoreLatamAnalisis.ipynb` en Jupyter Notebook o Colab.
2. Modifica las rutas de los archivos CSV si es necesario.
3. Ejecuta cada celda secuencialmente para visualizar los resultados y gráficas.
4. Revisa los comentarios y gráficos para interpretar las decisiones recomendadas.

***

Este README sirve de guía rápida para entender el propósito y estructura del proyecto, así como la conclusión clave sobre qué tienda resulta menos rentable y recomendada para cerrar según el análisis de datos realizado.