# 📸 Photo Bogotá — QA Report
### Ficha PB 3311942 · ISO/IEC 25010 (SQuaRE)

<br>

<div align="center">

![Status](https://img.shields.io/badge/Estado-Óptimo-00C853?style=for-the-badge)
![Calidad](https://img.shields.io/badge/Índice_Global-86.12%25-2196F3?style=for-the-badge)
![Umbral](https://img.shields.io/badge/Umbral_Aceptación-80%25-FF9800?style=for-the-badge)

</div>

---

## 🎯 Índice Global de Calidad

> **Resultado consolidado del sistema**

$$ \text{Índice Global} = \frac{87.84 + 87.20 + 83.33}{3} \text{\%} = 86.12 \text{\%} $$

<div align="center">

| Dimensión                                                                 | Resultado  | Estado        |
| ------------------------------------------------------------------------- | ---------- | ------------- |
| [**Accesibilidad**](Accesibilidad-y-Usabilidad)                           | **87.84%** | ✅ Cumple      |
| [**Pruebas Unitarias**](Pruebas-Unitarias)                                | **87.20%** | ✅ Cumple      |
| [**Pruebas E2E**](Pruebas-E2E)                                            | **83.33%** | ✅ Cumple      |
| **Índice Global**                                                         | **86.12%** | 🟢 **Óptimo** |

</div>

> La plataforma **supera el umbral de aceptación del 80%**, certificando un nivel óptimo de operabilidad, mantenibilidad e inclusión funcional.

---

## 📊 Estado General de Pruebas

| Dimensión                        | Cobertura                              | Estado          | Estándar / Herramientas                          | Resultado                          |
|----------------------------------|----------------------------------------|------------------|--------------------------------------------------|------------------------------------|
| **Accesibilidad y Usabilidad**   | 32 módulos / vistas                    | 🟢 Completo     | ISO/IEC 25010 · WCAG 2.1 · Lighthouse            | **87.84%**                         |
| **Pruebas Unitarias**            | Backend Spring Boot (9 paquetes)       | 🟢 Completo     | JUnit 5 · JaCoCo · SonarCloud                    | **87.20%** *(Sonar 84.39% / JaCoCo 90%)* |
| **Pruebas End-to-End**           | 132 tests · 16 suites                  | 🟢 Completo     | Playwright (Chromium · Firefox · WebKit)         | **83.33%** *(110/132 exitosas)*    |
| **Pruebas de Rendimiento**       | Carga y estrés                         | 🟡 Parcial      | Apache JMeter · Lighthouse Performance           | **58.06%** *(Lighthouse)* · JMeter en proceso |

---

## 🔍 Resumen Ejecutivo

### 1. Accesibilidad y Usabilidad — 87.84%
Auditoría sobre **32 módulos** en los roles Visitante, Miembro, Socio, Moderador y Administrador.  
Cumple **WCAG 2.1 niveles A y AA**, con marcado semántico HTML estricto y compatibilidad verificada en Chromium/Brave.

### 2. Pruebas Unitarias — 87.20%
Cobertura de lógica de negocio en Spring Boot con **JUnit 5 + Mockito**.  
- SonarCloud: **84.39%** de cobertura · **0.6%** de duplicación  
- JaCoCo: **90%** de instrucciones

### 3. Pruebas End-to-End — 83.33%
Evaluación de flujos completos contra backend activo con **Playwright**.  
- 132 combinaciones cross-browser (Chromium, Firefox, Safari/WebKit)  
- **110 pruebas exitosas** (104 directas + 6 recuperadas)

### 4. Rendimiento y Carga — En progreso
Evaluación de tiempos de respuesta y comportamiento bajo carga concurrente con **Apache JMeter** y **Lighthouse Performance**.

---

## 📂 Evidencias

Todas las capturas, auditorías, trazas de Playwright, reportes HTML de JaCoCo e informes detallados están disponibles en Google Drive:

<div align="center">

| Dimensión                    | Enlace |
|-----------------------------|--------|
| Accesibilidad y Usabilidad  | [Abrir carpeta](https://drive.google.com/drive/folders/1JuFH2s8N7nJwPXqnXSon4i5cVFCrWLp-?usp=sharing) |
| Pruebas Unitarias (Backend) | [Abrir carpeta](https://drive.google.com/drive/folders/1M8_ryOtfh9zdKM0ANqXXd52lUI92a7mn?usp=sharing) |
| Pruebas End-to-End          | [Abrir carpeta](https://drive.google.com/drive/folders/14twyEh1tYHkR4CVctSn2WKQVqoVYOitn?usp=sharing) |

</div>

---

## 🔗 Repositorios

- Frontend → [Frontend-Photobogota](https://github.com/Photobogotanos/Frontend-Photobogota)
- Backend → [backend-photobogota](https://github.com/SebasYe05/backend-photobogota)

---

<div align="center">

**Photo Bogotá QA** · ISO/IEC 25010 · Actualizado Septiembre 2026

</div>