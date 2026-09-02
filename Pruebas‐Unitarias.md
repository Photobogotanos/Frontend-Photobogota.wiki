# Pruebas Unitarias — Backend Photo Bogotá

**Estado:** Completo  
**Proyecto:** `api` (Backend Spring Boot)  
**Estándar de Referencia:** ISO/IEC 25010 — Mantenibilidad y Adecuación Funcional  
**Herramienta de Cobertura:** JaCoCo (Java Code Coverage Plugin v0.8.12)  
**Integración Continua:** GitHub Actions (CodeQL & SonarCloud)

---

## 1. Objetivo del Documento

Cuantificar y verificar la cobertura de código y la correcta ejecución de la lógica de negocio, controladores REST, filtros de seguridad y servicios en el backend de **Photo Bogotá**, aislando componentes externos (base de datos MongoDB, Cloudinary, servidor SMTP) mediante pruebas unitarias automatizadas con **JUnit 5** y **Mockito**.

---

## 2. Métricas Globales de Cobertura (JaCoCo)

Resumen extraído del reporte oficial de JaCoCo tras evaluar las 15,572 instrucciones y 3,593 líneas de código del proyecto:

| Métrica de Cobertura | Cobertura Obtenida | Total Auditado | Criterio Min. | Estado |
|---|:---:|:---:|:---:|:---:|
| **Instrucciones / Líneas** | **90%** | 14,017 de 15,572 inst. | 80% | 🟢 Aprobado |
| **Ramas (Branches if/else)** | **67%** | 712 de 1,060 ramas | 60% | 🟢 Aprobado |
| **Métodos** | **89%** | 598 de 672 métodos | 80% | 🟢 Aprobado |
| **Clases** | **98%** | 97 de 99 clases | 85% | 🟢 Aprobado |

---

## 3. Cobertura por Paquetes de la Arquitectura

Desglose de ejecución por capas del sistema (`com.photobogota.api`):

| Paquete del Proyecto | Tipo de Componente | Cobertura Instrucciones | Cobertura Ramas | Estado |
|---|---|:---:|:---:|:---:|
| `com.photobogota.api.config` | Filtros (JWT, RateLimit, Mantenimiento) y Seguridad | **97%** | 74% | 🟢 PASSED |
| `com.photobogota.api.exception` | Manejador Global de Excepciones (`GlobalExceptionHandler`) | **97%** | 80% | 🟢 PASSED |
| `com.photobogota.api.mapper` | Transformación DTOs y Entidades (MapStruct) | **96%** | 75% | 🟢 PASSED |
| `com.photobogota.api.model` | Modelos de Dominio y Enums de Sistema | **96%** | 0% | 🟢 PASSED |
| `com.photobogota.api.controller` | Endpoints REST (Auth, Admin, Spots, Reportes, etc.) | **94%** | 66% | 🟢 PASSED |
| `com.photobogota.api.storage` | Gestión Multimedia (Cloudinary / LocalStorage) | **94%** | 91% | 🟢 PASSED |
| `com.photobogota.api.service` | Lógica de Negocio y Servicios del Dominio | **87%** | 66% | 🟢 PASSED |
| `com.photobogota.api.utils` | Utilidades de Stream y Constantes API | **82%** | 83% | 🟢 PASSED |
| `com.photobogota.api.dto` | DTOs y Validadores Personalizados | **70%** | 38% | 🟢 PASSED |
| `com.photobogota.api` | Clase Principal (`ApiApplication`) | **37%** | N/A | 🟢 PASSED |
| `com.photobogota.api.logger` | Componente de Logging (`AppLogger`) | **0%** | N/A | 🟡 Excluido |

---

## 4. Integración Continua (CI/CD) y Análisis Estático

El repositorio cuenta con automatización de análisis de calidad y seguridad mediante **GitHub Actions**:

- **GitHub CodeQL Analysis (Java/Kotlin & Actions):** 🟢 **Successful (37s - 2m)**  
  Validación de seguridad del código fuente limpia, sin hallazgos de vulnerabilidades críticas (SAST).
- **SonarCloud Code Analysis:** 🟢 **Quality Gate Cumplido en Cobertura (84.39%) y Duplicación (0.6%)**  
  Supera con éxito los umbrales mínimos exigidos para integración de código limpio.

---

## 5. Entorno y Herramientas de Ejecución

- **Lenguaje & Runtime:** Java 21 / 25 (`<java.version>`)
- **Framework Principal:** Spring Boot 3 / 4 (`spring-boot-starter-webmvc-test`, `spring-boot-starter-data-mongodb-test`)
- **Aislamiento & Mocks:** Mockito, MapStruct (`1.6.3`), Lombok
- **Comando de Generación:** `.\mvnw.cmd clean test`
- **Ubicación del Reporte:** `target/site/jacoco/index.html`

---

## 6. Evidencia y Documentación Adjunta

📁 **Repositorio de Evidencias en Google Drive:**  
Para consultar los artefactos generados, reportes en HTML, capturas de pantalla de la ejecución y logs de las pruebas unitarias del backend, accede a la carpeta pública del proyecto:  
👉 [Carpeta Drive: PRUEBAS UNITARIAS](https://drive.google.com/drive/folders/1M8_ryOtfh9zdKM0ANqXXd52lUI92a7mn?usp=sharing)

---

## 7. Conclusiones y Hallazgos

- **Cumplimiento de Estándares:** Tanto SonarCloud (**84.39%**) como JaCoCo (**90%**) confirman que las pruebas unitarias superan el mínimo del 80% requerido por el estándar de calidad ISO/IEC 25010.
- **Baja Duplicación:** La métrica de duplicación de código en **0.6%** evidencia una arquitectura modular orientada a reutilización.
- **Seguridad Garantizada:** El escaneo con CodeQL no identificó brechas o vulnerabilidades en el código del servidor backend.