# 📚 Informe de QA — Photo Bogotá (Ficha PB 3311942)

Documento compilado de las pruebas de calidad de la plataforma **Photo Bogotá** bajo el marco internacional **ISO/IEC 25010 (SQuaRE)**, evaluando cuatro dimensiones principales: **Accesibilidad y Usabilidad**, **Pruebas Unitarias**, **Pruebas End-to-End (E2E)** y **Pruebas de Rendimiento**.

---

## Índice Global de Calidad del Software

Para determinar el nivel de calidad integral de la plataforma **Photo Bogotá**, se consolidaron las métricas porcentuales obtenidas en las tres suites principales de pruebas completadas hasta la fecha:

$$\text{Índice Global de Calidad} = \frac{\text{Accesibilidad (87.84\%)} + \text{Pruebas Unitarias (87.20\%)} + \text{Pruebas E2E (83.33\%)}}{3} = \mathbf{86.12\%}$$

> **Resultado del Sistema:** Con una calificación consolidada del **86.12%**, la plataforma supera el umbral de aceptación del **80.0%** definido en los criterios de calidad de software del proyecto, certificando un nivel óptimo de operabilidad, mantenibilidad e inclusión funcional.

---

## 📑 Índice y Estado General de Pruebas

| Página / Sección | Módulo / Cobertura | Estado | Estándar / Herramienta | Resultado Obtenido |
|---|---|:---:|---|:---:|
| [**Accesibilidad y Usabilidad**](Pruebas-Accesibilidad) | 32 Módulos / Vistas de la App | 🟢 Completo | ISO/IEC 25010 / WCAG 2.1 / Google Lighthouse | **87.84%** *(Promedio Accesibilidad)* |
| [**Pruebas Unitarias**](Pruebas-Unitarias) | Backend Spring Boot (9 Paquetes) | 🟢 Completo | ISO/IEC 25010 / JUnit 5 / JaCoCo & SonarCloud | **87.20%** *(84.39% SonarCloud / 90% JaCoCo)* |
| [**Pruebas E2E**](Pruebas-E2E) | 132 Tests Automatizados (16 Suites) | 🟢 Completo | ISO/IEC 25010 / Playwright (3 Navegadores) | **83.33%** *(Tasa de éxito efectiva)* |
| [**Pruebas de Rendimiento**](Pruebas-de-Rendimiento) | Carga y Estrés de Servidor | 🟡 Parcial | Apache JMeter & Lighthouse Performance | **58.06%** *(Lighthouse) / JMeter en proceso* |

---

## Resumen Ejecutivo por Dimensión de Prueba

1. **Accesibilidad y Usabilidad (87.84%):** Auditoría ejecutada sobre 32 módulos en roles de Visitante, Miembro, Socio, Moderador y Administrador. Cumple con los criterios WCAG 2.1 Niveles A y AA, garantizando un marcado semántico HTML estricto y compatibilidad con navegadores Chromium/Brave.
2. **Pruebas Unitarias (87.20%):** Cobertura aislada de lógica de negocio en Spring Boot utilizando JUnit 5 y Mockito. El análisis estático en SonarCloud registró un **84.39% de cobertura** y una **duplicación de código del 0.6%**, mientras que JaCoCo alcanzó un **90% en instrucciones**.
3. **Pruebas End-to-End (83.33%):** Evaluación de flujos completos en tiempo real contra el backend activo utilizando Playwright. Se ejecutaron 132 combinaciones cross-browser (Chromium, Firefox y Safari/WebKit) logrando **110 pruebas exitosas (104 directas + 6 recuperadas)**.
4. **Rendimiento y Carga (En proceso):** Evaluación del tiempo de respuesta y comportamiento bajo carga concurrente mediante Apache JMeter y Google Lighthouse.

---

## Repositorios de Evidencias en Google Drive

Para consultar las capturas de pantalla, auditorías detalladas, trazas de Playwright, reportes HTML de JaCoCo e informes en formato Microsoft Word, accede a las carpetas públicas de Drive:

- [Evidencias de Accesibilidad y Usabilidad](https://drive.google.com/drive/folders/1JuFH2s8N7nJwPXqnXSon4i5cVFCrWLp-?usp=sharing)
- [Evidencias de Pruebas Unitarias Backend](https://drive.google.com/drive/folders/1M8_ryOtfh9zdKM0ANqXXd52lUI92a7mn?usp=sharing)
- [Evidencias de Pruebas End-to-End (E2E)](https://drive.google.com/drive/folders/14twyEh1tYHkR4CVctSn2WKQVqoVYOitn?usp=sharing)

---
*Repositorios del proyecto: [Frontend-Photobogota](https://github.com/Photobogotanos/Frontend-Photobogota) · [backend-photobogota](https://github.com/SebasYe05/backend-photobogota)*