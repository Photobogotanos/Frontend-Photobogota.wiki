# ⚡ Photo Bogotá — Pruebas de Rendimiento, Carga y Estrés
### Ficha PB 3311942 · ISO/IEC 25010 · Apache JMeter

<br>

<div align="center">

![Estado](https://img.shields.io/badge/Estado-Completo-00C853?style=for-the-badge)
![Promedio](https://img.shields.io/badge/Promedio_de_Éxito-71.44%25-FF9800?style=for-the-badge)
![Escenarios](https://img.shields.io/badge/Escenarios-16-2196F3?style=for-the-badge)
![Herramienta](https://img.shields.io/badge/Herramienta-Apache_JMeter-9C27B0?style=for-the-badge)

</div>

---

## 🎯 Resultado General

$$
\text{Promedio de Éxito} = \frac{\sum (100 - \text{Errores})}{16} \text{ \%} = \mathbf{71.44\%}
$$

<div align="center">

| Métrica                              | Resultado          | Estado              |
|--------------------------------------|--------------------|---------------------|
| **Promedio de Éxito**                | **71.44%**         | 🟡 Aceptable         |
| Escenarios sin errores (0%)          | **6 / 16**         | ✅ Estables          |
| Escenarios con errores bajos (<5%)   | **4 / 16**         | 🟡 Aceptables        |
| Escenarios con errores altos (≥5%)   | **6 / 16**         | 🔴 Críticos          |
| Mejor throughput observado           | **359 req/s**      | ✅ Alto              |

</div>

> El sistema sostiene bien las operaciones de lectura y autenticación. Los principales problemas aparecen en endpoints de escritura y algunos listados bajo concurrencia alta (posiblemente relacionados con rate limiting y validaciones).

---

## 📋 Resumen Ejecutivo

- **16 escenarios** de prueba de carga y estrés ejecutados con JMeter
- Fases utilizadas en la mayoría de los casos:
  - **Fase 1** → Carga baja (≈ 50 usuarios)
  - **Fase 2** → Carga media (≈ 500 usuarios)
  - **Fase 3** → Carga alta (≈ 2.500 usuarios)
  - **Estrés** → Carga máxima sostenida
- Se midieron: tasa de error, tiempo de respuesta (mean, median, max) y throughput

---

<details>
<summary><strong>📊 Resultados Consolidados por Escenario (clic para expandir)</strong></summary>

<br>

| Endpoint / Escenario       | Samples | Error %  | Mean (ms) | Median | Max (ms) | Throughput |
|----------------------------|--------:|---------:|----------:|-------:|---------:|-----------:|
| cambio_contrasena          |      45 |    0.00% |       474 |    509 |      728 |       3.23 |
| crear_spot                 |   6.382 |   99.22% |    10.008 | 10.888 |   34.431 |      36.75 |
| editar_perfil              |   6.100 |    0.03% |     8.625 |  8.430 |   29.587 |      26.75 |
| estado_eliminacion         |   6.100 |   17.48% |     4.547 |  2.192 |   16.747 |      33.48 |
| guardar_spot               |  11.458 |   39.54% |    23.247 |  9.058 |  125.120 |      31.67 |
| listar_spots               |   7.723 |  100.00% |     6.929 |  5.078 |   26.084 |      44.85 |
| login                      |   5.012 |    0.46% |    40.322 | 22.472 |  242.564 |      15.87 |
| mis_guardados              |   6.100 |    0.07% |     7.035 |  6.154 |   49.956 |      29.85 |
| mis_resenas                |   6.100 |    0.18% |     6.054 |  3.793 |   84.998 |      28.57 |
| mis_spots                  |   6.100 |    0.00% |     6.344 |  3.859 |   79.871 |      28.20 |
| obtener_spot_por_id        |  18.651 |    0.00% |     2.028 |  2.060 |    4.625 |     115.38 |
| perfil_publico             |   3.050 |    0.00% |     1.879 |  1.990 |    3.988 |      41.98 |
| quitar_guardado            |   6.100 |    0.00% |     5.441 |  2.952 |   86.635 |      30.60 |
| resenas_usuario            |  67.767 |  100.00% |     2.319 |  1.399 |   38.889 |     359.21 |
| spots                      |   8.679 |    0.00% |    12.809 | 15.455 |   20.586 |      61.65 |
| spots_de_usuario           |  67.867 |  100.00% |     2.314 |  1.457 |   31.468 |     350.59 |

</details>

---

<details>
<summary><strong>📈 Clasificación de Escenarios (clic para expandir)</strong></summary>

<br>

### ✅ Estables (0% de error)
- `cambio_contrasena`
- `mis_spots`
- `obtener_spot_por_id`
- `perfil_publico`
- `quitar_guardado`
- `spots`

### 🟡 Aceptables (< 5% de error)
- `editar_perfil` → 0.03%
- `login` → 0.46%
- `mis_guardados` → 0.07%
- `mis_resenas` → 0.18%

### 🔴 Críticos (≥ 5% de error)
- `crear_spot` → 99.22%
- `estado_eliminacion` → 17.48%
- `guardar_spot` → 39.54%
- `listar_spots` → 100%
- `resenas_usuario` → 100%
- `spots_de_usuario` → 100%

</details>

---

<details>
<summary><strong>🔍 Observaciones Técnicas (clic para expandir)</strong></summary>

<br>

| Observación                                      | Detalle                                                                 |
|--------------------------------------------------|-------------------------------------------------------------------------|
| Mejor rendimiento de lectura                     | `obtener_spot_por_id` (115 req/s) y `perfil_publico` (42 req/s)         |
| Mayor throughput                                 | `resenas_usuario` y `spots_de_usuario` (>350 req/s) aunque con 100% error |
| Endpoint más lento                               | `login` (mean ≈ 40s bajo carga alta)                                    |
| Problemas de escritura                           | `crear_spot` y `guardar_spot` presentan altas tasas de error bajo concurrencia |
| Posible causa principal de fallos                | Rate limiting del backend + validaciones / colisiones de datos en BD compartida |

</details>

---

## 🔍 Hallazgos Principales

- Promedio de éxito consolidado: **71.44%**.
- Las operaciones de **lectura** (`obtener_spot_por_id`, `perfil_publico`, `spots`) se comportan de forma estable incluso bajo carga alta.
- Los endpoints de **escritura** (`crear_spot`, `guardar_spot`) y algunos listados presentan tasas de error elevadas, muy probablemente por **rate limiting** y condiciones de carrera en la base de datos.
- El login se mantiene funcional (solo 0.46% de error), aunque con tiempos de respuesta altos bajo estrés.
- 6 de 16 escenarios terminaron sin ningún error.

---

## 📂 Evidencias

| Recurso                                 | Enlace |
| --------------------------------------- | ------ |
| Reportes HTML de JMeter (16 escenarios) | [Abrir carpeta](https://drive.google.com/drive/folders/1Z7d5qmENawuyp4SX4nYdDBbl6iFAr1Tg?usp=drive_link) |

---

<div align="center">

**Photo Bogotá QA** · Rendimiento, Carga y Estrés · ISO/IEC 25010 · Apache JMeter

</div>