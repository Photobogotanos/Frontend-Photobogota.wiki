# 🎭 Photo Bogotá — Pruebas End-to-End (E2E)
### Ficha PB 3311942 · ISO/IEC 25010 · Playwright

<br>

<div align="center">

![Estado](https://img.shields.io/badge/Estado-Completo-00C853?style=for-the-badge)
![Tasa_Éxito](https://img.shields.io/badge/Tasa_de_Éxito_Efectiva-83.33%25-4CAF50?style=for-the-badge)
![Tests](https://img.shields.io/badge/Tests-132-2196F3?style=for-the-badge)
![Navegadores](https://img.shields.io/badge/Navegadores-Chromium_|_Firefox_|_WebKit-9C27B0?style=for-the-badge)

</div>

---

## 🎯 Resultado General

$$
\text{Tasa de Éxito Efectiva} = \frac{104 \text{ (exitosas)} + 6 \text{ (flaky recuperadas)}}{132} = \mathbf{83.33\%}
$$

<div align="center">

| Métrica                              | Cantidad | Porcentaje | Estado              |
|--------------------------------------|:--------:|:----------:|---------------------|
| **Tasa de Éxito Efectiva**           | **110**  | **83.33%** | ✅ Aprobado          |
| Exitosas a la primera                | 104      | 78.8%      | ✅ Aprobado          |
| Exitosas tras reintento (Flaky)      | 6        | 4.5%       | 🟡 Optimizado        |
| Fallidas                             | 22       | 16.7%      | 🔴 Infraestructura   |
| Omitidas                             | 0        | 0%         | —                   |

</div>

> **Nota importante:** El 73% de las fallas se debieron al *rate limiter* del backend (HTTP 429) por ejecución paralela de 3 navegadores, **no a defectos funcionales** de la aplicación.

---

## 📋 Resumen Ejecutivo

- Suite completa ejecutada contra el **servidor real** (sin mocks)
- 4 roles evaluados: Visitante, Miembro, Socio, Moderador y Administrador
- 3 motores de navegador simultáneos: **Chromium · Firefox · WebKit**
- Duración total: **~33.5 minutos**
- De 16 archivos de prueba, **9 pasaron el 100%** en todos los navegadores

---

<details>
<summary><strong>📊 Resumen de Resultados por Suite (clic para expandir)</strong></summary>

<br>

| Archivo / Suite                | Módulo Evaluado             | Total | Exitosos | Fallidos / Flaky | Estado             |
|--------------------------------|-----------------------------|:-----:|:--------:|:----------------:|--------------------|
| `admin.spec.js`                | Flujo de administrador      | 6     | 6        | 0                | 🟢 PASSED          |
| `auth.spec.js`                 | Autenticación general       | 6     | 6        | 0                | 🟢 PASSED          |
| `escritura-moderador.spec.js`  | Escrituras de moderador     | 9     | 9        | 0                | 🟢 PASSED          |
| `escritura-socio.spec.js`      | Escrituras de socio         | 3     | 3        | 0                | 🟢 PASSED          |
| `listado-spots.spec.js`        | Listado y consulta de spots | 3     | 3        | 0                | 🟢 PASSED          |
| `pagina-inicio.spec.js`        | Página principal / Landing  | 9     | 9        | 0                | 🟢 PASSED          |
| `recuperar-contrasena.spec.js` | Flujo de recuperación       | 9     | 9        | 0                | 🟢 PASSED          |
| `rutas-protegidas.spec.js`     | Control de acceso y RBAC    | 12    | 12       | 0                | 🟢 PASSED          |
| `socio.spec.js`                | Flujo general de socio      | 6     | 6        | 0                | 🟢 PASSED          |
| `miembro.spec.js`              | Flujo general de miembro    | 9     | 8        | 1                | 🟡 Rate Limit      |
| `moderador.spec.js`            | Flujo general de moderador  | 9     | 5        | 4 (1 flaky)      | 🟡 Aserción ruta   |
| `registro.spec.js`             | Registro de usuarios        | 18    | 16       | 2                | 🟡 Rate Limit      |
| `crear-spot.spec.js`           | Publicación de spots        | 3     | 1        | 2                | 🟡 Rate Limit      |
| `escritura-admin.spec.js`      | Operaciones administrativas | 15    | 10       | 5 (3 flaky)      | 🟡 Rate Limit      |
| `escritura-miembro.spec.js`    | Escrituras de miembro       | 12    | 1        | 11 (2 flaky)     | 🔴 Rate Limit      |
| `calificaciones.spec.js`       | Reseñas y calificaciones    | 3     | 0        | 3                | 🔴 Duplicados BD   |

</details>

---

<details>
<summary><strong>🔍 Principales Causas Raíz (clic para expandir)</strong></summary>

<br>

| Causa                                      | % de Fallas | Descripción                                                                 |
|--------------------------------------------|:-----------:|-----------------------------------------------------------------------------|
| **Rate Limiting del Backend**              | ~59%        | Respuestas HTTP 429 al ejecutar 3 navegadores en paralelo con el mismo usuario |
| **Timeouts en Cascada**                    | ~18%        | Consecuencia directa del bloqueo temporal por límite de tasa                |
| **Datos Duplicados en BD Compartida**      | ~9%         | Acumulación de comentarios idénticos → violaciones de strict mode           |
| **Aserciones Desactualizadas**             | ~9%         | Redirecciones válidas de seguridad enviadas a `/mapa` en lugar de `/`      |

</details>

---

## 🔍 Hallazgos Principales

- La tasa de éxito efectiva del **83.33%** confirma que **no existen bloqueos funcionales** en la lógica central del sistema.
- 9 de 16 suites pasaron al **100%** en los tres navegadores.
- La mayoría de fallas están relacionadas con **infraestructura de pruebas** (rate limit y datos compartidos), no con bugs de la aplicación.
- Los flujos críticos de autenticación, RBAC y operaciones de lectura se comportaron de forma estable.

---

## 📂 Evidencias

| Recurso                                      | Enlace |
|----------------------------------------------|--------|
| Carpeta Drive (Reportes + Trazas Playwright) | [Abrir carpeta](https://drive.google.com/drive/folders/14twyEh1tYHkR4CVctSn2WKQVqoVYOitn?usp=sharing) |

---

<div align="center">

**Photo Bogotá QA** · Pruebas End-to-End · ISO/IEC 25010 · Playwright

</div>