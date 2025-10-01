## Autor
Pedro Yáñez  

# Dashboard Interactivo con Dash y Plotly

Este repositorio contiene un ejemplo práctico de cómo crear un **dashboard interactivo** utilizando las librerías **Dash** y **Plotly** en Python.

## Descripción
El notebook `Uso_de_Librería_dash_plotly.ipynb` muestra cómo construir un dashboard con:
- Dropdown para seleccionar productos (Cobre, Oro, Plata).
- Gráfico de barras para visualizar ventas mensuales.
- Gráfico de líneas para mostrar la tendencia de ventas.

Este ejemplo fue implementado y probado en Google Colab, utilizando `flask-ngrok` para exponer la aplicación web.

## Tecnologías utilizadas
- Python 3
- Pandas
- Numpy
- Dash
- Plotly
- Flask-ngrok (para ejecutar en Google Colab)

## Cómo ejecutar
1. Clonar este repositorio o abrir el notebook en Google Colab.
2. Instalar dependencias necesarias:
   ```bash
   pip install dash plotly flask-ngrok
   ```
3. Ejecutar todas las celdas del notebook.
4. Abrir la URL generada por ngrok para visualizar el dashboard.

## Ejemplo de salida
El dashboard permite:
- Seleccionar un producto desde un menú desplegable.
- Visualizar las ventas en gráfico de barras.
- Analizar la tendencia mensual mediante gráfico de líneas.

