# 🦸‍♂️ El Mundo de los Superhéroes: Modelado Relacional y Consultas SQL

## 📌 Descripción del Proyecto
Este proyecto transforma un conjunto de datos plano sobre superhéroes (`heroes_information.csv`) en un modelo relacional eficiente y realiza consultas analíticas utilizando **SQL** y **`pandasql`**. 

El análisis abarca desde el diseño e implementación de tablas con integridad referencial (`PRIMARY KEY`, `FOREIGN KEY`), la limpieza de datos nulos o atípicos (valores `-99.0`), hasta la ejecución de sintaxis SQL dentro de Python para extraer métricas clave por editorial y características físicas.

---

## 🎯 Objetivos y Habilidades Demostradas
- **Modelado Relacional:** Diseño de un esquema de base de datos normalizado para evitar la duplicación de datos (editoriales, razas, etc.).
- **DDL y DML en SQL:** Creación de tablas con restricciones, inserción de registros y limpieza de datos con sentencias `UPDATE`.
- **Consultas Avanzadas:** Uso de `JOIN`, subconsultas, vistas (`CREATE VIEW`) y funciones de agregación (`AVG`, `GROUP BY`).
- **Integración SQL + Python:** Ejecución de consultas SQL directas en entornos Data Science utilizando la librería `pandasql`.

---

## 📊 Consultas Destacadas en el Proyecto
- Reconstrucción de la estructura original mediante `JOIN` y creación de la vista `superheroe`.
- Identificación del superhéroe con mayor estatura en la muestra.
- Filtrado de superhéroes cuyo peso supera el promedio general.
- **Cálculo del promedio de estatura agrupado por editorial (`Publisher`) usando `pandasql`**.

---

## 🛠️ Tecnologías Utilizadas
- **Lenguaje / Librerías:** Python 3.x, Pandas, `pandasql` (`sqldf`)
- **Base de Datos Conceptional:** SQL (DDL, DML, DQL)
- **Entorno:** Google Colab / Jupyter Notebook, MySQL

---
👤 **Autor:** Moisés Navarrete Bautista  
📂 **LinkedIn:** [linkedin.com/in/moisesnavarretebautista](https://www.linkedin.com/in/moisesnavarretebautista/)
