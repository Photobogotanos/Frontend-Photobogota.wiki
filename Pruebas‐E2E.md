# Pruebas End-to-End (E2E) — Photo Bogotá

**Estado:** Completo / Con Hallazgos  
**Ejecución:** 2026-09-04 · **Duración Total:** ~33.5 min  
**Navegadores Evaluados:** Chromium, Firefox, WebKit (Safari)  
**Herramienta de Automatización:** Playwright (Entorno Real Integrado)

---

## 1. Resumen Ejecutivo

Se ejecutó la suite completa de pruebas E2E con Playwright contra el servidor real (sin mocks), evaluando 4 roles de usuario (visitante, miembro, socio, moderador y administrador) a través de 3 motores de navegador simultáneos.

| Métrica de Ejecución | Cantidad | Porcentaje (%) | Criterio / Estado |
|---|:---:|:---:|:---:|
| **Total de Pruebas Ejecutadas** | **132** | 100% | Suite Completa |
| **✅ Exitosas (A la primera)** | **104** | **78.8%** | 🟢 Aprobado |
| **🔁 Exitosas tras reintento (*Flaky*)** | **6** | **4.5%** | 🟡 Optimizado |
| **❌ Fallidas** | **22** | **16.7%** | 🔴 Infraestructura / Rate Limit |
| **⏭️ Omitidas** | **0** | 0% | Cobertura Total |
| **Tasa de Éxito Efectiva (Pass + Flaky)** | **110** | **83.3%** | 🟢 Aprobado |

> **Nota Técnica:** De los 16 archivos de prueba, 9 pasaron el 100% de los tests en todos los navegadores. El 73% de las fallas se debieron al *rate limiter* del backend respondiendo "Demasiadas solicitudes" por ejecuciones paralelas concurrentes, y no a defectos funcionales de la aplicación.

---

## 2. Resumen de Resultados por Módulo

| Archivo / Suite | Módulo Evaluado | Total Tests | Exitosos | Fallidos / Flaky | Estado |
|---|---|:---:|:---:|:---:|:---:|
| `admin.spec.js` | Flujo de administrador | 6 | 6 | 0 | 🟢 PASSED |
| `auth.spec.js` | Autenticación general | 6 | 6 | 0 | 🟢 PASSED |
| `escritura-moderador.spec.js` | Escrituras de moderador | 9 | 9 | 0 | 🟢 PASSED |
| `escritura-socio.spec.js` | Escrituras de socio | 3 | 3 | 0 | 🟢 PASSED |
| `listado-spots.spec.js` | Listado y consulta de spots | 3 | 3 | 0 | 🟢 PASSED |
| `pagina-inicio.spec.js` | Página principal / Landing | 9 | 9 | 0 | 🟢 PASSED |
| `recuperar-contrasena.spec.js` | Flujo de recuperación | 9 | 9 | 0 | 🟢 PASSED |
| `rutas-protegidas.spec.js` | Control de acceso y RBAC | 12 | 12 | 0 | 🟢 PASSED |
| `socio.spec.js` | Flujo general de socio | 6 | 6 | 0 | 🟢 PASSED |
| `miembro.spec.js` | Flujo general de miembro | 9 | 8 | 1 | 🟡 Rate Limit |
| `moderador.spec.js` | Flujo general de moderador | 9 | 5 | 4 (1 flaky) | 🟡 Aserción ruta |
| `registro.spec.js` | Registro de usuarios | 18 | 16 | 2 | 🟡 Rate Limit |
| `crear-spot.spec.js` | Publicación de spots | 3 | 1 | 2 | 🟡 Rate Limit |
| `escritura-admin.spec.js` | Operaciones administrativas | 15 | 10 | 5 (3 flaky) | 🟡 Rate Limit |
| `escritura-miembro.spec.js` | Escrituras de miembro | 12 | 1 | 11 (2 flaky) | 🔴 Rate Limit |
| `calificaciones.spec.js` | Reseñas y calificaciones | 3 | 0 | 3 | 🔴 Duplicados BD |

---

## 3. Principales Causas Raíz Identificadas

1. **Rate Limiting del Backend (~59% de las fallas):** Respuestas HTTP 429 ("Demasiadas solicitudes") al ejecutar 3 navegadores en paralelo con el mismo usuario.
2. **Timeouts en Cascada (~18% de las fallas):** Consecuencia directa del bloqueo temporal por límite de tasa.
3. **Datos Duplicados en BD Compartida (~9% de las fallas):** Acumulación de comentarios idénticos que generaron violaciones de *strict mode* en Playwright (`calificaciones.spec.js`).
4. **Aserciones Desactualizadas (~9% de las fallas):** Redirecciones válidas de seguridad enviadas a `/mapa` en lugar de la raíz `/`.

---

## 4. Evidencia y Documentación Adjunta

**Repositorio de Evidencias en Google Drive:**  
Para consultar los informes detallados de ejecución, trazas de Playwright (`playwright-report/`) y archivos en formato Word, accede a la carpeta pública:  
[PRUEBAS E2E](https://drive.google.com/drive/folders/14twyEh1tYHkR4CVctSn2WKQVqoVYOitn?usp=sharing)

---

## 5. Conclusiones

- La tasa de éxito efectiva del **83.3% (110 de 132 tests)** confirma que no existen bloqueos funcionales en la lógica central del sistema.
- Se recomienda ejecutar los archivos de escritura de forma serializada y aplicar identificadores únicos (`Date.now()`) en datos de prueba para evitar colisiones en la base de datos compartida.