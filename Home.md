# 📐 Photo Bogotá — Informe General ISO/IEC 25010
### Ficha PB 3311942 · Modelo de Calidad del Producto de Software (SQuaRE)

<br>

<div align="center">

![Estado](https://img.shields.io/badge/Estado-Completo-00C853?style=for-the-badge)
![Índice](https://img.shields.io/badge/Índice_Global-82.45%25-2196F3?style=for-the-badge)
![Estándar](https://img.shields.io/badge/Estándar-ISO/IEC_25010-9C27B0?style=for-the-badge)

</div>

---

## 1. Objetivo del Documento

El presente informe consolida la evaluación de calidad del producto de software **Photo Bogotá** bajo el modelo internacional **ISO/IEC 25010 (SQuaRE)**. Se analizan las características y subcaracterísticas de calidad del producto a partir de los resultados obtenidos en las suites de:

- Accesibilidad y Usabilidad
- Pruebas Unitarias
- Pruebas End-to-End (E2E)
- Pruebas de Rendimiento, Carga y Estrés

El objetivo es determinar el grado de cumplimiento del sistema frente a los criterios de calidad definidos y al umbral de aceptación del **80%**.

---

## 2. Índice Global de Calidad

$$
\text{Índice Global} = \frac{87.84 + 87.20 + 83.33 + 71.44}{4} = \mathbf{82.45\%}
$$

| Dimensión Evaluada              | Resultado   | Estado        | Característica ISO/IEC 25010 principal      |
|---------------------------------|-------------|---------------|---------------------------------------------|
| Accesibilidad y Usabilidad      | **87.84%**  | ✅ Cumple      | Usabilidad                                  |
| Pruebas Unitarias               | **87.20%**  | ✅ Cumple      | Mantenibilidad + Adecuación Funcional       |
| Pruebas End-to-End              | **83.33%**  | ✅ Cumple      | Adecuación Funcional + Fiabilidad           |
| Rendimiento, Carga y Estrés     | **71.44%**  | 🟡 Aceptable   | Eficiencia de Desempeño                     |
| **Índice Global**               | **82.45%**  | 🟢 **Óptimo**  | —                                           |

> La plataforma **supera el umbral de aceptación del 80%**.

<br>

> 📄 **Informe General ISO/IEC 25010 (completo):**  
> [Abrir documento en Google Docs](https://docs.google.com/document/d/1OuZoWfBdfOiZc1zqZZD1FHxSJttvxIE6/edit?usp=sharing&ouid=117620607681513346931&rtpof=true&sd=true)

---

## 3. Mapeo a las Características de ISO/IEC 25010

| Característica ISO/IEC 25010     | Subcaracterísticas evaluadas                          | Evidencia principal                     | Nivel de cumplimiento |
|----------------------------------|-------------------------------------------------------|-----------------------------------------|-----------------------|
| **Adecuación Funcional**         | Completitud, corrección y pertinencia funcional       | Pruebas Unitarias + E2E                 | Alto                  |
| **Eficiencia de Desempeño**      | Comportamiento temporal, utilización de recursos      | JMeter (16 escenarios)                  | Medio                 |
| **Usabilidad**                   | Operabilidad, protección contra errores, accesibilidad| Lighthouse + WCAG 2.1                   | Alto                  |
| **Fiabilidad**                   | Madurez, disponibilidad, tolerancia a fallos          | E2E (tasa de éxito efectiva 83.33%)     | Alto                  |
| **Mantenibilidad**               | Modularidad, reusabilidad, analizabilidad, modificabilidad | JaCoCo + SonarCloud (0.6% duplicación) | Alto                  |
| **Seguridad**                    | Confidencialidad, integridad, autenticación           | CodeQL + filtros JWT / RBAC             | Alto                  |
| **Compatibilidad**               | Coexistencia e interoperabilidad                      | Pruebas cross-browser (3 motores)       | Alto                  |
| **Portabilidad**                 | Adaptabilidad, instalabilidad                         | Despliegue en Vercel + arquitectura Spring Boot | Medio            |

---

## 4. Resumen por Característica

### 4.1 Adecuación Funcional
- Las pruebas unitarias cubren la lógica de negocio, controladores y servicios.
- Las pruebas E2E validan flujos completos de los roles Visitante, Miembro, Socio, Moderador y Administrador.
- **Resultado:** Cumplimiento alto. No se identificaron bloqueos funcionales críticos.

### 4.2 Eficiencia de Desempeño
- 16 escenarios de carga y estrés con Apache JMeter.
- Promedio de éxito: **71.44%**.
- Lecturas estables; escrituras y algunos listados afectados por rate limiting y concurrencia.
- **Resultado:** Cumplimiento medio. Requiere optimización prioritaria.

### 4.3 Usabilidad y Accesibilidad
- Auditoría de 32 módulos con Lighthouse y cumplimiento WCAG 2.1 (A y AA).
- Promedio de accesibilidad: **87.84%**.
- **Resultado:** Cumplimiento alto.

### 4.4 Fiabilidad
- Tasa de éxito efectiva en E2E: **83.33%** (110/132).
- La mayoría de fallos se debieron a infraestructura de pruebas (rate limit), no a defectos funcionales.
- **Resultado:** Cumplimiento alto.

### 4.5 Mantenibilidad
- JaCoCo: **90%** de instrucciones.
- SonarCloud: **84.39%** de cobertura y **0.6%** de duplicación.
- Promedio consolidado: **87.20%**.
- **Resultado:** Cumplimiento alto.

### 4.6 Seguridad
- Escaneo CodeQL sin vulnerabilidades críticas.
- Implementación de JWT, rate limiting y control de acceso por roles (RBAC).
- **Resultado:** Cumplimiento alto.

---

## 5. Conclusiones Generales

1. El sistema alcanza un **Índice Global de Calidad del 82.45%**, superando el umbral del 80%.
2. Las dimensiones de **Usabilidad, Mantenibilidad, Adecuación Funcional y Fiabilidad** presentan un nivel alto de madurez.
3. La dimensión más débil es **Eficiencia de Desempeño (71.44%)**, principalmente por el comportamiento de endpoints de escritura bajo carga concurrente.
4. La arquitectura modular, la baja duplicación de código y la automatización de pruebas (unitarias + E2E + CI/CD) favorecen la mantenibilidad y evolución del producto.

---

## 6. Recomendaciones Prioritarias

1. Optimizar los endpoints de escritura y el rate limiting para mejorar el desempeño bajo carga.
2. Reducir los tiempos de respuesta del flujo de autenticación.
3. Mantener las auditorías de accesibilidad y el Quality Gate de SonarCloud como requisitos del pipeline.
4. Continuar con la ejecución periódica de las suites E2E y de carga dentro del proceso de CI/CD.

---

## 7. Evidencias

| Dimensión                        | Enlace |
|----------------------------------|--------|
| Accesibilidad y Usabilidad       | [Abrir carpeta](https://drive.google.com/drive/folders/1JuFH2s8N7nJwPXqnXSon4i5cVFCrWLp-?usp=sharing) |
| Pruebas Unitarias                | [Abrir carpeta](https://drive.google.com/drive/folders/1M8_ryOtfh9zdKM0ANqXXd52lUI92a7mn?usp=sharing) |
| Pruebas End-to-End               | [Abrir carpeta](https://drive.google.com/drive/folders/14twyEh1tYHkR4CVctSn2WKQVqoVYOitn?usp=sharing) |
| Rendimiento (JMeter)             | [Abrir carpeta](https://drive.google.com/drive/folders/1Z7d5qmENawuyp4SX4nYdDBbl6iFAr1Tg?usp=drive_link) |
| **Informe General ISO/IEC 25010**| [Abrir documento](https://docs.google.com/document/d/1OuZoWfBdfOiZc1zqZZD1FHxSJttvxIE6/edit?usp=sharing&ouid=117620607681513346931&rtpof=true&sd=true) |

---

<div align="center">

**Photo Bogotá QA** · Informe General ISO/IEC 25010 · SQuaRE · Septiembre 2026

</div>