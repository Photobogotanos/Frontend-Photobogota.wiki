# 🧪 Photo Bogotá — Pruebas Unitarias (Backend)
### Ficha PB 3311942 · ISO/IEC 25010 · Spring Boot

<br>

<div align="center">

![Estado](https://img.shields.io/badge/Estado-Completo-00C853?style=for-the-badge)
![Promedio](https://img.shields.io/badge/Promedio_Consolidado-87.20%25-4CAF50?style=for-the-badge)
![JaCoCo](https://img.shields.io/badge/JaCoCo-90%25-2196F3?style=for-the-badge)
![SonarCloud](https://img.shields.io/badge/SonarCloud-84.39%25-2196F3?style=for-the-badge)

</div>

---

## 🎯 Resultado General

$$ \text{Promedio Consolidado} = \frac{90\text{\%} \text{ (JaCoCo)} + 84.39\text{\%} \text{ (SonarCloud)}}{2} = \mathbf{87.20\text{\%}} $$

<div align="center">

| Métrica                        | Resultado   | Estado          |
|--------------------------------|-------------|-----------------|
| **Promedio Consolidado**       | **87.20%**  | ✅ Cumple        |
| JaCoCo (Instrucciones)         | **90%**     | ✅ Aprobado      |
| SonarCloud (Cobertura)         | **84.39%**  | ✅ Cumple        |
| Ramas (Branches)               | **67%**     | ✅ Aprobado      |
| Métodos                        | **89%**     | ✅ Aprobado      |
| Clases                         | **98%**     | ✅ Aprobado      |
| Duplicación de código          | **0.6%**    | ✅ Excelente     |

</div>

> Supera el umbral mínimo del **80%** exigido por ISO/IEC 25010 (Mantenibilidad y Adecuación Funcional).

---

## 📋 Resumen Ejecutivo

- Proyecto evaluado: `api` (Backend Spring Boot)
- Total auditado: **15.572 instrucciones** · **3.593 líneas**
- Aislamiento de dependencias externas (MongoDB, Cloudinary, SMTP) mediante **JUnit 5 + Mockito**
- Integración continua con **GitHub Actions** (CodeQL + SonarCloud)
- Quality Gate de SonarCloud: **Cumplido**

---

<details>
<summary><strong>📊 Métricas Globales de Cobertura — JaCoCo (clic para expandir)</strong></summary>

<br>

| Métrica de Cobertura         | Cobertura Obtenida | Total Auditado              | Criterio Mín. | Estado     |
|------------------------------|:------------------:|-----------------------------|:-------------:|------------|
| **Instrucciones / Líneas**   | **90%**            | 14.017 de 15.572 inst.      | 80%           | 🟢 Aprobado |
| **Ramas (Branches if/else)** | **67%**            | 712 de 1.060 ramas          | 60%           | 🟢 Aprobado |
| **Métodos**                  | **89%**            | 598 de 672 métodos          | 80%           | 🟢 Aprobado |
| **Clases**                   | **98%**            | 97 de 99 clases             | 85%           | 🟢 Aprobado |

</details>

---

<details>
<summary><strong>📦 Cobertura por Paquetes (clic para expandir)</strong></summary>

<br>

| Paquete                          | Tipo de Componente                                      | Instrucciones | Ramas | Estado     |
|----------------------------------|---------------------------------------------------------|:-------------:|:-----:|------------|
| `com.photobogota.api.config`     | Filtros (JWT, RateLimit, Mantenimiento) y Seguridad     | **97%**       | 74%   | 🟢 PASSED  |
| `com.photobogota.api.exception`  | GlobalExceptionHandler                                  | **97%**       | 80%   | 🟢 PASSED  |
| `com.photobogota.api.mapper`     | Transformación DTOs y Entidades (MapStruct)             | **96%**       | 75%   | 🟢 PASSED  |
| `com.photobogota.api.model`      | Modelos de Dominio y Enums                              | **96%**       | 0%    | 🟢 PASSED  |
| `com.photobogota.api.controller` | Endpoints REST                                          | **94%**       | 66%   | 🟢 PASSED  |
| `com.photobogota.api.storage`    | Gestión Multimedia (Cloudinary / LocalStorage)          | **94%**       | 91%   | 🟢 PASSED  |
| `com.photobogota.api.service`    | Lógica de Negocio                                       | **87%**       | 66%   | 🟢 PASSED  |
| `com.photobogota.api.utils`      | Utilidades y Constantes                                 | **82%**       | 83%   | 🟢 PASSED  |
| `com.photobogota.api.dto`        | DTOs y Validadores                                      | **70%**       | 38%   | 🟢 PASSED  |
| `com.photobogota.api`            | Clase Principal (`ApiApplication`)                      | **37%**       | N/A   | 🟢 PASSED  |
| `com.photobogota.api.logger`    | AppLogger                                               | **0%**        | N/A   | 🟡 Excluido|

</details>

---

<details>
<summary><strong>🔄 Integración Continua y Análisis Estático (clic para expandir)</strong></summary>

<br>

| Herramienta                  | Resultado                                      | Estado          |
|-----------------------------|------------------------------------------------|-----------------|
| **GitHub CodeQL**           | Sin vulnerabilidades críticas (SAST limpio)    | 🟢 Successful   |
| **SonarCloud Quality Gate** | Cobertura 84.39% · Duplicación 0.6%            | 🟢 Cumplido     |

- CodeQL Analysis (Java/Kotlin & Actions): ejecutado exitosamente (37s – 2m)
- SonarCloud supera los umbrales mínimos exigidos para integración de código limpio

</details>

---

<details>
<summary><strong>🛠️ Entorno y Herramientas (clic para expandir)</strong></summary>

<br>

| Elemento                     | Detalle                                      |
|-----------------------------|----------------------------------------------|
| Lenguaje & Runtime          | Java 21 / 25                                 |
| Framework                   | Spring Boot 3 / 4                            |
| Aislamiento & Mocks         | Mockito · MapStruct 1.6.3 · Lombok           |
| Comando de generación       | `.\mvnw.cmd clean test`                      |
| Ubicación del reporte       | `target/site/jacoco/index.html`              |

</details>

---

## 🔍 Hallazgos Principales

- Promedio consolidado **87.20%** (JaCoCo 90% + SonarCloud 84.39%).
- Baja duplicación de código (**0.6%**), reflejando una arquitectura modular.
- Escaneo de seguridad con CodeQL sin hallazgos críticos.
- El paquete `logger` fue excluido intencionalmente de la cobertura.

---

## 📂 Evidencias

| Recurso                              | Enlace |
|--------------------------------------|--------|
| Carpeta Drive (Reportes HTML + Capturas) | [Abrir carpeta](https://drive.google.com/drive/folders/1M8_ryOtfh9zdKM0ANqXXd52lUI92a7mn?usp=sharing) |

---

<div align="center">

**Photo Bogotá QA** · Pruebas Unitarias · ISO/IEC 25010 · JaCoCo + SonarCloud

</div>