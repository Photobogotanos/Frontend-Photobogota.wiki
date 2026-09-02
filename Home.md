# 📚 Informe de QA — Photo Bogotá 

Documento compilado de las pruebas de calidad del proyecto bajo el marco **ISO/IEC 25010 (SQuaRE)**: **Accesibilidad y Usabilidad**, **Pruebas Unitarias**, **Pruebas E2E** y **Pruebas de Rendimiento**.

## Índice y estado general

| Página | Sección | Estado | Resumen |
|---|---|---|---|
| [Accesibilidad](Accesibilidad) | Accesibilidad & Usabilidad (Lighthouse / ISO 25010) | Completo | 32 módulos evaluados. Promedio de accesibilidad: **87.84%** (rango 79–96%). |
| [Pruebas Unitarias](Pruebas‐Unitarias) | Pruebas Unitarias (JUnit 5 & Mockito) | Completo | Cobertura en Backend Spring Boot 3 (Java 21/25) y aislamiento con Mockito. |
| [Pruebas E2E](Pruebas-E2E) | Pruebas E2E (Playwright) | Parcial | Módulo Login implementado y validado; flujos restantes en proceso. |
| [Pruebas de Rendimiento](Pruebas-de-Rendimiento) | Carga y Estrés (JMeter) | Parcial | Metodología y entorno definidos; recolección de métricas finales en curso. |

## Cómo leer este documento

Cada página corresponde a un tipo de prueba y sigue la misma estructura: **Objetivo**, **Alcance/Ejecución**, **Entorno y herramientas**, **Hallazgos** y **Conclusiones**. Las secciones marcadas como "Parcial" se señalan explícitamente para mantener trazabilidad antes del cierre final de entrega.

---
*Repositorio del proyecto: [Frontend-Photobogota](https://github.com/Photobogotanos/Frontend-Photobogota) · [backend-photobogota](https://github.com/SebasYe05/backend-photobogota)*