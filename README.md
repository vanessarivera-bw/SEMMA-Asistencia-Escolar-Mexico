<div align="center">

# 🎓 Factores Asociados a la Asistencia Escolar en México (ENIGH 2024) — Metodología SEMMA

**Análisis predictivo y explicativo de la asistencia escolar en jóvenes de 15 a 24 años utilizando microdatos del INEGI (ENIGH 2024) y modelos de clasificación bajo el marco SEMMA.**

![Estado](https://img.shields.io/badge/Estado-Completado-2ea44f?style=for-the-badge)
![Metodología](https://img.shields.io/badge/Metodología-SEMMA-0969da?style=for-the-badge)
![Dataset](https://img.shields.io/badge/Datos-INEGI%20ENIGH%202024%20%7C%2051%2C099%20Registros-20beff?style=for-the-badge)
![Lenguaje](https://img.shields.io/badge/Lenguaje-R-276DC3?style=for-the-badge&logo=r&logoColor=white)
![Mejor Modelo](https://img.shields.io/badge/Mejor%20Modelo-Random%20Forest%20(AUC%200.932)-8250df?style=for-the-badge)

</div>

---

## 📌 Descripción del Proyecto

La continuidad educativa en la juventud está condicionada por factores sociodemográficos, laborales y familiares. Este proyecto aplica las cinco etapas de la metodología **SEMMA (*Sample, Explore, Modify, Model, Assess*)** sobre la **Encuesta Nacional de Ingresos y Gastos de los Hogares (ENIGH) 2024** del **INEGI**, enfocándose en la población de **15 a 24 años** (`51,099` registros). Se entrenan y comparan tres modelos de clasificación binaria (**Regresión Logística**, **Árbol de Decisión** y **Random Forest**) para predecir la asistencia escolar (`asis_esc`) e identificar sus principales determinantes.

### 🎯 Objetivo General

Analizar los factores asociados a la asistencia escolar de personas de 15 a 24 años en México mediante microdatos de la ENIGH 2024, aplicando modelos de clasificación supervisada bajo la metodología SEMMA.

---

## 🔄 Flujo Metodológico (SEMMA)

```mermaid
flowchart LR
    A["1. Sample<br/>ENIGH 2024 (15–24 años)<br/>51,099 registros · Split 70/30"] --> B["2. Explore<br/>EDA en entrenamiento<br/>Detección de Data Leakage"]
    B --> C["3. Modify<br/>Limpieza de códigos '&'<br/>Tope P99 (84 h) · Agrupaciones"]
    C --> D["4. Model<br/>Regresión Logística<br/>Árbol de Decisión · Random Forest"]
    D --> E["5. Assess<br/>Test (n = 15,301)<br/>Accuracy ~86% · AUC > 0.92"]
```

---

## 🗂️ Datos, Limpieza y Prevención de *Data Leakage*

### Población y Partición
* **Fuente:** ENIGH 2024 — Módulo de integrantes del hogar (INEGI).
* **Población filtrada:** Personas de **15 a 24 años** (`51,099` registros; **44.9%** asiste a la escuela y **55.1%** no asiste).
* **División estratificada (70/30):** `35,769` entrenamiento / `15,330` prueba. Tras la limpieza final en *Modify*, quedaron **`35,704`** registros de entrenamiento y **`15,301`** de prueba.

### Variables del Estudio

| Variable | Descripción | Tipo | Rol en el modelo |
| :--- | :--- | :--- | :--- |
| `asis_esc` | Asistencia escolar (`1 = Sí`, `0 = No`) | Binaria | **Objetivo** |
| `edad` | Edad de la persona (15 a 24 años) | Numérica | Predictora |
| `sexo` | Sexo de la persona | Categórica | Predictora |
| `alfabetism` | Condición de alfabetismo | Categórica | Predictora |
| `nivelaprob` | Nivel educativo aprobado *(agrupado en 6 categorías)* | Categórica | Predictora |
| `trabajo_mp` | Trabajó durante el último mes | Binaria | Predictora |
| `hor_1` | Horas semanales de trabajo *(vacíos → `0`; tope P99 = `84 h`)* | Numérica | Predictora |
| `entidad` | Entidad federativa de residencia | Categórica | Predictora |
| `edo_conyug` | Situación conyugal *(agrupada en 3 categorías)* | Categórica | Predictora |
| `disc_apren` | Dificultad para aprender *(binaria: `0 = Sin`, `1 = Con`)* | Binaria | Predictora |
| `tiene_b` / `hor_2` | Tenencia de beca y horas de estudio | Categórica / Numérica | **Excluidas (*Data Leakage*)** |

> ⚠️ **Hallazgo clave de calidad de datos (*Data Leakage*):** En el cuestionario de la ENIGH, `tiene_b` está vacía en el **100%** de quienes no asisten y llena en el **100%** de quienes sí asisten; `hor_2` está vacía en el **95.5%** de quienes no asisten. Ambas variables fueron excluidas del modelado para evitar fuga de información y garantizar que los modelos aprendan patrones reales.

---

## 🔍 Hallazgos del Análisis Exploratorio (EDA)

* **Edad:** La asistencia cae drásticamente con la edad: **78.8%** a los 15 años, **46.0%** a los 18 años y **12.3%** a los 24 años. El mayor descenso ocurre entre los **17 y 18 años** (transición tras educación media superior).
* **Situación laboral:** Solo el **23.4%** de quienes trabajaron el mes anterior asiste a la escuela, frente al **65.3%** de quienes no trabajaron. La mediana de jornada laboral es de **48 horas/semana** para quienes no asisten frente a **25 horas/semana** para quienes sí estudian.
* **Nivel educativo aprobado:** La continuidad escolar aumenta con el nivel previo: **2.5%** en primaria, **33.8%** en secundaria, **51.2%** en preparatoria y **66.7%** en estudios profesionales.
* **Situación conyugal:** El **54.4%** de las personas solteras asiste a la escuela, frente a solo el **5
