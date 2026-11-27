# 🔎 Auditor de Calidad y Sesgos en Selección de Personal (Ética en IA)


![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

## 📌 1. Descripción del proyecto

Proyecto de análisis de datos orientado a auditar un proceso de selección de personal, evaluando la calidad de los registros y detectando posibles diferencias en las decisiones de contratación entre dos grupos de candidatos.

Se utiliza Python para depurar datos, calcular indicadores comparativos y generar alertas ante posibles desigualdades en los resultados de selección.

## 🎯 2. Objetivo de negocio

Garantizar la integridad de los datos y evaluar la equidad en un proceso de contratación, identificando posibles patrones de desigualdad entre grupos de candidatos con puntuaciones técnicas similares.

## ⚙️ 3. Metodología

El análisis se desarrolla en tres etapas:

**01. Limpieza y validación de datos**
- Identificar registros con experiencia negativa.
- Detectar puntuaciones técnicas ausentes (`None`).
- Separar registros válidos e inválidos.

**02. Análisis comparativo**
- Calcular la puntuación técnica promedio por grupo.
- Obtener el número de candidatos contratados.
- Calcular y comparar las tasas de contratación.

**03. Detección de posibles sesgos**
- Comparar las tasas de contratación.
- Evaluar las diferencias entre puntuaciones técnicas.
- Activar una alerta si la diferencia de contratación supera los 20 puntos porcentuales y las puntuaciones son similares.

## 📊 4. Dataset e indicadores

**Dataset:** 11 registros sintéticos de candidatos.

| Variable | Descripción |
|---|---|
| `id` | Identificador del candidato |
| `grupo` | Grupo de pertenencia |
| `experiencia_anos` | Años de experiencia |
| `puntaje_tecnico` | Resultado de evaluación técnica |
| `contratado` | Resultado de selección (True/False) |

**KPIs del análisis:**
- Total de registros válidos e inválidos.
- Puntuación técnica promedio por grupo.
- Tasa de contratación por grupo.
- Diferencia entre tasas de contratación.

**Regla de negocio:**

Tasa de contratación = (Contratados / Candidatos válidos) × 100

Umbral de alerta: diferencia superior a 20 puntos porcentuales, condicionada a que los resultados técnicos sean similares.

## 🛠️ 5. Tecnologías y conceptos aplicados

**Herramientas:** Python · Google Colab · GitHub

**Fundamentos de Python:**
- Listas y diccionarios.
- Variables y tipos de datos.
- Condicionales y bucles (`if`, `for`).
- Funciones.
- Contadores y acumuladores.
- Validación de valores nulos (`None`).
- Operaciones matemáticas y porcentajes.

## 💡 6. Valor para el negocio

- Mejorar la calidad y fiabilidad de los datos.
- Identificar posibles inconsistencias en la selección.
- Detectar diferencias en los resultados de contratación.
- Facilitar decisiones basadas en evidencias.
- Promover procesos de selección más transparentes y equitativos.

## Conclusiones:
Los resultados justifican una auditoría más profunda para investigar posibles sesgos en la contratación. Sin embargo, esta diferencia constituye una señal de alerta y no una prueba definitiva de discriminación.

---

**Autora:** Marina  
**Nivel:** Intermedio  
**Categoría:** Data Analytics | People Analytics  
**Estado:** En desarrollo
