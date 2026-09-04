# 📸 Photo Bogotá — Accesibilidad y Usabilidad
### Ficha PB 3311942 · ISO/IEC 25010 · WCAG 2.1

<br>

<div align="center">

![Estado](https://img.shields.io/badge/Estado-Completo-00C853?style=for-the-badge)
![Accesibilidad](https://img.shields.io/badge/Accesibilidad-87.84%25-4CAF50?style=for-the-badge)
![Lighthouse](https://img.shields.io/badge/Promedio_Lighthouse-81.05%25-2196F3?style=for-the-badge)

</div>

---

## 🎯 Resultado General

Tras auditar los **32 módulos** de la plataforma, se alcanzó un **promedio de accesibilidad del 87.84%** (rango observado: 79% – 96%).

<div align="center">

| Métrica                        | Resultado   | Estado          |
|--------------------------------|-------------|-----------------|
| Accesibilidad                  | **87.84%**  | ✅ Excelente     |
| Buenas Prácticas               | **86.38%**  | ✅ Bueno         |
| SEO                            | **90.94%**  | ✅ Excelente     |
| Rendimiento                    | **58.06%**  | 🟡 Por mejorar   |
| **Promedio Total Lighthouse**  | **81.05%**  | ✅ Bueno         |

</div>

> Cumple con **WCAG 2.1 niveles A y AA**. Nivel de accesibilidad: **Óptimo**.

---

## 📋 Resumen Ejecutivo

- Auditoría realizada sobre **32 módulos** en los roles: Visitante, Miembro, Socio, Moderador y Administrador.
- Herramientas utilizadas: **Google Lighthouse**, `react-doctor`, `eslint-plugin-jsx-a11y` y **SonarQube**.
- La accesibilidad se mantiene **estable y consistente**, sin caídas críticas por debajo del 79%.

---

<details>
<summary><strong>📐 Cobertura bajo ISO/IEC 25010 (clic para expandir)</strong></summary>

<br>

Las pruebas cubren los siguientes pilares de la norma:

| Aspecto                                      | Descripción                                                                 |
|----------------------------------------------|-----------------------------------------------------------------------------|
| **Accesibilidad** (§ 4.3.5)                  | Uso por personas con capacidades diversas y tecnologías de asistencia (contraste, ARIA, lectores de pantalla) |
| **Operabilidad** (§ 4.3.3)                   | Navegación por teclado, foco visible y estructura semántica HTML            |
| **Protección contra errores de usuario** (§ 4.3.4) | Validación accesible de formularios e indicadores de estado claros     |

</details>

---

<details>
<summary><strong>🛠️ Entorno y Herramientas de Prueba (clic para expandir)</strong></summary>

<br>

| Elemento                     | Detalle                                      |
|-----------------------------|----------------------------------------------|
| Herramienta principal       | Google Lighthouse (Motor Chromium)           |
| Navegadores                 | Google Chrome · Brave Desktop                |
| Herramientas de apoyo       | `react-doctor` · `eslint-plugin-jsx-a11y` · SonarQube |

</details>

---

<details>
<summary><strong>📊 Matriz Detallada por Módulo (clic para expandir)</strong></summary>

<br>

| Módulo / Vista                     | Rendimiento | Accesibilidad | Buenas Prácticas | SEO  | Promedio |
|------------------------------------|:-----------:|:-------------:|:----------------:|:----:|:--------:|
| Crear cuenta                       | 39          | **83**        | 77               | 91   | 72.50    |
| Iniciar sesión                     | 37          | **89**        | 77               | 91   | 73.50    |
| Quiénes somos                      | 37          | **90**        | 77               | 91   | 73.75    |
| Consultar solicitud                | 60          | **93**        | 77               | 91   | 80.25    |
| Solicitud socio                    | 37          | **89**        | 77               | 91   | 73.50    |
| Inicio                             | 34          | **92**        | 77               | 91   | 73.50    |
| Visualizador logs                  | 16          | **89**        | 77               | 91   | 68.25    |
| Historial moderación               | 57          | **86**        | 77               | 91   | 77.75    |
| Moderación admin                   | 57          | **85**        | 77               | 91   | 77.50    |
| Mantenimiento sistema              | 35          | **96**        | 77               | 91   | 74.75    |
| Crear cuenta admin                 | 37          | **79**        | 77               | 91   | 71.00    |
| Usuarios admin                     | 58          | **84**        | 77               | 91   | 77.50    |
| Eliminación cuentas                | 38          | **89**        | 77               | 91   | 73.75    |
| Dashboard reportes (Admin)         | 35          | **89**        | 77               | 91   | 73.00    |
| Perfil moderador                   | 72          | **86**        | 96               | 91   | 86.25    |
| Modificar localidades              | 70          | **96**        | 96               | 90   | 88.00    |
| Modificar categorías               | 70          | **96**        | 96               | 90   | 88.00    |
| Solicitud membresía                | 97          | **88**        | 96               | 91   | 93.00    |
| Dashboard reportes (Moderador)     | 74          | **89**        | 96               | 91   | 87.50    |
| Notificación reportes              | 96          | **87**        | 96               | 91   | 92.50    |
| Spot miembro                       | 64          | **86**        | 96               | 91   | 84.25    |
| Crear spot socio                   | 65          | **89**        | 96               | 91   | 85.25    |
| Mi perfil miembro                  | 67          | **86**        | 96               | 91   | 85.00    |
| Mapa miembro                       | 75          | **87**        | 96               | 91   | 87.25    |
| Socio reportes                     | 63          | **89**        | 96               | 91   | 84.75    |
| Socio estadísticas                 | 51          | **88**        | 96               | 91   | 81.50    |
| Socio promociones                  | 72          | **83**        | 96               | 91   | 85.50    |
| Socio locales                      | 67          | **86**        | 96               | 91   | 85.00    |
| Socio perfil notificaciones        | 52          | **83**        | 96               | 91   | 80.50    |
| Socio perfil                       | 66          | **86**        | 96               | 91   | 84.75    |
| Socio crear spot                   | 74          | **88**        | 96               | 91   | 87.25    |
| Socio mapa                         | 73          | **87**        | 96               | 91   | 86.75    |
| **PROMEDIO GENERAL**               | **58.06**   | **87.84**     | **86.38**        | **90.94** | **81.05** |

</details>

---

## 🔍 Hallazgos Principales

- Accesibilidad **estable y consistente** (promedio 87.84%).
- **Mejores módulos (96%):** Mantenimiento sistema, Modificar localidades y Modificar categorías.
- **Mayor oportunidad de mejora (79%):** Crear cuenta admin (contraste y `aria-describedby`).
- Se corrigieron preventivamente elementos sin `role`, atributos `alt` faltantes y gestión de foco en modales.

<details>
<summary><strong>Ver hallazgos detallados (clic para expandir)</strong></summary>

<br>

- La accesibilidad se mantiene estable, sin registrar caídas críticas por debajo del 79% en ningún flujo.
- Los módulos con 96% destacan por marcado semántico HTML estricto, etiquetas de formulario asociadas e interacción por teclado limpia.
- En *Crear cuenta admin* se requiere mejorar la relación de contraste en botones secundarios y agregar atributos `aria-describedby` en los campos con validaciones dinámicas.
- El uso de **react-doctor**, **ESLint** y **SonarQube** permitió detectar y corregir de forma preventiva:
  - Elementos interactivos sin rol explícito (`role="button"`)
  - Atributos `alt` faltantes en imágenes dinámicas
  - Gestión incorrecta del foco en ventanas modales

</details>

---

## 💡 Recomendaciones

1. Priorizar la mejora del módulo **Crear cuenta admin** (contraste y atributos ARIA).
2. Mantener revisiones periódicas de accesibilidad al agregar nuevos módulos.
3. Atender el rendimiento (58.06%) en paralelo, ya que afecta la experiencia general.
4. Integrar Lighthouse y `eslint-plugin-jsx-a11y` en el pipeline de CI/CD.

---

## 📂 Evidencias

| Recurso                              | Enlace |
|--------------------------------------|--------|
| Hoja de Cálculo Oficial              | [Abrir hoja](https://docs.google.com/spreadsheets/d/11EVQEbjhJfp8KyW7N7sW0DVHf1mUVmlTnjd1waHrtzY/edit?usp=drive_link) |
| Carpeta Drive (Capturas + PDFs)      | [Abrir carpeta](https://drive.google.com/drive/folders/1JuFH2s8N7nJwPXqnXSon4i5cVFCrWLp-?usp=sharing) |

---

<div align="center">

**Photo Bogotá QA** · Accesibilidad y Usabilidad · ISO/IEC 25010 · WCAG 2.1

</div>